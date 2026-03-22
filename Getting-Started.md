# Getting Started

This page walks you from zero to a functioning dxs workspace in about five minutes.

---

## Prerequisites

- Windows x64 or arm64 (Linux and macOS: use the manual install)
- No .NET runtime required — the binary is self-contained

---

## Installation

### Windows via WinGet (recommended)

```
winget install ulfbou.dxs
```

Verify:
```
dxs --version
```

### Manual install

1. Download the latest ZIP for your platform from the [Releases page](https://github.com/ulfbou/dx/releases).
2. Extract `dxs.exe` (Windows) or `dxs` (Linux/macOS).
3. Place the binary somewhere on your `PATH`.

---

## Step 1 — Initialize a workspace

Navigate to your project directory and run:

```
dxs init
```

This creates a `.dx/` directory containing the workspace database and takes the first snapshot, `T0000`, of every text file under the current directory.

```
Initialized DX workspace
  Root:    /home/user/myproject
  Session: session-20260320-141500
  Genesis: T0000
```

The genesis snapshot `T0000` represents your project exactly as it existed before any dxs-managed change. You can always return to it.

### Options

| Option | Description |
|---|---|
| `dxs init [path]` | Initialize at a specific directory instead of CWD |
| `-s, --session <id>` | Give the genesis session a meaningful name |
| `-a, --artifacts-dir <path>` | Exclude a directory (e.g. CI output) from all snapshots |
| `-x, --exclude <paths>` | Comma-separated additional paths to exclude |
| `-b, --include-build-output` | Include `bin/` and `obj/` in snapshots (excluded by default) |

**Example with a named session:**
```
dxs init -s fix-null-ref
```

---

## Step 2 — Inspect the genesis snapshot

```
dxs snap list
```

```
Snap graph
└── T0000  2026-03-20 14:15:00  ← HEAD
```

```
dxs snap show T0000 --files
```

Lists every file captured in `T0000`.

---

## Step 3 — Apply your first change

DX changes are expressed in **DX documents** — plain text files with a specific format. Here is the simplest possible document that creates a new file:

```
%%DX v1.3 session=fix-null-ref author=llm base=T0000

%%FILE path="src/notes.txt"
    Added by dxs.
%%ENDBLOCK

%%END
```

Save this as `change.dx` and apply it:

```
dxs apply change.dx
```

On success:
```
→ T0001
```

On failure (e.g. wrong `base=`):
```
Transaction rejected: base mismatch
  Expected: T0000
  Actual:   T0001
No mutations applied.
```

---

## Step 4 — See what changed

```
dxs snap diff T0000 T0001
```

```
diff T0000 → T0001
  added    src/notes.txt
```

---

## Step 5 — Run something against a snapshot

```
dxs run --snap T0000 "echo hello from T0000"
```

The working tree is untouched. The command runs against a temporary materialization of `T0000`.

---

## Step 6 — Roll back to a previous snapshot

```
dxs snap checkout T0000
```

This restores the working tree to `T0000` exactly — files added since then are deleted, files modified are restored. The checkout itself is recorded as a new snapshot so nothing is lost.

---

## Next steps

- [Core Concepts](core-concepts) — understand workspace, session, snap, and transaction
- [The DX Document Format](dx-document-format) — learn how to write DX documents
- [Command Reference](command-reference) — full reference for every command
- [Working with LLMs](working-with-llms) — patterns for AI-assisted development sessions
