# Run lifecycle via CLI

## What exists

Stateful run records in SQLite (`--db`), A2UI JSONL surface snapshots, event transitions (`act` and `dispatch`), notes, versioned export.

## Verified happy path (tested on an isolated DB)

Global option `--db` goes before the subcommand. Case IDs are short slugs (`creator`, see `uv run wh cases`).

```sh
export VERIFY_DIR="$(mktemp -d /tmp/verify-workbench.XXXXXX)"
export VERIFY_DB="$VERIFY_DIR/state.db"

uv run wh --db "$VERIFY_DB" start creator > "$VERIFY_DIR/start.json"
export RID="$(python3 -c "import json; print(json.load(open('$VERIFY_DIR/start.json'))['id'])")"
uv run wh --db "$VERIFY_DB" show "$RID"
uv run wh --db "$VERIFY_DB" surface "$RID" > "$VERIFY_DIR/surface.jsonl"

# Trigger one event transition: initial step is "write", revision 1 → "review", revision 2
uv run wh --db "$VERIFY_DB" act "$RID" prepare --revision 1 --values '{"title":"测试标题"}'
```

Assert on the JSON returned by `act` / `show`: `"step"` changes to `"review"` and `"revision"` increments to `2`.

Notes and export:

```sh
uv run wh --db "$VERIFY_DB" note "$RID" "verify note"
uv run wh --db "$VERIFY_DB" export "$RID" "$VERIFY_DIR/export1"          # exit 0
uv run wh --db "$VERIFY_DB" export "$RID" "$VERIFY_DIR/export1"          # refuses overwrite, exit 2
```

`uv run wh act --help` documents flags (`--revision` required, `--values` is a JSON object of changed fields; `surface.py: make_action` builds the full wire action from the JSONL surface). `dispatch` reads a wire action JSON from stdin (`--help` for details).

## Common false positives

- `start` exit 0 only proves the row was created. Read `show` / `surface` output to verify initial node and A2UI messages.
- `--values` passes partial changed fields; when unsure of field encoding, check `tests/test_web_cli.py` and `src/workbench_harness/cases/01-creator.json` first instead of guessing option types.
- Reusing a non-empty `$VERIFY_DB` across sweeps can mask stale-state bugs; reset per run.
- `tui` is interactive; don't hang a headless sweep on `wh tui` — `tests/test_tui.py` covers it via unit harness.
