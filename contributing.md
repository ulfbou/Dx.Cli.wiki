# Contributing

Thank you for your interest in contributing to dxs. This page covers principles, workflow, code requirements, and conventions you need to know before submitting a change.

---

## Design principles

Every proposed change should be evaluated against these principles:

**Atomicity is non-negotiable.** Either all mutations in a transaction apply, or none do. No change may introduce partial application, silent failure, or a state where the workspace diverges from any committed snapshot.

**The session log is authoritative.** Any change that derives ordering, handles, or identity from anything other than `session_log.id` is non-compliant with the vNext spec. See [[Architecture]].

**Determinism is a hard requirement.** Given the same session log and the same initial working tree, any conforming implementation must produce the same snapshot content hashes in the same handle sequence. Changes that introduce non-determinism (e.g. timestamp-based ordering, random identifiers) are not acceptable.

**The ignore set is immutable for a session's lifetime.** Once computed at init, it cannot change. Changes that alter the ignore set mid-session would make snapshot hashes unstable.

**Sister-tool conventions.** dxs shares the `.dx/` directory with other tools. Use `snap.db` as the database filename and `snaps.lock` as the lock filename. Do not use `dx.db` or `.dx/lock`. Do not occupy names that might conflict with other tools in this space.

---

## Workflow

1. Fork the repository on GitHub.
2. Create a branch from `main` with a descriptive name: `fix/eval-double-materialise`, `feat/session-export`.
3. Make your changes.
4. Run the full integration test suite (see below). All 19 sections must pass with zero failures.
5. Open a pull request against `main` with a clear description of what the change does and why.

---

## Running the tests

The integration test suite is in `tests/foundation-tests.sh`. It requires the CLI to be built first.

```bash
# Build
dotnet build src/Dx.Cli/Dx.Cli.csproj -c Debug

# Run the full suite
bash tests/foundation-tests.sh
```

The suite creates a temporary workspace under `/f/tmp/dx.cli.tests/run/` (configurable at the top of the script). It is safe to delete this directory at any time.

The test script exits `0` when all tests pass and `1` when any test fails. The failure list is printed at the end.

```
# 97/97 passed, 0 failed, 0 skipped
# all tests passed
```

**Do not submit a PR with failing tests.** If a test failure is a pre-existing bug unrelated to your change, note it explicitly in the PR description.

---

## Code style

The codebase targets .NET 10 with C# latest (`LangVersion = preview`). Specific conventions:

**Nullability:** nullable reference types are enabled (`<Nullable>enable</Nullable>`). All public and internal APIs must be null-annotated. Use `string?` for optional strings, not `string` with a null check.

**Primary constructors:** prefer primary constructors for types that are primarily data containers or that receive their dependencies at construction time. The existing pattern in `DxDispatcher`, `RollbackEngine`, and `SnapshotWriter` is the model.

**Dapper queries:** use verbatim string literals for SQL. Column aliases must match property names exactly (case-insensitive). Use `@paramName` for all parameters — never string interpolation in SQL.

**File access:** use `BlobStore` for all file content reads and writes to the database. Use `SqliteBlob` for streaming — do not load large files into `byte[]` unless unavoidable.

**Error handling:** throw `DxException` for all domain errors. Use the correct `DxError` enum value. CLI commands catch `DxException` and call `HandleDxException` — do not write to `Console` or `AnsiConsole` from core library code.

**Logging:** all diagnostic output goes through `IDxLogger`. Never write to `Console.Error` or `Console.Out` from `Dx.Core`. The CLI layer owns the console.

**XML documentation:** all public, protected, and internal members must have `<summary>` documentation. `<param>`, `<returns>`, and `<exception>` where applicable.

---

## Adding a new command

1. Create a `Settings` class and a `Command` class in `src/Dx.Cli/Commands/`.
2. The settings class inherits from `CommandSettings` or `SnapBaseSettings` etc. as appropriate.
3. The command class inherits from `DxCommandBase<TSettings>` and implements `ExecuteAsync`.
4. Register the command in `Program.cs` using `config.AddCommand<>()` or `config.AddBranch()`.
5. Add a corresponding section to `tests/foundation-tests.sh`.
6. Add documentation to the [[Command Reference]] wiki page.

---

## Adding a new config key

1. Add the key to `ConfigScope.Defaults` in `ConfigCommands.cs`.
2. Add it to `ConfigScope.LocalOnlyKeys` if it must not be set globally.
3. Add a row to the `Configuration` wiki page with valid values, default, and scope restriction.
4. Add a test to section 16 of `foundation-tests.sh`.

---

## Schema migrations

New database schema changes must:

1. Be additive in Phase 1 (new columns nullable, new indexes, no column removal).
2. Have a corresponding migration in the `Migrations.All` list with the next version number.
3. Be idempotent (`CREATE TABLE IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS`).
4. Not break existing `snap.db` files created by prior versions without a migration gate.

Column removal, table renaming, and non-nullable column additions to existing tables require a multi-phase migration. Discuss in an issue before implementing.

---

## What belongs in vNext vs. now

**Appropriate for the current release cycle (v0.2.x):**
- Bug fixes in the existing command surface
- New CLI commands that use the existing storage layer
- Additional test coverage
- Documentation improvements

**Not appropriate until vNext is finalized:**
- Changes to `session_log` schema (no `log_id` column until Phase 1 migration ships)
- Removing `pending_transaction` table
- Changes to handle derivation logic
- `dxs doctor` command (requires vNext invariants to be active)

See [[Roadmap and Versioning]] for the migration phases.

---

## Submitting bug reports

Include:

1. dxs version (`dxs --version`)
2. OS and architecture
3. The exact command that failed
4. The full output (stdout and stderr)
5. If applicable, a minimal `.dx` document that reproduces the issue
6. The relevant portion of `snap.db` if the issue involves database state (use `sqlite3 .dx/snap.db .dump > dump.sql`)

---

## Related pages

- [Architecture](architecture) — design constraints that affect all contributions
- [Roadmap and Versioning](roadmap-and-versioning) — what is in scope for the current release cycle
- [Crash Recovery and Diagnostics](crash-recovery-and-diagnostics) — understanding the state model before touching storage code
