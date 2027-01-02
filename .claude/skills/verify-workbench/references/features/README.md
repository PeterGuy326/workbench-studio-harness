# Feature map & sweep order

Sweep in this order when checking "did we break the app broadly?". Open only the feature file relevant to the change for targeted checks.

1. [cases-and-library.md](cases-and-library.md) — built-in cases, schema, validation, catalog, templates
2. [cli-runs.md](cli-runs.md) — run lifecycle: start, action/dispatch, state, A2UI surface, notes, export
3. [web-api.md](web-api.md) — FastAPI endpoints, pages, action round-trip, error payloads

End any full sweep with `uv run pytest` and `node --test tests/*.test.mjs` (cross-feature unit/contract suite).
