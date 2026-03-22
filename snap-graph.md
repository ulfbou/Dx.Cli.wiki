# Snap Graph

Every session maintains a **snap graph** — a directed acyclic graph (DAG) where each node is a snapshot and each edge records the parent-child relationship between them.

---

## Structure

```
T0000 (genesis)
  └── T0001  (PATCH src/Cache.cs)
        └── T0002  (PATCH src/Cache.cs + RUN build ✓)
              ├── T0003  (FILE src/new.cs) ← HEAD
              └── T0004  (branch: tried Span<T>) — rejected
```

Each node carries:

| Field | Description |
|---|---|
| `handle` | Session-scoped sequential label (`T0000`, `T0001`, …) |
| `content_hash` | SHA-256 over the canonical workspace manifest (internal only) |
| `parent` | Handle of the preceding snapshot (`null` for T0000 only) |
| `checkout_of` | Handle this snap restores, present only on checkout snaps |
| `created_utc` | UTC timestamp of the commit |
| `status` | `pending`, `accepted`, or `rejected` |
| `git_sha` | Git HEAD at commit time, if present (non-authoritative) |

---

## Handle assignment

Handles are assigned deterministically:

```
position := number of successful transactions in session_log
            with id ≤ current log entry id

handle := "T" + zero_pad(position - 1, 4)
```

T0000 is always position 1. Handles are gap-free: failed transactions do not consume a handle. Given the same session log, any conforming implementation produces the same handle sequence.

Handles are **session-scoped**. `T0003` in session A and `T0003` in session B are independent and refer to different content.

---

## Status transitions

Each snapshot starts as `pending` and transitions at most once:

```
pending → accepted   when a subsequent snapshot uses this one as parent
pending → rejected   when the LLM checks out to an earlier state without ever
                     using this snapshot as a base
pending → (stays)    while this snapshot is the current HEAD
```

Status transitions are final. `accepted` and `rejected` snapshots do not revert to `pending`. Snapshots are never deleted.

---

## Branching

The graph is a DAG, not a linear chain. Branching emerges naturally from checkout + apply:

1. Session is at HEAD = `T0005`.
2. `dxs snap checkout T0003` → new snapshot `T0006` (checkout of `T0003`, parent `T0005`). Working tree is now at the `T0003` state. `T0004` and `T0005` are marked `rejected`.
3. `dxs apply change.dx` with `base=T0006` → `T0007`.

```
T0000 → T0001 → T0002 → T0003 → T0004 (rejected)
                              ↘          ↘ T0005 (rejected)
                               T0006 (checkout-of T0003)
                                 └── T0007 ← HEAD
```

Both branches are preserved. No history is rewritten.

There is no explicit branching syntax. Branching is a consequence of checkout followed by apply.

---

## Checkout

`dxs snap checkout <handle>` restores the working tree to the exact state of the target snapshot.

What happens:

1. The target manifest is loaded from the database.
2. Files in the working tree not in the manifest are deleted.
3. Files in the manifest that are missing or differ are written from the blob store.
4. Every restored file is verified by hash.
5. A new snapshot is produced from the resulting working tree.

If the resulting content hash matches an existing snapshot in the session, that handle is reused and no new row is written. This is the **idempotent snap reuse** property: checking out to a state that already exists does not create a duplicate entry.

The checkout snap carries `checkout-of=<target>` metadata so the graph remains navigable.

---

## Viewing the snap graph

```bash
dxs snap list
```

```
Snap graph
├── T0000  2026-03-20 14:15:00
├── T0001  2026-03-20 14:16:30
├── T0002  2026-03-20 14:18:45
└── T0003  2026-03-20 14:21:10  ← HEAD
```

```bash
dxs snap show T0002
dxs snap show T0002 --files    # include file manifest
```

```bash
dxs snap diff T0000 T0003
dxs snap diff T0001 T0003 --path src/
```

---

## Content identity vs handle identity

These are two independent layers:

| Layer | Identifier | Scope | Mutable? |
|---|---|---|---|
| Content identity | `content_hash` (SHA-256) | Global, across all sessions | Never |
| Handle identity | `T0000`, `T0001`, … | Session-scoped | Never (once assigned) |

Two snapshots in different sessions that capture identical working trees have the **same content hash** but **different handles**. The blob store deduplicates at the content layer — a file unchanged across 100 snapshots is stored exactly once regardless of how many sessions reference it.

A snapshot that results from checking out to an earlier state has the same content hash as that earlier snapshot but a new handle. The tool logs the equivalence internally; the LLM sees only the new handle.

---

## The session log as source of truth

The snap graph is a **projection** of the session log. The log is append-only and authoritative:

```
session_log.id (monotonic) → position → handle
content_hash               → identity
```

If the `snap_handles` table were lost, it could be fully reconstructed by replaying the session log. This property — **replay stability** — is a core invariant: given the same session log, any conforming implementation produces the same handle sequence.

See [Architecture]] for the full state model.

---

## Graph limits

There are no enforced limits on the number of snapshots in a session or the depth of the graph. In practice, a session represents a focused work period (a feature, a bug fix, a CI run) and contains tens to low hundreds of snapshots.

For long-running projects, starting a new session (`dxs session new`) rather than continuing an existing one indefinitely is good practice. Each session has an independent `T0000` genesis.

---

## Related pages

- [Transaction Lifecycle](transaction-lifecycle) — how Phase 4 produces each snapshot node
- [Core Concepts](core-concepts) — definitions of snap, handle, HEAD, session
- [Crash Recovery and Diagnostics](crash-recovery-and-diagnostics) — corruption detection when the graph is inconsistent
- [Architecture](architecture) — the identity layer, projection layer, and their separation
