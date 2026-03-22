# Transaction Lifecycle

A transaction is the unit of change in dxs. This page describes exactly what happens from the moment you run `dxs apply` to the moment the new snapshot is committed — or the workspace is restored.

---

## The five phases

Every mutating document passes through exactly five phases, in this order. There is no skipping and no reordering.

```
Phase 1 → Validation
Phase 2 → Pre-snap
Phase 3 → Execution
Phase 4 → Commit
Phase 5 → Rollback   (only on failure)
```

---

### Phase 1 — Validation

Nothing touches the filesystem in this phase.

The runtime:

1. Parses the DX document. Any parse error aborts immediately with exit code `2`.
2. Checks the `readonly="true"` assertion if present: if the document claims to be read-only but contains mutation blocks, it is rejected.
3. Resolves the `base=` handle. If `base=` is present and does not match the current HEAD, the document is rejected with exit code `3` (base mismatch) before any execution.
4. Validates all paths in every block. Any path that resolves outside the workspace root is rejected with exit code `2`.

If `base=` is omitted from a mutating document, a warning is emitted and execution continues without a base check. This is permitted but strongly discouraged — see [Working with LLMs].

---

### Phase 2 — Pre-snap (internal)

The runtime records the pre-mutation state for crash-safe rollback.

A row is written to the `pending_transaction` table in the database:

```sql
INSERT OR REPLACE INTO pending_transaction
    (id, session_id, target_snap_hash, started_utc)
VALUES (1, ?, ?, ?)
```

This row is the crash guard. If the process dies between Phase 2 and Phase 4, the next invocation detects it on startup and rolls the working tree back before accepting any new operations.

No filesystem changes happen in Phase 2.

---

### Phase 3 — Execution

Mutations and run gates execute in a specific order regardless of their order in the document:

**Step A — Mutation blocks** (`%%FILE`, `%%PATCH`, `%%FS`)

Execute in document order. All mutations apply before any run gates are evaluated.

- `%%FILE` (non-readonly): writes or overwrites the target file. Parent directories are created implicitly.
- `%%PATCH`: applies all hunks sequentially. If any hunk fails its structural precondition (pattern not found, line out of range), execution halts immediately and Phase 5 begins.
- `%%FS`: executes the filesystem operation (move, delete, encode, checkout, restore). Any failure halts and triggers Phase 5.

**Step B — Run gates** (`%%REQUEST type="run"`)

Execute in document order after all mutations have applied. Each run gate:

- Executes in the workspace root as the working directory
- Captures stdout and stderr
- Returns the exit code to the runtime

A non-zero exit code from **any** run gate halts execution and triggers Phase 5. The remaining run gates in the document are not executed.

Files written by run gates to `artifacts_dir` are not captured in snapshots. Files written elsewhere within the workspace root are included in the snapshot at Phase 4.

---

### Phase 4 — Commit

Reached only when all of Phase 3 succeeds with no failures.

1. The runtime enumerates the working tree and builds the snapshot manifest (every text file, sorted by path, hashed).
2. A **snap hash** is computed as SHA-256 over the canonical representation of the manifest.
3. If the snap hash equals the current HEAD hash, the transaction is a no-op. The existing handle is returned and no new snapshot is created.
4. Otherwise: the snapshot is persisted atomically to the database (snap row, file content blobs, file manifest, handle assignment, HEAD update — all inside a single SQLite transaction).
5. The `pending_transaction` row is deleted.
6. The session log is updated with `tx_success = 1`.
7. The new handle (e.g. `T0005`) is returned to the caller.

The SQLite transaction in step 4 is the atomicity boundary at the persistence layer. Either all rows are written and the session HEAD is updated, or nothing changes.

---

### Phase 5 — Rollback

Triggered by any failure in Phase 3: a failed hunk, a failed FS operation, or a non-zero run gate exit code.

1. The runtime reads the current HEAD hash from `session_state`.
2. The `RollbackEngine` restores the working tree to the pre-mutation state:
   - Files in the target manifest that differ or are missing are written from the blob store.
   - Files in the working tree that are not in the target manifest are deleted.
   - Empty directories left by deletions are pruned.
   - Every restored file is verified by re-hashing against the stored content hash.
3. The `pending_transaction` row is deleted.
4. The session log is updated with `tx_success = 0`.
5. An error result is returned. The working tree is exactly as it was before the document was applied.

The session continues. Rollback does not terminate the session.

---

## Atomicity guarantee

The guarantee is absolute:

> **Either all mutations in a document apply and a snapshot is produced, or no mutations apply and no snapshot is produced.**

There is no intermediate state visible to the user. There is no partial success. This holds even across process crashes (via `pending_transaction` recovery) and filesystem failures (via the rollback engine's verification pass).

---

## What rollback does and does not cover

**Covered by rollback:**

- All `%%FILE` writes
- All `%%PATCH` applications
- All `%%FS` mutations (move, delete, encode, restore, checkout)
- Files written by run gates within the workspace root (outside `artifacts_dir`)

**Not covered by rollback:**

- Side effects of run gates that are external to the workspace (network calls, database writes, package installs)
- Files written by run gates to `artifacts_dir` (these are intentionally excluded from snapshot tracking)

---

## Read-only documents

A document containing only `%%REQUEST` and `%%NOTE` blocks is **read-only**. Read-only documents skip Phases 2–4 entirely:

- No `pending_transaction` row is written
- No snapshot is created
- No `base=` check is performed
- A non-zero run gate exit code is reported as an error but triggers no rollback

---

## Crash recovery

When `dxs` starts, it checks for a `pending_transaction` row before accepting any new operations on a session. If one exists:

- **Same session:** the rollback algorithm runs automatically, restoring the working tree to the last committed state. The stale row is then deleted. Execution proceeds normally.
- **Different session:** the operation is rejected with an error. Manual intervention (deleting the pending row from `snap.db`) is required. See [Crash Recovery and Diagnostics].

---

## Sequence diagram

```
dxs apply change.dx
│
├─ Phase 1: Validation
│    ├─ Parse document
│    ├─ Check base= matches HEAD
│    └─ Validate all paths
│
├─ Phase 2: Pre-snap
│    └─ Write pending_transaction row
│
├─ Phase 3: Execution
│    ├─ Apply %%FILE, %%PATCH, %%FS (in document order)
│    └─ Run %%REQUEST type="run" gates (in document order)
│         └─ [exit ≠ 0] → Phase 5
│
├─ Phase 4: Commit
│    ├─ Hash working tree → snap hash
│    ├─ Persist snapshot (atomic SQLite TX)
│    ├─ Delete pending_transaction row
│    └─ Return new handle → T0005
│
└─ Phase 5: Rollback (on any failure)
     ├─ Restore working tree from HEAD snap
     ├─ Delete pending_transaction row
     └─ Return error
```

---

## Related pages

- [The DX Document Format](dx-document-format) — `%%PATCH` hunk semantics, `%%REQUEST type="run"` gates
- [Snap Graph](snap-graph) — how snapshots produced by Phase 4 form the session DAG
- [Crash Recovery and Diagnostics](crash-recover-and-diagnostics) — recovery procedures when Phase 5 fails mid-way
- [Architecture](architecture) — the persistence layer and atomicity mechanisms
