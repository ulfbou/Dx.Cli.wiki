# The DX Document Format

A DX document is a plain-text, bidirectional communication protocol between a tool (or LLM) and the dxs runtime. Every exchange — applying a change, reading a file, running a test — is expressed as a DX document.

---

## Document structure

```
%%DX v1.3 [key=value ...]
[blocks]
%%END
```

Every document begins with a `%%DX` header line and ends with `%%END`. The body is a sequence of typed blocks, each delimited by `%%TOKEN` at column zero and terminated by `%%ENDBLOCK`.

---

## Delimiter rule

Block delimiters are recognized **only at column zero** — the start of a line, with no leading whitespace. This is the escape mechanism: any line in a block body that looks like a delimiter simply needs to be indented.

```
%%FILE path="src/example.cs"
    // This is safe body content
    %%this looks like a delimiter but is indented — ignored by the parser
    public class Foo {}
%%ENDBLOCK
```

**Convention:** indent all block body content by exactly 4 spaces. The parser strips one level of indentation (4 spaces or 1 tab) from every body line.

---

## Header arguments

```
%%DX v1.3 session=fix-null-ref author=llm base=T0004 root=./src
```

| Argument | Required | Description |
|---|---|---|
| `session` | Recommended | Session identifier. Must match an initialized session. |
| `author` | Optional | `llm` or `tool`. Recorded in the session log. |
| `base` | Required for mutations | The snap handle the document was authored against. If this does not match the current HEAD, the document is rejected. |
| `root` | First document only | Workspace root path. Inherited by subsequent documents in the session. |
| `target` | Optional | Runtime/toolchain hint (e.g. `dotnet10`, `node22`). Informational only. |
| `readonly` | Optional | `true` to assert the document contains no mutations. Rejected if mutations are present. |
| `artifacts_dir` | Optional | Directory for run outputs that should not be included in snapshots. |

---

## Block types

dxs defines exactly seven block types. No others exist.

| Block | Direction | Advances state? |
|---|---|---|
| `%%FILE` (write) | LLM → Tool | Yes — part of transaction |
| `%%PATCH` | LLM → Tool | Yes — part of transaction |
| `%%FS` (mutating ops) | LLM → Tool | Yes — part of transaction |
| `%%REQUEST` | LLM → Tool | No |
| `%%RESULT` | Tool → LLM | No (carries `%%SNAP`, does not create it) |
| `%%NOTE` | Both | No |
| `%%SNAP` | Tool → LLM | Is the state node — nested in `%%RESULT` |

---

## `%%FILE` — Write a file

Use `%%FILE` to create a new file or fully replace an existing one. For targeted edits to an existing file, use `%%PATCH` instead.

```
%%FILE path="src/utils.cs" [encoding="utf-8"] [readonly="true"] [lines="40-80"]
    [file content]
%%ENDBLOCK
```

**Arguments:**

| Argument | Default | Description |
|---|---|---|
| `path` | required | Path relative to workspace root |
| `encoding` | `utf-8` | Target encoding when writing to disk |
| `readonly` | `false` | When `true`, the block is informational — the file is not written |
| `lines` | (all) | Line range shown. Informational when packing a partial view. |
| `create` | `true` | When `false`, fail if the file does not already exist |
| `if-contains` | — | Precondition: existing file must contain this string |
| `if-line` | — | Precondition: format `N:pattern` — line N must contain pattern |

**LLM writing a file:**
```
%%FILE path="src/utils.cs"
    using System;

    namespace MyApp
    {
        public static class Utils
        {
            public static string Sanitize(string input) => input.Trim().ToLower();
        }
    }
%%ENDBLOCK
```

**Tool providing a file for context (read-only):**
```
%%FILE path="src/utils.cs" readonly="true"
    [file content]
%%ENDBLOCK
```

---

## `%%PATCH` — Surgically edit a file

Use `%%PATCH` for targeted, localized changes to an existing file. A patch block contains one or more **hunks**, each with its own operation and target.

```
%%PATCH path="src/main.cs"
@@ [operation] [target]
    [content]
@@
%%ENDBLOCK
```

If any hunk fails its precondition, the **entire transaction rolls back**. There is no partial application.

### Hunk operations

**Replace:**
```
@@ replace lines=36-38
    if (result is not null)
        Console.WriteLine(result.Value);
@@

@@ replace pattern="Console.WriteLine(result)"
    Console.WriteLine(result ?? defaultValue);
@@

@@ replace pattern="TODO" all="true"
    // Implemented
@@
```

**Insert:**
```
@@ insert after-line=10
    using System.Diagnostics;
@@

@@ insert before-pattern="public class Foo"
    [Serializable]
@@

@@ insert after-pattern="using System;"
    using System.Linq;
@@
```

**Delete:**
```
@@ delete lines=5-7
@@

@@ delete pattern="// TEMP:"
@@

@@ delete pattern="Console.Write" all="true"
@@
```

### Pattern matching

- `pattern=` matches **literal strings**, not regular expressions
- Match the most unique portion of the target line
- Prefer `lines=N-M` when you have confirmed line numbers from a prior `%%REQUEST type="file"`

---

## `%%FS` — Filesystem operations

```
%%FS op="..." [arguments]
%%ENDBLOCK
```

All `%%FS` mutations participate in the document transaction and roll back on failure.

**Move a file:**
```
%%FS op="move" from="src/helpers.cs" to="src/utils/helpers.cs"
%%ENDBLOCK
```

**Delete a file:**
```
%%FS op="delete" path="src/old.cs"
%%ENDBLOCK
```

With `if-exists="true"`, a missing path is silently ignored rather than causing an error.

**Delete a directory:**
```
%%FS op="delete" path="src/legacy/" recursive="true"
%%ENDBLOCK
```

**Re-encode a file:**
```
%%FS op="encode" path="src/legacy.cs" to="utf-8-no-bom" line-endings="lf"
%%ENDBLOCK
```

Supported `to` values: `utf-8`, `utf-8-no-bom`, `utf-8-bom`, `utf-16-le`, `utf-16-be`, `ascii`, `latin-1`

**Checkout (restore entire workspace to a snap):**
```
%%FS op="checkout" snap="T0003"
%%ENDBLOCK
```

**Restore a single file:**
```
%%FS op="restore" path="src/main.cs" snap="T0003"
%%ENDBLOCK
```

---

## `%%REQUEST` — Ask for information or execute a command

Read-only operations. They do not modify the workspace and do not produce snapshots.

```
%%REQUEST type="..." [arguments]
    [optional body]
%%ENDBLOCK
```

**Fetch file content:**
```
%%REQUEST type="file" path="src/main.cs" lines="35-60"
%%ENDBLOCK

%%REQUEST type="file" path="src/main.cs" snap="T0002"
%%ENDBLOCK
```

**Directory tree:**
```
%%REQUEST type="tree" path="src/" depth="2"
%%ENDBLOCK
```

**Search:**
```
%%REQUEST type="search" path="src/" pattern="Console.WriteLine" file-type=".cs"
%%ENDBLOCK
```

**File metadata:**
```
%%REQUEST type="metadata" path="src/main.cs"
%%ENDBLOCK
```

**Diff between snaps:**
```
%%REQUEST type="diff" from="T0001" to="T0004" path="src/main.cs"
%%ENDBLOCK
```

**List all snaps:**
```
%%REQUEST type="snaps"
%%ENDBLOCK
```

**Run a command:**
```
%%REQUEST type="run"
    dotnet build 2>&1
%%ENDBLOCK
```

When `%%REQUEST type="run"` appears inside a **mutating document**, it acts as a **run gate**: a non-zero exit code triggers rollback of all mutations in the document. When it appears in a read-only document, failure is reported but nothing rolls back.

---

## `%%RESULT` — Tool response

All tool responses use this single block type. Errors use `status="error"`.

```
%%RESULT for="run" status="ok" exit-code="0"
    Build succeeded.
        0 Warning(s)
        0 Error(s)
%%SNAP id="T0005" parent="T0004"
%%ENDBLOCK
%%ENDBLOCK
```

```
%%RESULT for="run" status="error" exit-code="1"
    src/main.cs(42,5): error CS0103: 'cache' does not exist
    Transaction rolled back. Workspace unchanged at T0004.
%%ENDBLOCK
```

The `%%SNAP` block nested inside a `%%RESULT` is emitted after every successful mutating transaction. The LLM uses the handle it contains as the `base=` for its next document.

---

## `%%SNAP` — Snapshot state node

Emitted by the tool inside `%%RESULT` after a successful transaction.

```
%%SNAP id="T0005" parent="T0004"
%%ENDBLOCK
```

For checkout operations:
```
%%SNAP id="T0009" parent="T0008" checkout-of="T0003"
%%ENDBLOCK
```

The LLM never generates snap IDs. It only references IDs received from the tool.

---

## `%%NOTE` — Human-readable annotation

No executable effect. Used for reasoning, explanation, or documentation.

```
%%NOTE
    Cache.Get() returns CacheEntry? — nullable.
    Line 42 dereferences unconditionally. Adding null guard and fallback log.
%%ENDBLOCK
```

---

## Execution order within a document

When a document contains both mutation blocks and `%%REQUEST type="run"` blocks, execution order is:

1. All mutation blocks (`%%FILE`, `%%PATCH`, `%%FS`) execute first, in document order
2. All `%%REQUEST type="run"` blocks execute after, in document order

Each run block observes the fully-mutated working tree and the filesystem side-effects of all prior run blocks.

---

## Complete example

```
%%DX v1.3 session=fix-null-ref author=llm base=T0004

%%NOTE
    Cache.Get() returns CacheEntry? — nullable.
    Line 42 dereferences unconditionally. Adding null guard with fallback log.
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

If the build succeeds, the tool responds:

```
%%DX v1.3 session=fix-null-ref author=tool

%%RESULT for="run" status="ok" exit-code="0"
    Build succeeded.
        0 Warning(s)
        0 Error(s)
%%SNAP id="T0005" parent="T0004"
%%ENDBLOCK
%%ENDBLOCK

%%END
```

The LLM's next document uses `base=T0005`.

---

## Related pages

- [Transaction Lifecycle](transaction-lifecycle) — how the five phases map to block execution
- [Snap Graph](snap-graph) — how `%%SNAP` nodes form the session's DAG
- [Working with LLMs](working-with-llms) — patterns for writing effective DX documents
