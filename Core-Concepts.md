# Core Concepts

Understanding five concepts is enough to use dxs confidently. This page defines them precisely and shows how they relate to each other.

---

## Workspace

A **workspace** is a directory that contains a `.dx/` folder. Everything dxs does is scoped to one workspace at a time.

```
myproject/
  .dx/          ← workspace database (snap.db, snaps.lock)
  src/
  tests/
  README.md
```

The workspace root is fixed at `dxs init` time and stored in the database. All file paths in DX documents are relative to this root. Paths that would escape the root (e.g. `../../etc`) are rejected outright.

The `.dx/` directory is always excluded from snapshot computation and cannot be overridden.

---

## Session

A **session** is a named, ordered sequence of transactions within a workspace. Sessions are independent: two sessions over the same workspace have separate snapshot graphs and no shared state.

```
dxs init -s fix-null-ref        # creates session "fix-null-ref"
dxs session new performance-run # creates a second session
```

Each session has exactly one current HEAD — the most recent successfully committed snapshot. When you run `dxs apply`, it operates against the HEAD of the current session.

**Session lifecycle:**

```
init / session new → [transactions] → session close
```

Closing a session is non-destructive. All snapshots and log entries are retained. A closed session can still be targeted explicitly with `--session <id>`.

---

## Snapshot (Snap)

A **snapshot** is an immutable, complete record of the state of every text file in the workspace at a specific point in time.

Key properties:

- A snap captures the **entire workspace**, not just changed files. Every text file under the root is included (subject to the ignore set).
- A snap is identified by a **handle** — a sequential label like `T0000`, `T0001`, `T0002`. Handles are session-scoped: `T0003` in session A and `T0003` in session B are independent.
- Handles are **deterministic** and **gap-free**. Given the same session log, any conforming implementation produces the same handle sequence.
- Snaps are **never deleted**. Even rejected branches remain in the graph.

**Content identity** is separate from the handle. Two snaps with the same content (e.g. a checkout back to an earlier state) share a content hash but get distinct handles.

**T0000** is special. It is the genesis snap — the state of the workspace at `dxs init` time. It is always available for diff, checkout, and eval.

---

## Transaction

A **transaction** is the unit of change in dxs. It corresponds to one DX document that contains at least one mutation.

A transaction is **atomic**: either all mutations in the document apply and a new snapshot is committed, or no mutations apply and the workspace is restored to exactly where it was. There is no partial success.

The lifecycle has five phases:

1. **Validation** — parse the document, check `base=`, validate paths
2. **Pre-snap** — record the pre-mutation state for rollback
3. **Execution** — apply mutations, then run any `%%REQUEST type="run"` gates
4. **Commit** — hash the resulting working tree, assign a new handle, persist
5. **Rollback** (on any failure) — restore from pre-snap, emit error

See [[Transaction Lifecycle]] for the full protocol.

---

## DX Document

A **DX document** is the medium through which all changes flow. It is a plain-text file with a specific block structure.

```
%%DX v1.3 session=fix-null-ref author=llm base=T0004

%%NOTE
    Fixing the null dereference on line 42 of Cache.cs.
%%ENDBLOCK

%%PATCH path="src/Cache.cs"
@@ replace lines=42
    if (result is not null)
        return result.Value;
    Log.Warn("Cache miss: " + key);
    return defaultValue;
@@
%%ENDBLOCK

%%REQUEST type="run"
    dotnet build 2>&1
%%ENDBLOCK

%%END
```

Every document starts with a `%%DX` header and ends with `%%END`. The body is a sequence of typed blocks.

A document is either **mutating** (contains `%%FILE`, `%%PATCH`, or mutating `%%FS` blocks) or **read-only** (contains only `%%REQUEST` and `%%NOTE` blocks). Read-only documents do not produce snapshots.

The `base=` field is the safety mechanism. It declares which snapshot the document was authored against. If the workspace HEAD has moved since then, the document is rejected before any mutations are applied.

See [[The DX Document Format]] for the complete block reference.

---

## How the concepts relate

```
Workspace
  └── Session (one or more)
        ├── Snap graph: T0000 → T0001 → T0002 → ...
        ├── Session log (append-only, authoritative)
        └── HEAD (points to most recent snap)

DX Document
  └── Applied to a Session
        ├── Validated against HEAD (base= check)
        └── Produces a new Snap (on success)
             or restores to HEAD (on failure)
```

---

## What dxs is not

- **Not a replacement for git.** dxs does not track branches, remotes, or commit messages. It is a session-scoped safety and auditability layer that works independently of your VCS.
- **Not a build system.** `%%REQUEST type="run"` executes commands, but dxs does not manage dependencies, toolchains, or environments.
- **Not hermetic.** Run results depend on the host environment. The same session log replayed on a different machine may produce different run outputs. What is guaranteed is that the *filesystem state* — snap content hashes — is reproducible.

---

## Glossary

| Term | Definition |
|---|---|
| **Workspace** | A directory managed by dxs, identified by a `.dx/` subdirectory |
| **Root** | The absolute path of the workspace, fixed at init time |
| **Session** | An ordered sequence of transactions with an independent snap graph |
| **Snap** | An immutable complete record of workspace file state |
| **Handle** | A session-scoped sequential label for a snap (`T0000`, `T0001`, …) |
| **HEAD** | The most recent successfully committed snap in a session |
| **Transaction** | An atomic application of one DX document |
| **DX document** | A structured plain-text file expressing mutations and/or requests |
| **Ignore set** | The set of paths excluded from snap computation, fixed at session init |
| **Genesis snap** | `T0000` — the snapshot taken at session initialization |
| **Run gate** | A `%%REQUEST type="run"` block inside a mutating document; failure triggers rollback |
