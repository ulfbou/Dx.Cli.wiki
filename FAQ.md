# FAQ

---

## General

### What is dxs for?

dxs is a safety and auditability layer for AI-assisted development sessions. It gives every LLM-driven change an atomic rollback point, a verifiable audit trail, and a regression gate. It is designed to be the intermediary between an LLM and your codebase.

It is also useful without an LLM — any workflow where you want atomic, reversible filesystem changes with a build gate benefits from dxs.

### Does dxs replace git?

No. dxs and git solve different problems and are intended to be used together.

| | git | dxs |
|---|---|---|
| Scope | Repository-wide, long-lived history | Session-scoped, working-tree focused |
| Unit | Commit (user-authored) | Snapshot (automated, per-transaction) |
| Branching | Explicit branches, merge strategies | DAG emerges from checkout + apply |
| Remote sync | Yes | No |
| Run gates | No | Yes (`%%REQUEST type="run"`) |
| LLM integration | No native support | First-class design goal |
| Rollback granularity | Per-commit | Per-transaction (sub-commit) |
| Content addressing | No | Yes (SHA-256 blob deduplication) |

A typical workflow: use dxs for the active AI-assisted session (fine-grained, atomic, rollback-safe), then commit the result to git when the session produces a satisfactory outcome.

### Does dxs require git?

No. dxs operates identically on any directory, with or without a git repository. When git is present, dxs optionally records the git HEAD SHA in snapshot metadata for external traceability. This is non-authoritative — dxs semantics never depend on git.

### Does dxs work with any programming language?

Yes. dxs is a text-file protocol. It does not parse source code. The `%%PATCH` hunk operations work on lines and literal patterns, not on language-specific ASTs. It works with any text-based source: C#, TypeScript, Python, SQL, configuration files, Markdown.

Binary files are invisible to dxs — they are present in the working tree but are not read, modified, or included in snapshots.

---

## Snapshots and handles

### Why are handles sequential instead of content hashes?

Content hashes are used internally for identity and deduplication. Handles (`T0000`, `T0001`, …) are the LLM-facing identifiers because they are short, human-readable, and imply temporal ordering. An LLM that needs to reference "the state before I made this change" can say `base=T0004` rather than `base=3a7f9c2d...`.

### Can two sessions have the same handle for different content?

Yes, and this is by design. `T0003` in session A and `T0003` in session B are completely independent. Handles are session-scoped. The tool enforces this isolation — cross-session snap references are rejected.

### What happens when two snapshots have the same content?

They share a content hash (and therefore the same blobs in the blob store), but they get distinct handles. The tool logs the equivalence internally. This is the **idempotent snap reuse** case: applying the same change twice produces no new stored content, but the second application is still recorded in the session log.

### Why does `dxs snap checkout` sometimes return the same handle?

When checking out to a state that already exists as a snapshot in the session, the content hash matches an existing entry and the existing handle is reused. No new row is written to `snap_handles`. This is intentional — it prevents the graph from accumulating duplicate entries for identical states.

### How many snapshots can a session have?

There is no enforced limit. In practice, a focused session (one feature, one bug fix, one CI run) typically produces tens to low hundreds of snapshots. For long-running projects, starting a new session per task (`dxs session new`) is better than a single session that grows indefinitely.

---

## Transactions and atomicity

### What does "atomic" mean here?

Either all file mutations in a DX document are applied and a snapshot is committed, or no mutations are applied and the workspace is exactly as it was before. There is no state between "everything changed" and "nothing changed."

This guarantee holds across process crashes via the `pending_transaction` crash guard. If the process dies mid-transaction, the next invocation restores the workspace to the last committed state before proceeding.

### Why does a failed patch roll back all mutations in the document, not just the one hunk?

A partially-applied patch produces an inconsistent state — some hunks applied, others not. There is no reliable way for the LLM to know which hunks succeeded, and retrying from a half-applied state is more error-prone than retrying from a clean state. The atomicity guarantee eliminates the entire class of "partial application" bugs.

### Can I apply multiple files in one transaction?

Yes. A single DX document can contain any number of `%%FILE`, `%%PATCH`, and `%%FS` blocks. All of them apply atomically as a single transaction.

### What happens if a run gate succeeds but a later one fails?

The run gates in a document execute in document order. When any gate fails, execution halts and all mutations — including those applied before the failed gate — are rolled back. Side effects of run gates that are external to the workspace (network calls, etc.) are not rolled back, because the tool has no visibility into them.

---

## Configuration and setup

### What does `base=` do and why should I always include it?

`base=` declares which snapshot the document was authored against. Before applying any mutations, dxs verifies that the current workspace HEAD matches this handle. If it does not, the document is rejected with exit code `3`.

Without `base=`, the document is applied to whatever state the workspace happens to be in. If the LLM's understanding of the files is based on `T0004` but the workspace is at `T0006`, the patch targets may be wrong. `base=` makes the precondition explicit and machine-verifiable.

### Why is `snap.exclude` not allowed at global scope?

If `snap.exclude` were set globally, the same file might be included in a snapshot on one machine but excluded on another, making content hashes non-portable. Snapshot identity is a global property — two hashes are either equal or they are not, regardless of where they were computed. Allowing global exclusion would break that invariant.

### Why are `bin/` and `obj/` excluded by default?

Compiled output is environment-dependent. The same source produces different binary content on different machines, SDK versions, and operating systems. Including `bin/` and `obj/` in snapshots would make content hashes non-reproducible across environments, undermining the core determinism guarantee. Enable inclusion (`--include-build-output`) only for projects where tracking compiled artifacts is intentional and acceptable.

### Can I use dxs without an LLM?

Absolutely. dxs works as a general-purpose transactional file operation tool. You can write DX documents by hand, apply them with `dxs apply`, and use `dxs eval` to compare any two states of your codebase. The LLM integration is a use case, not a requirement.

---

## Errors and recovery

### I get "base mismatch" but I used the right handle

The workspace HEAD advanced between when you wrote the document and when you applied it. Check the current HEAD:

```bash
dxs snap list
```

Update `base=` in your document to match the current HEAD and reapply.

### I get "Session is locked by another process"

Another `dxs` invocation is holding `snaps.lock`, or a previous invocation crashed without releasing it. If you are certain no other process is running:

```bash
rm .dx/snaps.lock
```

### My workspace is in a strange state after a crash

Run the next `dxs apply` or `dxs snap checkout`. Crash recovery is automatic — the tool detects the leftover `pending_transaction` row and restores the workspace to the last committed state before proceeding.

If the automatic recovery fails, see [[Crash Recovery and Diagnostics]] for manual procedures.

### A binary file I care about is not in snapshots

dxs intentionally excludes binary files — files that cannot be decoded as one of the supported text encodings. Snapshots are a text-file protocol. Binary assets should be managed by git or another artifact store.

---

## Related pages

- [Getting Started](getting-started) — first steps with dxs
- [Core Concepts](core-concepts) — definitions of all key terms
- [Crash Recovery and Diagnostics](crash-recovery-and-diagnostics) — detailed recovery procedures
- [Roadmap and Versioning](roadmap-and-versioning) — known limitations and planned features
