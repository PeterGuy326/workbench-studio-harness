# FastAPI web API and pages

## What exists

`build_app(store, ...)` in `src/workbench_harness/web.py`. Pages: `/`, `/embed`; JSON API under `/api/*`. Reference test client pattern in `tests/test_web_cli.py`.

## Verified in-process harness (no port binding)

Always use a fresh temp `Store`. Case IDs come from `/api/cases[].id` (e.g. `"creator"`); create body key is `caseId`.

```sh
uv run python - "$VERIFY_DIR/web.db" <<'PY'
import json
import sys
from pathlib import Path
from fastapi.testclient import TestClient
from workbench_harness.store import Store
from workbench_harness.surface import make_action
from workbench_harness.web import build_app

db = Path(sys.argv[1])
with TestClient(build_app(Store(db)), base_url="http://127.0.0.1:18028") as c:
    h = c.get("/api/health")
    assert h.status_code == 200, h.text
    cases = c.get("/api/cases")
    assert cases.status_code == 200 and len(cases.json()) == 8, cases.text
    slug = cases.json()[0]["id"]
    r = c.post("/api/runs", json={"caseId": slug})
    assert r.status_code == 201, r.text
    state = r.json()
    rid = state["id"]
    assert c.get(f"/api/runs/{rid}").status_code == 200
    wire = [json.loads(s) for s in c.get(f"/api/runs/{rid}/surface").text.splitlines()]
    body = make_action(wire, "prepare", {"title": "t"}).model_dump(mode="json", exclude_none=True)
    res = c.post(f"/api/runs/{rid}/action", json=body, headers={"Idempotency-Key": "verify-1"})
    assert res.status_code == 200 and res.json()["step"] == "review", res.text
    bad = c.post("/api/runs", json={"caseId": "nonexistent-case-slug"})
    assert bad.status_code in (400, 404, 422), bad.text
    print("web smoke ok:", rid, "step:", res.json()["step"])
PY
```

## Common false positives

- Checking only `/api/health` misses broken action/surface serialization. Always run one create → read surface → post `/api/runs/{rid}/action` round-trip when action handling changes.
- `post /api/runs` returns 201, not 200.
- Replaying with the same `Idempotency-Key` returns `replayed: true`; omitting the key on a second identical action returns 409 (expected behavior per `tests/test_web_cli.py`, not a bug).
