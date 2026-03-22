# dxs — Developer Snapshot CLI

**dxs** is a transactional command-line tool for deterministic workspace mutation, snapshotting, and differential execution. It is designed for use alongside LLM-assisted development workflows, giving every AI-driven change a rollback point, an audit trail, and a regression gate.

---

## What problem does dxs solve?

When an LLM edits your codebase, three things are missing:

- **Atomicity.** If the LLM's change partially applies — a patch succeeds but the build fails — your working tree is in an inconsistent state with no automatic recovery.
- **Auditability.** There is no built-in record of exactly what changed, when, and in what order across a session.
- **Reproducibility.** There is no way to run the same command against two different points in the session and compare the results.

dxs closes all three gaps through a single primitive: the **transaction snapshot**.

---

## How it works in one paragraph

You initialize a workspace (`dxs init`), which captures the current working tree as snapshot `T0000`. Each time you apply a DX document (`dxs apply`), dxs validates the change, executes it atomically against the working tree, runs any build or test gate you declared, and — only if everything succeeds — commits the result as the next snapshot (`T0001`, `T0002`, ...). If anything fails, the working tree is restored exactly to where it was. The full sequence of snapshots forms an auditable, replayable session log.

---

## Current status

| Component | Version | Status |
|---|---|---|
| CLI (`dxs`) | 0.2.0 | Stable |
| DX Protocol | v1.3 | Stable |
| State model | vNext | In migration |
| `dxs doctor` | — | Planned (vNext) |

---

## Wiki pages

### Getting started
- [[Getting Started]] — Install, initialize, apply your first change
- [[Core Concepts]] — Workspace, session, snap, transaction, DX document

### Reference
- [[The DX Document Format]] — Complete block reference with examples
- [[Command Reference]] — Every command and flag, with exit codes
- [[Configuration]] — All nine config keys, precedence rules, scopes

### How it works
- [[Transaction Lifecycle]] — The five phases, atomicity, rollback
- [[Snap Graph]] — DAG structure, branching, checkout, status transitions
- [[Crash Recovery and Diagnostics]] — Pending transactions, recovery, corruption detection

### Workflows
- [[Working with LLMs]] — Prompt patterns, `base=` discipline, branching workflows
- [[CI and Eval]] — Pipeline integration, regression gates, `dxs eval`

### Internals
- [[Architecture]] — State model layers, identity vs projection, storage design

### Project
- [[Roadmap and Versioning]] — v0.2.0 scope, vNext migration plan, known limitations
- [[Contributing]] — Principles, code style, sister-tool conventions, test requirements
- [[FAQ]] — Common questions, dxs vs git, design decisions

---

## Quick start

```bash
# Install (Windows)
winget install ulfbou.dxs

# Initialize a workspace
dxs init

# Apply a DX document
dxs apply changes.dx

# See what changed
dxs snap diff T0000 T0001

# Run tests against two snapshots and compare
dxs eval T0000 T0001 "dotnet test"
```

---

## Installation

**Windows (recommended)**
```
winget install ulfbou.dxs
```

**Manual / cross-platform**

Download a self-contained binary from the [GitHub Releases page](https://github.com/ulfbou/dx/releases) and place it on your `PATH`. No .NET installation required.

---

*dxs is open source under the MIT license. Source: [github.com/ulfbou/dx](https://github.com/ulfbou/dx)*
