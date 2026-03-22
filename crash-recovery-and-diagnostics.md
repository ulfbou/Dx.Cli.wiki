# Crash Recovery and Diagnostics

dxs is designed to survive process crashes at any point during a transaction. This page explains the recovery mechanisms, how to diagnose problems, and when manual intervention is needed.

---

## Automatic crash recovery

When `dxs apply` or `dxs snap checkout` starts, the first thing it does is check the `pending_transaction` table for a row left by a previous crash.

**If a row exists for the current session:** the rollback engine runs automatically before the new operation proceeds. The working tree is restored to the last committed snapshot. The stale row is then deleted. No manual action is needed.

**If a row exists for a different session:** the operation is rejected with:

```
error: Pending transaction on session <other-session-id>.
```

This requires manual intervention (see below).

**If no row exists:** startup proceeds normally.

---

## The pending transaction table

The `pending_transaction` table contains at most one row (enforced by `CHECK (id = 1)`):

| Column | Contents |
|---|---|
| `id` | Always `1` |
| `session_id` | Session that started the interrupted transaction |
| `target_snap_hash` | Content hash of the HEAD at transaction start (used for rollback) |
| `started_utc` | Timestamp when the transaction began |

This row is written at the start of Phase 2 (pre-snap) and deleted at the end of Phase 4 (commit) or Phase 5 (rollback). A row that persists across restarts means the process died between Phase 2 and Phase 4.

---

## Rollback engine

The rollback engine restores the working tree to a target snapshot in three passes:

**Pass 1 — Delete:** files in the working tree not in the target snapshot are deleted. Empty directories left by deletions are pruned up to the workspace root.

**Pass 2 — Write:** files in the target snapshot that are missing from the working tree, or whose content hash differs from the stored blob, are written from the database. Files whose hash already matches are left untouched.

**Pass 3 — Verify:** every file in the target snapshot is re-hashed and compared against the stored content hash. A mismatch raises `VerificationFailed`.

If verification fails, the workspace is in an inconsistent state. See [Verification failure](#verification-failure) below.

---

## Common scenarios

### Normal crash recovery

A process was killed mid-apply. On the next `dxs apply`:

```
warn: Crash recovery: restoring to last known good snap.
  [rollback runs]
→ T0005
```

No user action needed.

### Lock file left behind

If dxs is killed in a way that prevents normal cleanup, the `snaps.lock` file may remain. The next invocation will fail with:

```
error: Session is locked by another process (snaps.lock).
```

If you are certain no other `dxs` process is running:

```bash
rm .dx/snaps.lock
```

Then retry.

### Pending transaction from another session

```
error: Pending transaction on session other-session-id.
```

This means a crash left a `pending_transaction` row for a different session than the one you are trying to use. To resolve:

1. Open the workspace database:
   ```bash
   sqlite3 .dx/snap.db
   ```

2. Inspect the pending row:
   ```sql
   SELECT * FROM pending_transaction;
   ```

3. Inspect whether the working tree is consistent with the session's last known-good state:
   ```sql
   SELECT head_snap_hash FROM session_state WHERE session_id = 'other-session-id';
   ```

4. If you want to discard the pending transaction (i.e. you accept that the working tree may need manual cleanup):
   ```sql
   DELETE FROM pending_transaction WHERE id = 1;
   ```

5. Manually verify and fix the working tree, then retry your operation.

---

## Diagnosing workspace state

### Check the current HEAD

```bash
dxs snap list
```

The snapshot marked `← HEAD` is the last committed state.

### Check the session log

```bash
dxs log
```

Look at the `OK` column. A `✗` entry shows a failed transaction. A missing entry for an expected operation suggests the crash happened before the log was written.

### Compare working tree to HEAD

```bash
# Take a temporary snapshot to see what the working tree currently is
# (This requires the workspace to be in a state where apply can run)
dxs snap diff HEAD current
```

Because dxs always knows the HEAD state from the database, you can detect drift by diffing the HEAD snapshot against a fresh manifest of the working tree — though there is no direct CLI command for this yet. In the interim:

1. Checkout HEAD to a clean directory using `dxs run --snap <HEAD> "ls"` to verify contents.
2. Compare manually or with a standard diff tool.

### Inspect the database directly

For deeper inspection:

```bash
sqlite3 .dx/snap.db
```

Useful queries:

```sql
-- See all sessions
SELECT session_id, created_utc, closed_utc FROM sessions;

-- See all snapshots for a session
SELECT handle, created_utc FROM snap_handles
WHERE session_id = 'your-session'
ORDER BY seq;

-- See the pending transaction (if any)
SELECT * FROM pending_transaction;

-- Check for orphaned log entries (tx_success=1 but no handle)
SELECT id, session_id, created_at FROM session_log
WHERE tx_success = 1 AND snap_handle IS NULL;
```

---

## Corruption definition

A session is **corrupted** when:

```
∃ log entry where tx_success = 1
AND no corresponding snap_handles row exists with matching log_id
```

This indicates the SQLite transaction that was supposed to write the snapshot atomically with the log commit failed at the persistence layer — a condition that should not occur under normal operation but can result from storage-level errors (disk full, filesystem corruption).

Recovery from corruption requires:

1. Identify which log entries are orphaned (query above).
2. Determine whether the working tree reflects the orphaned transaction or the prior state.
3. Either revert the working tree manually and mark the log entry as failed (`UPDATE session_log SET tx_success = 0 WHERE id = ?`), or reconstruct the missing snapshot by re-running the transaction.

A `dxs doctor` command for automated corruption detection and repair suggestions is planned for vNext. See [Roadmap and Versioning]].

---

## Verification failure

A `VerificationFailed` error during rollback means a file on disk does not match its stored hash after being written by the rollback engine. This can indicate:

- Another process modified the file during the rollback
- Storage corruption (disk write error that was not detected at write time)
- The blob store itself is corrupt (the stored bytes differ from what was originally written)

```
error: Hash mismatch after restore: src/Cache.cs
```

To diagnose:

1. Compute the current hash of the file:
   ```bash
   sha256sum .dx/snap.db   # not the file — you need a sha256 of the workspace file
   ```

2. Compare against the stored hash:
   ```sql
   SELECT hex(content_hash) FROM snap_files
   WHERE path = 'src/Cache.cs' AND snap_hash = (
       SELECT head_snap_hash FROM session_state WHERE session_id = 'your-session'
   );
   ```

3. If they differ, the file on disk was modified externally. Restore it from source control or the blob store manually.

---

## Exiting a stuck state

If the workspace is in a state where `dxs apply` cannot proceed (persistent errors, lock not releasing, corruption), the nuclear option is:

```bash
# Export the session log for reference
sqlite3 .dx/snap.db "SELECT document FROM session_log WHERE session_id='s' ORDER BY id" > log.txt

# Re-initialize
rm -rf .dx
dxs init

# Rebuild from the log if needed
```

All snapshot content is in the blob store inside `snap.db`. If you need to recover a specific file from a prior snapshot:

```sql
SELECT content FROM file_content
WHERE content_hash = (
    SELECT content_hash FROM snap_files
    WHERE path = 'src/Cache.cs' AND snap_hash = (
        SELECT snap_hash FROM snap_handles
        WHERE session_id = 'your-session' AND handle = 'T0003'
    )
);
```

Pipe through a base64 or blob extraction utility to recover the file bytes.

---

## Related pages

- [Transaction Lifecycle](transaction-lifecycle) — Phase 2 (pre-snap) and Phase 5 (rollback) in detail
- [Architecture](architecture) — the `pending_transaction` table and atomicity guarantees
- [Roadmap and Versioning](roadmap-and-versioning) — `dxs doctor` planned for vNext
