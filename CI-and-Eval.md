# CI and Eval

dxs is designed to integrate directly into CI pipelines. The snap graph provides artifact lineage, `dxs eval` provides a regression gate, and the session log provides a replayable audit trail.

---

## The core CI primitive: `dxs eval`

`dxs eval` runs the same command against two snapshots in parallel (or serially) and evaluates the results against a pass condition.

```bash
dxs eval <baseline-snap> <candidate-snap> <command> --pass-if <condition>
```

This is the regression gate. It answers: *did this change make things worse?*

```bash
dxs eval T0000 T0005 "dotnet test --configuration Release" --pass-if b-passes
```

```
eval: dotnet test --configuration Release
  baseline  (T0000):  exit=0  duration=4.2s  passed=142  failed=0
  candidate (T0005):  exit=0  duration=4.1s  passed=143  failed=0
  result: PASS (b-passes, +1 test)
```

---

## Pass conditions

| Condition | Passes when |
|---|---|
| `b-passes` | Candidate exit code is `0` **(default)** |
| `both-pass` | Both exit codes are `0` |
| `exit-equal` | Both exit codes are identical (allows both to fail equally) |
| `no-regression` | Candidate exit code ≤ baseline exit code |

**Choose the right condition:**

- `b-passes`: use when the baseline state is known-good and you require the candidate to pass outright.
- `no-regression`: use for incremental changes where the baseline may already have some failures and you only want to ensure the candidate does not add new ones.
- `exit-equal`: use for exploratory comparison where you want to verify behavior is unchanged in either direction.
- `both-pass`: use in CI where neither state is allowed to fail.

---

## Basic CI pipeline structure

A typical CI pipeline using dxs has three stages:

**Stage 1 — Initialize and snapshot the candidate**

```bash
dxs init -s ci-run-$BUILD_ID -a ./artifacts
# (CI system has already checked out the candidate code)
# T0000 is now the candidate state
```

**Stage 2 — Build gate**

```bash
cat <<'EOF' | dxs apply -
%%DX v1.3 session=ci-run-$BUILD_ID author=tool base=T0000

%%REQUEST type="run"
    dotnet build --configuration Release 2>&1
%%ENDBLOCK

%%END
EOF
```

This is a read-only document. It runs the build and records the result. If the build fails, exit code is `1` and the pipeline stops.

**Stage 3 — Test regression gate**

```bash
# Baseline is the last known-good state from your artifact store
dxs eval T0000-baseline T0000 "dotnet test --configuration Release --no-build" \
    --pass-if b-passes \
    --label-a "last-good" \
    --label-b "candidate-$BUILD_ID"
```

---

## Parallel vs sequential execution

By default, `dxs eval` materializes and runs both snapshots concurrently. This is safe because `dxs run` operates against temporary isolated directories — neither run touches the workspace or the database.

```bash
# Concurrent (default) — faster
dxs eval T0000 T0005 "dotnet test"

# Sequential — use when the command needs exclusive port or filesystem access
dxs eval T0000 T0005 "dotnet test" --sequential
```

---

## Benchmarking and performance regression

```bash
dxs eval T0000 T0005 \
    "dotnet run --project bench/ --no-build -- --filter ProcessorBench --exporters json" \
    --pass-if no-regression \
    --artifacts-dir ./artifacts \
    --timeout 120
```

Use `--artifacts-dir` when the benchmark writes output files. They will not be captured in any snapshot.

Use `--pass-if no-regression` when a performance regression is defined by a non-zero exit code from the benchmark runner (i.e. the runner itself implements the threshold check).

---

## Isolated snapshot execution with `dxs run`

When you want to run a command against a specific snapshot without comparing:

```bash
dxs run --snap T0002 "dotnet test --filter Category=Unit"
dxs run --snap T0002 --timeout 60 "dotnet run --project bench/"
```

The snapshot is materialized in a temporary directory. The working tree is never modified. The temporary directory is deleted when the command completes.

This is equivalent to one leg of `dxs eval`.

---

## Exporting and replaying sessions

A complete CI session can be exported as a log for archival or cross-environment replay:

```bash
dxs log --session ci-run-042 --format dx > session-042.dxlog
```

To replay in a clean workspace:
```bash
dxs init ./clean-workspace
dxs apply session-042.dxlog    # tool detects .dxlog and replays in order
```

This re-executes every transaction in the session. Replay stability guarantees that the resulting snapshot content hashes are identical to the original session's (filesystem state only — run results may differ across environments).

---

## GitHub Actions example

```yaml
name: dxs CI

on: [push, pull_request]

jobs:
  build-and-test:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install dxs
        run: winget install ulfbou.dxs --silent

      - name: Initialize workspace
        run: dxs init -s ci-${{ github.run_id }} -a ./artifacts

      - name: Build gate
        run: |
          dxs apply - <<'EOF'
          %%DX v1.3 session=ci-${{ github.run_id }} author=tool base=T0000

          %%REQUEST type="run"
              dotnet build --configuration Release 2>&1
          %%ENDBLOCK

          %%END
          EOF

      - name: Test gate
        run: |
          dxs eval T0000 T0000 \
            "dotnet test --configuration Release --no-build 2>&1" \
            --pass-if b-passes \
            --session ci-${{ github.run_id }}
```

*Note: in this example both legs of eval use `T0000` — this runs the tests once and checks that they pass. To compare against a known baseline, store the baseline snap hash from the last successful run and reference it.*

---

## Snap artifacts in CI

The snapshot database (`snap.db`) is a build artifact. Persist it between CI runs to enable cross-run comparisons:

```yaml
      - name: Cache dxs workspace
        uses: actions/cache@v4
        with:
          path: .dx/snap.db
          key: dxs-${{ github.ref }}-${{ github.sha }}
          restore-keys: dxs-${{ github.ref }}-
```

With a cached database, you can use the previous run's HEAD as the baseline in `dxs eval`.

---

## Exit code conventions in scripts

```bash
#!/usr/bin/env bash
set -e

dxs eval T0000 T0005 "dotnet test" --pass-if b-passes
EC=$?

if [ $EC -eq 0 ]]; then
    echo "Regression gate: PASS"
elif [ $EC -eq 1 ]]; then
    echo "Regression gate: FAIL"
    exit 1
elif [ $EC -eq 2 ]]; then
    echo "Eval configuration error"
    exit 2
fi
```

Base mismatch exits with `3`, which is distinct from general failure (`1`) for CI scripting:

```bash
dxs apply change.dx
EC=$?

if [ $EC -eq 3 ]]; then
    echo "Base mismatch — fetch current state and retry"
fi
```

---

## Related pages

- [Command Reference](command-reference) — `dxs eval`, `dxs run`, `dxs apply` full flag reference
- [Transaction Lifecycle](transaction-lifecycle) — how run gates inside documents interact with snapshot commit
- [Working with LLMs](working-with-llms) — using eval to compare LLM-proposed changes against a baseline
- [Snap Graph](snap-graph) — how materialized snapshots relate to the session DAG
