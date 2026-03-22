# Architecture

This page describes the internal design of dxs: the state model, storage layer, and the separation between identity and projection.

---

## The formal state model

The system is defined by two orthogonal identifiers:

```
(session_log.id, tx_success)  →  position  →  handle
(content_hash)                →  identity
```

**Ordering** is derived from `session_log.id` — a monotonically increasing integer. The log is the single source of truth for what happened and in what order.

**Position** is the count of successful transactions in a session up to and including a given log entry. It is computed, not stored.

**Handle** is derived from position:
```
handle := "T" + zero_pad(position - 1, 4)
```

**Identity** is the SHA-256 hash of the canonical representation of the workspace at a point in time. It is content-addressed and globally unique.

These two concerns are kept strictly separate.

---

## Storage layers

```
┌──────────────────────────────────────────────┐
│            session_log (authoritative)        │
│  id | session_id | op_type | tx_success | … │
│  Append-only. Defines ordering.               │
└──────────────────┬───────────────────────────┘
                   │ projection
┌──────────────────▼───────────────────────────┐
│            snap_handles (projection layer)    │
│  session_id | handle | snap_hash | seq | …   │
│  Session-scoped. Derived from log.            │
└──────────────────┬───────────────────────────┘
                   │ references
┌──────────────────▼───────────────────────────┐
│            snaps (identity layer)             │
│  snap_hash | created_utc                      │
│  Content-addressed. Global. Deduplicated.     │
└──────────────────┬───────────────────────────┘
                   │ references
┌──────────────────▼───────────────────────────┐
│            snap_files (manifest)              │
│  session_id | snap_hash | path | content_hash │
└──────────────────┬───────────────────────────┘
                   │ references
┌──────────────────▼───────────────────────────┐
│            file_content (blob store)          │
│  content_hash | content (BLOB) | size_bytes   │
│  Deduplicated by hash. Never deleted.         │
└──────────────────────────────────────────────┘
```

---

## Session log

The session log is the **authoritative** layer. It is append-only and never updated or deleted.

```sql
CREATE TABLE session_log (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id  TEXT    NOT NULL,
    direction   TEXT    NOT NULL CHECK (direction IN ('llm','tool')),
    document    TEXT    NOT NULL,
    snap_handle TEXT,
    tx_success  INTEGER NOT NULL CHECK (tx_success IN (0,1)),
    created_at  TEXT    NOT NULL
);
```

`id` is the sole ordering authority. Timestamps are not used for ordering because they are not guaranteed monotonic.

`tx_success = 1` means a snapshot was committed. `tx_success = 0` means the transaction failed or was read-only.

---

## Snap handles (projection layer)

The `snap_handles` table is a cached projection of the session log. It maps session-scoped handles to content hashes.

```sql
CREATE TABLE snap_handles (
    session_id  TEXT    NOT NULL,
    handle      TEXT    NOT NULL,
    snap_hash   BLOB    NOT NULL,
    seq         INTEGER NOT NULL,
    created_utc TEXT    NOT NULL,

    PRIMARY KEY (session_id, handle),
    UNIQUE (session_id, snap_hash)
);
```

`seq` is the legacy ordering field, equivalent to `position - 1`. It is being replaced by `log_id` (a direct foreign key into `session_log.id`) as part of the vNext migration. See [[Roadmap and Versioning]].

The critical invariant:

```
tx_success = 1 in session_log
⟺
exactly one snap_handles row exists with matching session_id and log_id
```

If this invariant is violated, the session is **corrupted**.

---

## Snaps (identity layer)

```sql
CREATE TABLE snaps (
    snap_hash   BLOB    PRIMARY KEY,
    created_utc TEXT    NOT NULL
);
```

`snaps` is content-addressed and global. It does not contain `session_id` or `handle`. Two sessions that produce snapshots with identical content (same files, same content) reference the same row in `snaps`.

This table is the foundation for deduplication: the blob store only stores unique file content, and the snap table only stores unique workspace states.

---

## File content (blob store)

```sql
CREATE TABLE file_content (
    content_hash BLOB    PRIMARY KEY,
    content      BLOB    NOT NULL,
    size_bytes   INTEGER NOT NULL,
    inserted_at  TEXT    NOT NULL
);
```

Files are stored as raw bytes, keyed by SHA-256 hash. No encoding normalization is applied at storage time. Normalization happens only at `%%FS op="encode"` time.

**Deduplication:** before inserting a file, the tool checks whether `content_hash` already exists. If it does, no insert is needed. A file unchanged across 1000 snapshots is stored exactly once.

**Streaming:** large files are written to the database using SQLite's incremental blob I/O API (`SqliteBlob`) to avoid loading the full file into managed memory.

---

## Handle assignment algorithm

```
1. Query MAX(seq) for the session → next_seq = MAX(seq) + 1 (or 0 if none)
2. Compute handle = "T" + zero_pad(next_seq, 4)
3. INSERT INTO snap_handles with UNIQUE(session_id, seq) constraint
4. On SQLITE_CONSTRAINT (seq collision from concurrent writers): retry from step 1
5. Max retries: 10. Failure after 10 attempts → DatabaseCorruption error.
```

The UNIQUE index on `(session_id, seq)` is the concurrency guard. Combined with the workspace-level file lock (`snaps.lock`), concurrent handle assignment within a session is not possible in practice.

---

## Canonical representation and content hashing

The snap content hash is deterministic across all conforming implementations:

```
1. Sort all files by normalized path (Unicode code point order, forward slashes)
2. For each file in sorted order, concatenate:
   - path as UTF-8 bytes
   - NUL byte (0x00)
   - SHA-256 of raw file bytes
3. SHA-256 of the full concatenation
```

What is **included:** every text file under the workspace root that is not in the ignore set, in sorted path order.

What is **excluded:** file modification timestamps, permission bits, directory entries, binary files, files in the ignore set, symlink targets.

This ensures: two conforming implementations that observe the same workspace produce the same content hash.

---

## Concurrency model

```
One writer per session at a time.
Multiple readers permitted concurrently (WAL mode).
```

Writer exclusion is enforced at two levels:

1. **OS-level file lock:** `snaps.lock` in the `.dx/` directory. Acquired with `FileShare.None` at the start of any mutating operation. Released on dispose.

2. **SQLite WAL mode:** allows concurrent readers (e.g. `dxs eval`'s parallel `dxs run` executions) without blocking. Writers wait up to 5000ms (`PRAGMA busy_timeout`) before failing.

`dxs eval` runs both legs concurrently. Each leg calls `dxs run --snap X`, which materializes the snapshot into a temporary directory and runs the command there. Neither leg writes to the workspace or database. No locking is required for reads.

---

## Replay semantics

The session log is a complete, replayable record:

```
for log in session_log ordered by id:
    if tx_success == 1:
        apply operation
        compute position
        derive handle
```

**Replay invariant:**
```
replay(session_log) == materialized(snap_handles)
```

If `snap_handles` were dropped, it could be fully reconstructed by replaying the session log. This property is verified by the migration validation gate.

---

## Database pragmas

Applied on every connection open:

```sql
PRAGMA journal_mode = WAL;       -- concurrent readers
PRAGMA foreign_keys = ON;        -- referential integrity
PRAGMA busy_timeout = 5000;      -- 5s retry on lock contention
PRAGMA synchronous = NORMAL;     -- safe with WAL, good performance
PRAGMA temp_store = MEMORY;      -- temp tables in memory
PRAGMA cache_size = -8000;       -- 8MB page cache
```

`foreign_keys = ON` must be set per-connection — SQLite's default is off.

---

## Project structure

```
src/
  Dx.Cli/          CLI entry point, commands, output rendering
  Dx.Core/         All domain logic, storage, protocol parsing

Dx.Core/
  DxDatabase.cs        Connection factory, migrations
  DxRuntime.cs         Primary facade (apply, checkout, diff, materialize)
  DxError.cs           Error enum and exception type
  DxHash.cs            SHA-256 utilities
  DxLock.cs            Workspace file lock
  DxPath.cs            Path normalization and validation
  IgnoreSet.cs         Session ignore set (immutable after init)
  ManifestBuilder.cs   Working tree enumeration and snap hash
  HandleAssigner.cs    Handle assignment and resolution
  SnapshotWriter.cs    Atomic snapshot persistence
  RollbackEngine.cs    Working tree restore and verification
  BlobStore.cs         Streaming blob read/write
  Protocol/
    DxIR.cs            Typed IR for parsed DX documents
    DxParser.cs        Line-oriented DX document parser
    DxDispatcher.cs    Transaction lifecycle orchestration
    PatchEngine.cs     Hunk application engine
```

---

## Related pages

- [Snap Graph](snap-graph) — how the snap_handles projection forms the session DAG
- [Transaction Lifecycle](transaction-lifecycle) — how the dispatcher orchestrates the five phases
- [Crash Recovery and Diagnostics](crash-recovery-and-diagnostics) — the pending_transaction guard and rollback engine
- [Roadmap and Versioning](roadmap-and-versioning) — the vNext state model migration (log_id in snap_handles)
