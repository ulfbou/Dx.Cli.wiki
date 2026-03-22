# Configuration

dxs uses a layered configuration system. Values at a higher precedence level override those at lower levels.

---

## Precedence

```
command-line flag  >  session  >  local (workspace)  >  global  >  built-in default
```

Configuration is resolved once at startup into an in-memory merged map. `dxs config show-effective` displays the result.

---

## Storage locations

| Scope | Location | Managed by |
|---|---|---|
| Global | `~/.dx/snap.db` | `dxs config --global set` |
| Local (workspace) | `<root>/.dx/snap.db` | `dxs config set` (default) |
| Session | Stored in session row at init time | `%%DX` header args, CLI flags at init |
| Command-line | Process arguments | Flags on individual commands |

All values are stored as strings and interpreted at runtime.

---

## Configuration keys

### `session.require_base`

Controls whether a `base=` handle is required in mutating DX documents.

| Value | Behavior |
|---|---|
| `warn` | Accept documents without `base=` but emit a warning. **(default)** |
| `require` | Reject documents that do not include `base=`. |
| `ignore` | Accept documents without `base=` silently. |

**Recommendation:** use `require` in CI; `warn` or `require` in local development.

---

### `conflict.on_base_mismatch`

Behavior when the `base=` handle in a document does not match the current HEAD.

| Value | Behavior |
|---|---|
| `reject` | Abort the transaction. Exit code `3`. **(default)** |
| `warn` | Emit a warning and apply the document anyway. |
| `allow` | Apply silently regardless of the mismatch. |

**Warning:** setting `reject` to `warn` or `allow` globally is flagged by the tool. Base mismatch detection is a core safety mechanism — weaken it only at flag or session scope, never globally.

---

### `run.run_timeout`

Maximum execution time for commands launched by `%%REQUEST type="run"`, `dxs run`, and `dxs eval`, in milliseconds.

| Value | Behavior |
|---|---|
| `0` | No timeout. Command runs until it completes. **(default)** |
| positive integer | Kill the process tree after this many milliseconds. Exit code `124`. |

**Example:** set a 30-second timeout globally:
```
dxs config set --global run.run_timeout 30000
```

---

### `run.allowed_commands`

A JSON array of command prefix strings that are permitted to execute. An empty array (`[]`) means all commands are allowed.

| Value | Behavior |
|---|---|
| `[]` | All commands permitted. **(default)** |
| `["dotnet", "npm"]` | Only commands starting with `dotnet` or `npm` are allowed. |

**Example:**
```
dxs config set run.allowed_commands '["dotnet","git","npm"]'
```

---

### `snap.exclude`

A JSON array of path prefixes (relative to the workspace root) excluded from all snapshots in this workspace.

**Scope restriction:** this key cannot be set globally. Setting it globally would make snapshot content hashes non-portable across machines.

Built-in exclusions (`.dx/`, `.git/`, `.hg/`, `.svn/`, `node_modules/`, `.vs/`, `.idea/`) are always applied regardless of this setting and cannot be removed.

| Value | Behavior |
|---|---|
| `[]` | No additional exclusions. **(default)** |
| `["artifacts/","coverage/"]` | Exclude `artifacts/` and `coverage/` from all snapshots. |

**Example:**
```
dxs config set snap.exclude '["artifacts/","coverage/","tmp/"]'
```

---

### `snap.include_build_output`

Controls whether `bin/` and `obj/` directories are included in snapshots.

| Value | Behavior |
|---|---|
| `false` | Exclude `bin/` and `obj/`. **(default)** |
| `true` | Include `bin/` and `obj/` in snapshots. |

These directories are excluded by default because compiled artifacts make content hashes non-reproducible across environments. Enable this only for projects that intentionally track compiled output.

---

### `encoding.default_encoding`

The default character encoding applied when writing files via `%%FILE` blocks that do not specify an `encoding=` attribute.

| Supported values |
|---|
| `utf-8` **(default)**, `utf-8-no-bom`, `utf-8-bom`, `utf-16-le`, `utf-16-be`, `ascii`, `latin-1` |

---

### `encoding.default_line_endings`

The default line-ending treatment applied when writing files via `%%FILE` blocks.

| Value | Behavior |
|---|---|
| `preserve` | Keep whatever line endings are in the document body. **(default)** |
| `lf` | Normalize all line endings to `\n`. |
| `crlf` | Normalize all line endings to `\r\n`. |
| `cr` | Normalize all line endings to `\r`. |

---

### `git.record_git_sha`

Controls whether the current Git HEAD SHA is recorded alongside each snapshot.

| Value | Behavior |
|---|---|
| `true` | Record the Git SHA in the snapshot metadata when git is present. **(default)** |
| `false` | Skip Git SHA recording. |

The Git SHA is non-authoritative — it is stored for external traceability only and does not affect any dxs semantics.

---

## Commands

```bash
# Read a value (shows built-in default if not set)
dxs config get conflict.on_base_mismatch

# Set a local value
dxs config set conflict.on_base_mismatch reject

# Set a global value
dxs config set --global run.run_timeout 30000

# Remove a stored value (falls back to wider scope or default)
dxs config unset conflict.on_base_mismatch

# List all explicitly stored values at the active scope
dxs config list

# Show the fully resolved effective configuration
dxs config show-effective
```

---

## Effective configuration display

```
dxs config show-effective
```

```
Effective configuration (flag → session → local → global → default)

  Key                              Value       Source
  conflict.on_base_mismatch        reject      local
  encoding.default_encoding        utf-8       default
  encoding.default_line_endings    preserve    default
  git.record_git_sha               true        default
  run.allowed_commands             []          default
  run.run_timeout                  30000       global
  session.require_base             warn        default
  snap.exclude                     []          default
  snap.include_build_output        false       default
```

---

## Ignore set vs snap.exclude

These serve related but distinct purposes:

| | `snap.exclude` | Ignore set |
|---|---|---|
| Set via | `dxs config set` or `--exclude` at init | Computed at session init from built-ins + `snap.exclude` + `--artifacts-dir` |
| Scope | Workspace | Session (immutable for session lifetime) |
| When applied | At session init | Every snapshot computation |
| Can be changed after init? | The config value can change, but the ignore set for an existing session is fixed | No |

The ignore set is computed once at `dxs init` or `dxs session new` and stored in the session row. Changing `snap.exclude` in the config after a session is initialized does not affect that session — only new sessions.

---

## Related pages

- [Command Reference](command-reference) — `dxs config` subcommand reference
- [Getting Started](getting-started) — `--artifacts-dir` and `--exclude` at init time
- [Architecture](architecture) — where ignore set values are stored and how they are loaded
