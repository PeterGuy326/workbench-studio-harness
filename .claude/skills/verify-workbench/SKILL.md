---
name: verify-workbench
description: Drive the real workbench-harness CLI and web API on an isolated temp SQLite DB to prove a change works. Use when verifying features, reproducing bugs, or doing an overnight regression sweep.
---

# Verify workbench-harness

Prove behavior on the real CLI (`wh`) or FastAPI app (`build_app`), never from "it compiles" or exit-code-only claims. Always isolate state with a temporary `--db` and clean it up.

## 1. Doctor (environment sanity)

Run from repo root before driving anything:

```sh
uv run python -c "import workbench_harness; print('import ok')"
uv run wh validate
```

If import fails with `No module named 'workbench_harness'`, run `uv sync --group dev --reinstall` (recreates `.venv` entrypoints if the directory was renamed) and re-run.

## 2. Setup an isolated session

```sh
export VERIFY_DIR="$(mktemp -d /tmp/verify-workbench.XXXXXX)"
export VERIFY_DB="$VERIFY_DIR/state.db"
```

Never omit `--db "$VERIFY_DB"` when testing stateful CLI commands, and never write test artifacts into tracked directories.

## 3. Drive features

Match the change to feature areas in `references/features/README.md`. Each feature file lists entry points, commands, expected outcomes, and common false positives ("what usually lies"). Follow the README sweep order for broad regression passes.

Core CLI lifecycle commands (global flags like `--db` go before the subcommand):

```sh
uv run wh --db "$VERIFY_DB" cases                 # JSON array; case id is short slug like "creator"
uv run wh --db "$VERIFY_DB" validate src/workbench_harness/cases/01-creator.json
uv run wh --db "$VERIFY_DB" start creator        # prints JSON with "id" and initial "step"
uv run wh --db "$VERIFY_DB" runs
uv run wh --db "$VERIFY_DB" show <run-id>
uv run wh --db "$VERIFY_DB" surface <run-id>
```

Web API checks run in-process via FastAPI `TestClient` (no port binding needed) — see `references/features/web-api.md`.

## 4. Prove

Capture at least one concrete piece of evidence per affected feature:

- exact command + relevant stdout / JSON field values (assert on real values, e.g. status transitions, A2UI message types);
- HTTP status code + response JSON body from `TestClient`;
- saved artifact check (`export` to a fresh temp dir and read back a file, or assert no overwrite when exporting twice).

For UI / A2UI card logic also run `node --test tests/*.test.mjs`.

## 5. Clean up

```sh
rm -rf "$VERIFY_DIR"
git status --short
```

Confirm `git status --short` shows no stray generated files from verification (only intended code changes).
