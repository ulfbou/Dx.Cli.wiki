# Command Reference

Full reference for every `dxs` command, subcommand, flag, and exit code.

---

## Invocation

```
dxs <command> [subcommand] [arguments] [options]
```

Options may appear before or after arguments. Short flags are available for all frequently used options.

---

## Global options

These options are accepted by most commands.

| Option | Short | Description |
|---|---|---|
| `--root <path>` | `-r` | Override workspace root. Default: nearest ancestor containing `.dx/`. |
| `--session <id>` | `-s` | Target a specific session. Default: most recent active session. |

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Execution failure (transaction rolled back, session error, unexpected error) |
| `2` | Parse or validation failure, invalid argument, workspace not initialized |
| `3` | Base-snapshot mismatch — `base=` does not match current HEAD |
| `124` | Command timeout (`dxs run`, `dxs eval`) |

---

## dxs init

Initialize a DX workspace and take the genesis snapshot `T0000`.

```
dxs init [path] [options]
```

| Argument / Option | Short | Description |
|---|---|---|
| `[path]` | — | Directory to initialize. Default: current directory. |
| `--session <id>` | `-s` | Session name for the genesis session. Default: timestamp-based. |
| `--artifacts-dir <path>` | `-a` | Directory excluded from all snapshots. |
| `--exclude <paths>` | `-x` | Comma-separated additional exclusions. |
| `--include-build-output` | `-b` | Include `bin/` and `obj/` in snapshots (excluded by default). |
| `--verbose` | `-v` | Emit detailed diagnostic output to stderr. |

Fails with exit code `1` if a `.dx/` directory already exists at or above the target path (nested workspaces are not allowed).

**Example:**
```
dxs init -s fix-null-ref -a ./artifacts
```

---

## dxs apply

Apply a DX document as an atomic transaction.

```
dxs apply [file] [options]
dxs apply -          # read from stdin
```

| Argument / Option | Short | Description |
|---|---|---|
| `[file]` | — | Path to a `.dx` document. Default: stdin (`-`). |
| `--root <path>` | `-r` | Override workspace root. |
| `--session <id>` | `-s` | Target session. |
| `--dry-run` | `-n` | Parse and validate without applying any changes. |
| `--verbose` | `-v` | Emit detailed diagnostic output. |

**Exit codes:**

| Code | Condition |
|---|---|
| `0` | Transaction committed. New snapshot handle printed to stdout. |
| `1` | Transaction failed. Working tree rolled back. |
| `2` | Parse or validation failure. No changes made. |
| `3` | `base=` mismatch. No changes made. |

**Examples:**
```bash
dxs apply change.dx
dxs apply change.dx --dry-run
cat change.dx | dxs apply -
dx pack src/ | llm-cli | dxs apply -    # LLM-in-the-loop pipeline
```

---

## dxs snap

Manage snapshots within a session.

### dxs snap list

List all snapshots for the current session.

```
dxs snap list [options]
```

### dxs snap show

Display metadata and optionally the file manifest for a specific snapshot.

```
dxs snap show <handle> [options]
```

| Option | Short | Description |
|---|---|---|
| `--files` | `-f` | List all files in the snapshot with their sizes. |
| `--root <path>` | `-r` | Override workspace root. |
| `--session <id>` | `-s` | Target session. |

Exit code `2` when the handle does not exist.

### dxs snap diff

Compute the file-level difference between two snapshots.

```
dxs snap diff <from> <to> [options]
```

| Argument / Option | Short | Description |
|---|---|---|
| `<from>` | — | Baseline snap handle (e.g. `T0000`). |
| `<to>` | — | Candidate snap handle (e.g. `T0005`). |
| `--path <filter>` | `-p` | Scope the diff to paths beginning with this prefix. |
| `--root <path>` | `-r` | Override workspace root. |
| `--session <id>` | `-s` | Target session. |

When no differences are found, prints `No differences found.` and exits with `0`.

**Example:**
```
dxs snap diff T0000 T0005 --path src/
```

### dxs snap checkout

Restore the working tree to the state of a specified snapshot.

```
dxs snap checkout <handle> [options]
```

Checkout is a forward operation: it does not rewrite history. The restored state is recorded as a new snapshot with `checkout-of=<handle>` metadata. If the restored content hash matches an existing snapshot, that handle is reused.

---

## dxs session

Manage sessions within a workspace.

### dxs session list

```
dxs session list [options]
```

Lists all sessions with their HEAD snapshot and open/closed status.

### dxs session new

```
dxs session new [id] [options]
```

Registers a new session and takes a genesis snapshot `T0000` of the current working tree.

| Option | Short | Description |
|---|---|---|
| `--artifacts-dir <path>` | `-a` | Directory excluded from all snapshots in this session. |
| `--exclude <paths>` | `-x` | Additional exclusions. |
| `--include-build-output` | `-b` | Include `bin/` and `obj/`. |
| `--root <path>` | `-r` | Override workspace root. |

The new session does not become the active session automatically. Use `--session <id>` on subsequent commands to target it.

### dxs session show

```
dxs session show [id] [options]
```

Displays HEAD snapshot, total snapshot count, and recent activity.

### dxs session close

```
dxs session close [id] [options]
```

Marks a session as closed. Non-destructive: all data is retained. A closed session can still be targeted with `--session <id>`.

---

## dxs log

Display the transaction log for the current session.

```
dxs log [options]
```

| Option | Short | Description |
|---|---|---|
| `--session <id>` | `-s` | Show log for a specific session. |
| `--root <path>` | `-r` | Override workspace root. |
| `--limit <count>` | `-n` | Maximum entries to display, newest first. Default: `20`. |

Shows both successful and failed transactions. Each entry records direction (`llm`/`tool`), resulting snapshot handle, success status, and timestamp.

---

## dxs pack

Bundle workspace files into a read-only DX document for use as LLM context.

```
dxs pack <path> [options]
```

| Argument / Option | Short | Description |
|---|---|---|
| `<path>` | — | File or directory to pack. Default: `.` |
| `--root <path>` | `-r` | Override workspace root for relative path computation. |
| `--out <file>` | `-o` | Output file. Default: stdout. |
| `--session-header` | — | Prepend a `%%DX` header to produce a valid standalone document. |
| `--tree` | — | Prepend a directory tree as a `%%NOTE` block. |
| `--file-type <ext>` | `-f` | Include only files with this extension (e.g. `.cs`). |
| `--lines <spec>` | — | Include only specified lines. Format: `path:N-M`. |
| `--metadata` | `-m` | Emit a `%%NOTE` metadata block before each `%%FILE` block. |

Each eligible file is emitted as `%%FILE path="..." readonly="true"`. Binary files and excluded directories are silently skipped.

Output is always UTF-8 without BOM.

**Examples:**
```bash
dxs pack src/ --file-type .cs --tree --out context.dx
dxs pack src/main.cs --lines "src/main.cs:30-60" --out snippet.dx
dxs pack src/ | llm-cli     # pipe directly into an LLM
```

---

## dxs run

Execute a shell command against the working tree or an isolated snapshot.

```
dxs run <command> [options]
```

| Argument / Option | Short | Description |
|---|---|---|
| `<command>` | — | Shell command to execute. |
| `--snap <handle>` | — | Run against this snapshot in isolation. Working tree unchanged. Default: HEAD. |
| `--timeout <seconds>` | `-t` | Command timeout. `0` = no timeout. |
| `--artifacts-dir <path>` | `-a` | Directory for command output (excluded from snapshots). |
| `--root <path>` | `-r` | Override workspace root. |
| `--session <id>` | `-s` | Target session. |

When `--snap` is specified, the snapshot is materialized into a temporary directory, the command runs there, and the directory is deleted afterward. The working tree is never modified.

Exit code `2` when the specified snap handle does not exist. Exit code `124` on timeout.

**Examples:**
```bash
dxs run "dotnet test"
dxs run --snap T0002 "dotnet test --filter Category=Unit"
dxs run --snap T0005 --timeout 60 "dotnet run --project bench/"
```

---

## dxs eval

Materialize two snapshots, run the same command against each, and evaluate the results.

```
dxs eval <snap-a> <snap-b> <command> [options]
```

| Argument / Option | Short | Description |
|---|---|---|
| `<snap-a>` | — | Baseline snapshot handle. |
| `<snap-b>` | — | Candidate snapshot handle. |
| `<command>` | — | Shell command to run against both. |
| `--pass-if <expr>` | `-p` | Pass condition (see below). Default: `b-passes`. |
| `--timeout <seconds>` | `-t` | Per-snapshot timeout. |
| `--sequential` | — | Run serially instead of concurrently. |
| `--label-a <name>` | — | Display label for snap-a. Default: handle. |
| `--label-b <name>` | — | Display label for snap-b. Default: handle. |
| `--artifacts-dir <path>` | — | Directory for command outputs. |
| `--root <path>` | `-r` | Override workspace root. |
| `--session <id>` | `-s` | Target session. |

**Pass conditions:**

| Expression | Passes when |
|---|---|
| `b-passes` | Candidate exit code is `0` (default) |
| `exit-equal` | Both exit codes are identical |
| `both-pass` | Both exit codes are `0` |
| `no-regression` | Candidate exit code ≤ baseline exit code |

**Exit codes:**

| Code | Meaning |
|---|---|
| `0` | Pass condition satisfied |
| `1` | Pass condition not satisfied, or `DxException` thrown |
| `2` | Invalid `--pass-if` expression |

**Examples:**
```bash
dxs eval T0000 T0005 "dotnet test" --pass-if b-passes
dxs eval T0000 T0005 "dotnet run --project bench/" --pass-if no-regression
dxs eval T0000 T0005 "dotnet test" --label-a baseline --label-b candidate
```

---

## dxs config

Read and write configuration values.

```
dxs config <command> [options]
```

**Scope flags** (apply to all config subcommands):

| Option | Short | Description |
|---|---|---|
| `--global` | `-g` | Target `~/.dx/snap.db`. |
| `--local` | `-l` | Target `<root>/.dx/snap.db`. Default. |

### dxs config get

```
dxs config get <key>
```

Prints the effective value. When the key has no stored value, the built-in default is shown with a `(default)` suffix.

### dxs config set

```
dxs config set <key> <value>
```

Exit code `2` for unknown keys or for attempting to set `snap.exclude` globally.

### dxs config unset

```
dxs config unset <key>
```

Removes the stored value at the active scope. Falls back to a wider scope or built-in default on subsequent reads.

### dxs config list

```
dxs config list
```

Lists only explicitly set values at the active scope. Use `show-effective` to see defaults.

### dxs config show-effective

```
dxs config show-effective [options]
```

Displays the fully resolved configuration after applying all precedence rules, with source annotation (`local`, `global`, or `default`).

**Precedence order (highest to lowest):** command-line flag → session → local → global → built-in default

---

## Related pages

- [Configuration](configuration) — all nine config keys with valid values and defaults
- [The DX Document Format](dx-document-format) — `%%FILE`, `%%PATCH`, `%%FS`, `%%REQUEST` block reference
- [CI and Eval](ci-and-eval) — `dxs eval` pipeline patterns
- [Getting Started](getting-started) — step-by-step first use
