# Cases, schema, catalog, validation

## What exists

8 built-in case JSON files in `src/workbench_harness/cases/` (`01-creator` … `08-weekly`), JSON Schema output, component catalog, starter template.

## Entry points & commands

```sh
uv run wh cases                                  # lists all built-in cases (expect 01..08 slugs)
uv run wh validate                               # validates all built-in cases, exit 0
uv run wh validate <path-to-case.json>           # validates one case file
uv run wh schema > "$VERIFY_DIR/schema.json"     # compare with docs/case.schema.json when model changed
uv run wh catalog > "$VERIFY_DIR/catalog.json"   # non-empty component catalog JSON
uv run wh init "$VERIFY_DIR/custom.json"         # creates a starter case JSON
uv run wh validate "$VERIFY_DIR/custom.json"     # freshly generated template must pass validation
```

Negative path:

```sh
uv run wh validate "$VERIFY_DIR/does-not-exist.json"   # non-zero exit, clean error (no traceback)
```

## Common false positives

- `validate` passing on a hand-edited file does not prove `start` or `act` works on it; run it through one transition in `cli-runs.md`.
- Editing `recipe.py` fields without regenerating `docs/case.schema.json` leaves committed schema stale.
