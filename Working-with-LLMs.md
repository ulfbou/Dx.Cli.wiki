# Working with LLMs

dxs is designed to be the safety layer between an LLM and your codebase. This page covers the patterns that make that integration reliable.

---

## The core workflow

```
1. Pack context → send to LLM
2. LLM returns a DX document
3. Apply the document (dxs apply)
4. Read the result (new handle or error)
5. Feed result back to LLM
6. Repeat
```

In shell form:
```bash
dxs pack src/ | llm-cli | dxs apply -
```

Each cycle: the LLM sees the current workspace state, proposes changes, and dxs applies them atomically. If anything fails, the workspace is untouched and the LLM gets an error to reason about.

---

## Providing context: dxs pack

Before asking an LLM to make changes, pack the relevant files into a read-only DX document:

```bash
# All .cs files with a directory tree
dxs pack src/ --file-type .cs --tree --out context.dx

# A specific file with line numbers
dxs pack src/Cache.cs --metadata --out cache.dx

# A focused line range
dxs pack src/Cache.cs --lines "src/Cache.cs:35-65" --out snippet.dx
```

The packed document uses `readonly="true"` on every `%%FILE` block, so even if the LLM echoes the file blocks back, they will not cause writes.

---

## The `base=` discipline

The most important habit when working with LLMs is `base=` discipline.

**Every mutating document must include `base=` set to the current HEAD.**

```
%%DX v1.3 session=fix-null-ref author=llm base=T0004
```

Without `base=`, dxs cannot verify that the LLM is reasoning about the actual current state. If the workspace has advanced since the LLM last saw it, the LLM's patch targets may be wrong, and a partial application is worse than a clean rejection.

When you apply a document and the base does not match:

```
Transaction rejected: base mismatch
  Expected: T0004
  Actual:   T0006
No mutations applied.
```

The correct response is to re-fetch the current state and resubmit with `base=T0006`.

**Enforce it in config:**
```
dxs config set session.require_base require
```

---

## Prompting for DX documents

When prompting an LLM to generate a DX document, include the current snap handle explicitly:

```
Current workspace state: T0004
Session: fix-null-ref

Here is the relevant file:
[packed context.dx contents]

Task: Fix the null dereference on line 42. Gate on dotnet build.
Respond with a DX document using base=T0004.
```

The LLM should respond with:

```
%%DX v1.3 session=fix-null-ref author=llm base=T0004

%%NOTE
    [reasoning]
%%ENDBLOCK

%%PATCH path="src/Cache.cs"
[hunks]
%%ENDBLOCK

%%REQUEST type="run"
    dotnet build 2>&1
%%ENDBLOCK

%%END
```

---

## Run gates as quality control

A `%%REQUEST type="run"` block inside a mutating document acts as a **gate**: if the command exits non-zero, the entire transaction rolls back.

This is the mechanism that makes LLM-proposed changes safe:

```
%%PATCH path="src/Cache.cs"
    [the LLM's change]
%%ENDBLOCK

%%REQUEST type="run"
    dotnet build 2>&1
%%ENDBLOCK

%%REQUEST type="run"
    dotnet test --no-build 2>&1
%%ENDBLOCK
```

Both gates must pass for the snapshot to be committed. If the build fails, the patch is rolled back automatically — no manual cleanup needed.

**Encourage the LLM to always include a build gate:**

> "Always include `%%REQUEST type="run"` with `dotnet build` as the last block. If the build fails, I want the change rolled back."

---

## Branching and exploration

When an LLM wants to try two approaches:

**Approach A:**
```
%%DX v1.3 session=optimize author=llm base=T0007

%%NOTE
    Trying Span<T> for the hot path.
%%ENDBLOCK

%%PATCH path="src/Processor.cs"
    [span approach]
%%ENDBLOCK

%%REQUEST type="run"
    dotnet build 2>&1
%%ENDBLOCK

%%END
```

If the build succeeds → `T0008`. If it fails → workspace is still at `T0007`.

Either way, the LLM can try the second approach:
```
%%DX v1.3 session=optimize author=llm base=T0007   ← same base

%%NOTE
    Trying ArrayPool instead.
%%ENDBLOCK

%%PATCH path="src/Processor.cs"
    [arraypool approach]
%%ENDBLOCK
...
```

Because failed transactions leave the workspace unchanged, multiple approaches can be tried against the same base without any manual reset.

---

## Reading results

After applying a document, the tool returns a result. The LLM should read the result before generating the next document.

**On success:**
```
%%RESULT for="run" status="ok" exit-code="0"
    Build succeeded.
        0 Warning(s)
        0 Error(s)
%%SNAP id="T0005" parent="T0004"
%%ENDBLOCK
%%ENDBLOCK
```

The LLM extracts `T0005` from the `%%SNAP` block and uses it as `base=` in the next document.

**On failure:**
```
%%RESULT for="run" status="error" exit-code="1"
    src/Cache.cs(42,5): error CS0103: 'cache' does not exist
    Transaction rolled back. Workspace unchanged at T0004.
%%ENDBLOCK
```

The workspace is still at `T0004`. The LLM re-examines the error and resubmits with `base=T0004`.

---

## Session management for LLM sessions

Start a named session for each focused task:

```bash
dxs session new fix-null-ref
dxs apply fix.dx --session fix-null-ref
```

Close it when done:
```bash
dxs session close fix-null-ref
```

This keeps the snap graph organized and makes it easy to export and inspect a complete session:

```bash
dxs log --session fix-null-ref --format dx > fix-null-ref.dxlog
```

---

## Reviewing what the LLM changed

After a session, you can inspect every change:

```bash
# See all snapshots
dxs snap list

# See what changed between genesis and HEAD
dxs snap diff T0000 T0008

# See the file-level changes for one step
dxs snap diff T0004 T0005

# Re-run tests against any specific snapshot
dxs run --snap T0003 "dotnet test"
```

This is the audit trail. Every step the LLM took, every build it gated on, every intermediate state — all preserved and inspectable.

---

## Common mistakes

**Omitting `base=` in a mutating document**

The document applies to whatever state the workspace happens to be in. If the LLM's understanding of the file is stale, patches may apply to the wrong lines.

**Using the wrong snap handle for `base=`**

The LLM should extract the handle from the last `%%SNAP` block it received. Using a cached or hallucinated handle causes a `base=` mismatch rejection (exit code `3`).

**Generating snap IDs**

The LLM must never generate its own snap IDs (`T0005`, `T0006`, etc.). Snap IDs are assigned by the tool and must be taken from `%%SNAP` blocks in the tool's responses.

**Applying without a build gate**

Without a run gate, a syntactically valid but logically broken patch commits a broken snapshot. Always gate on at least a build.

---

## Related pages

- [The DX Document Format](dx-document-format) — complete block reference
- [Transaction Lifecycle](transaction-lifecycle) — how run gates interact with the commit/rollback cycle
- [CI and Eval](ci-and-eval) — using `dxs eval` to compare LLM-proposed changes against a baseline
- [Command Reference](command-reference) — `dxs pack`, `dxs apply`, `dxs run`
