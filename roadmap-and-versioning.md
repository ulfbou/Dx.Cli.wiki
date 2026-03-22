# Roadmap and Versioning

---

## Current release: v0.2.0

v0.2.0 is a **pre-migration release**. It implements the full DX protocol v1.3, the complete CLI surface, and the legacy state model. The vNext state model (log-canonical handle derivation) is scaffolded but not yet active.

### What is stable in v0.2.0

- All CLI commands: `init`, `apply`, `snap`, `session`, `log`, `pack`, `run`, `eval`, `config`
- DX protocol v1.3: `%%FILE`, `%%PATCH`, `%%FS`, `%%REQUEST`, `%%RESULT`, `%%SNAP`, `%%NOTE`
- Transactional apply with five-phase lifecycle
- Crash recovery via `pending_transaction`
- Content-addressed blob store with streaming I/O
- Session log (append-only, authoritative)
- `dxs eval` parallel snapshot comparison

### Known limitations in v0.2.0

**Non-deterministic handle assignment under pathological concurrency:** in a scenario where two processes race to insert the next `seq` value into `snap_handles`, handle assignment may not be perfectly deterministic. The `UNIQUE(session_id, seq)` constraint plus the optimistic retry loop in `HandleAssigner` mitigates this in practice. It is formally eliminated in vNext via log-canonical handle derivation.

**`dxs doctor` not yet implemented:** workspace invariant validation and corruption detection are planned for vNext. Until then, manual database inspection is required for diagnosing corruption. See [Crash Recovery and Diagnostics]].

**`dxs session export` / `dxs session import` not yet wired:** specified in the CLI v0.1 spec but not implemented. Session logs can be exported by querying the database directly.

**`dxs snap restore` not yet wired as a standalone command:** `%%FS op="restore"` works within documents, but the CLI subcommand surface is not complete.

---

## vNext state model migration

The vNext state model replaces `seq`-based handle derivation with `log_id`-based derivation. This eliminates the concurrency gap and makes the `snap_handles` table a strict projection of `session_log`.

### What changes

**Before (v0.2.0):**
```
handle = f(MAX(seq) + 1)   ← derived from snap_handles table itself
```

**After (vNext):**
```
handle = f(COUNT(tx_success=1) WHERE id <= log_id)   ← derived from session_log
```

Handles become fully deterministic even under concurrent writes, because the session log is serialized.

### Migration phases

**Phase 1 — Safe additions (zero risk, can ship in v0.2.x):**

Add `idx_session_log_success` filtered index:
```sql
CREATE INDEX idx_session_log_success
ON session_log(session_id, id)
WHERE tx_success = 1;
```

Add nullable `log_id` column to `snap_handles`:
```sql
ALTER TABLE snap_handles ADD COLUMN log_id INTEGER;
```

Add `idx_snap_handles_session_log` unique index.

**Phase 2 — Shadow mode (validation period):**

- Enable via `DX_VNEXT_STATE_MODEL=1` environment variable.
- Both `seq`-derived and `log_id`-derived handles are computed and compared on every transaction.
- Divergence is logged and counted in `config` table (`scope='system'`, `key='log_vs_seq_divergence'`).
- Promotion to Phase 3 is blocked if divergence count > 0.

**Phase 3 — Finalization:**

- `snap_handles.log_id` tightened to `NOT NULL`.
- `seq` writes removed from `HandleAssigner`.
- Handle source switches to `LOG`.
- `pending_transaction` table retired.
- `idx_snap_handles_session_seq` removed.
- `dxs doctor` command activated.

### Validation gate

Migration applies only after passing:
```
replay(session_log) == materialized(snap_handles)
```

Specifically: for every session, the handle derived from log position must match the handle stored in `snap_handles`. Migration fails and is rolled back if any session fails this check.

### Feature flag

The vNext model is gated behind an environment variable:

```bash
DX_VNEXT_STATE_MODEL=1 dxs apply change.dx
```

In v0.2.0, setting this variable emits a warning and has no other effect:
```
warn: DX_VNEXT_STATE_MODEL is set but vNext is not yet active in this build.
```

---

## CLI v0.1 remaining items

These items are specified in the CLI v0.1 spec but not yet implemented:

| Feature | Status | Notes |
|---|---|---|
| `dxs session export` | Not yet wired | Session log queryable via sqlite3 |
| `dxs session import --replay` | Not yet wired | Planned post-vNext |
| `dxs snap restore` (CLI) | Not yet wired | `%%FS op="restore"` works in documents |
| `dxs doctor` | Planned | Requires vNext finalization |
| `dxs migrate` subcommand | Planned | Part of Phase 2/3 above |

---

## Version policy

dxs follows semantic versioning with the following additional conventions:

- **0.x.y:** pre-migration releases. The state model may change between minor versions. Sessions created under one minor version may require migration before being readable by a later minor version.
- **1.0.0:** first release after vNext finalization. State model is stable. Sessions created under 1.x.y are forward-compatible.
- **Breaking changes** to the DX protocol format require a new `%%DX v<N>` version header. v1.3 is the current stable version.

---

## Planned features (post-vNext)

These are directional, not committed:

- **`dxs doctor`:** invariant validation, corruption detection, repair suggestions. Activated at Phase 3 finalization.
- **`dxs session export` / `import`:** full session portability including replay.
- **Hermeticity model (v2):** declared toolchain, containerized execution, truly reproducible run results across environments.
- **Multi-workspace sessions:** sessions that span more than one workspace root, for monorepo workflows.
- **dxs server mode:** long-running process serving multiple LLM connections over a local socket, avoiding per-invocation startup cost.

---

## Related pages

- [Architecture](architecture) — the vNext state model in detail
- [Crash Recovery and Diagnostics](crash-recovery-and-diagnostics) — `dxs doctor` and manual repair procedures
- [Contributing](contributing) — how to propose changes and run the test suite
