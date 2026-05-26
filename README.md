# ML Pipeline Template — End-to-End Test Suite

End-to-end regression tests for [builds_bootstrap](https://github.com/ramleo/builds_bootstrap) — the ML Pipeline Template.

Validates the full user journey across **5 suites and 58 checks**, from `bootstrap.py` execution to a live FastAPI prediction endpoint.

---

## What It Tests

| Suite | Name | Checks |
|---|---|---|
| 1 | Bootstrap & Project Creation | 13 |
| 2 | ML Pipeline Artifacts | 13 |
| 3 | App & Dockerfile Generation | 17 |
| 4 | Live API via uvicorn | 17 |
| 5 | Docker Build & Smoke Tests | 8 |

---

## Requirements

- Python 3.9+
- `builds_bootstrap` repo on your machine (or use `--from-github` to download `bootstrap.py` directly)
- Docker (for Suite 5 only — skipped with `--fast`)
- `gh` CLI authenticated (for Suite 3 GitHub push checks)

No `pip install` needed — stdlib only.

---

## Usage

Run from the **`builds_bootstrap` repo root**:

```bash
# Fast mode — skips Docker suite (~5 min)
python3 tests/run_e2e.py --fast

# Full run including Docker build (~10 min)
python3 tests/run_e2e.py

# Single suite
python3 tests/run_e2e.py --suite 1   # bootstrap & project creation
python3 tests/run_e2e.py --suite 2   # ML pipeline artifacts
python3 tests/run_e2e.py --suite 3   # app.py & Dockerfile content
python3 tests/run_e2e.py --suite 4   # live API (uvicorn)
python3 tests/run_e2e.py --suite 5   # Docker smoke tests

# Test the published GitHub version of bootstrap.py
python3 tests/run_e2e.py --from-github --fast
```

Or run standalone (downloads bootstrap.py from GitHub automatically):

```bash
curl -O https://raw.githubusercontent.com/ramleo/ml-pipeline-tests/main/run_e2e.py
python3 run_e2e.py --from-github --fast
```

---

## Suite Details

### Suite 1 — Bootstrap & Project Creation
- `bootstrap.py` exists and is syntactically valid
- Runs end-to-end with piped inputs (project name, CSV path, platform, GitHub, launch choice)
- Project folder created with timestamped name
- All 13 required template files present
- `.ml_config.json` has all required keys
- `.venv/` created with working Python; sklearn/pandas/fastapi/uvicorn importable
- Setup scripts (`bootstrap.py`, `start.sh`, `init.py`) NOT copied into project

### Suite 2 — ML Pipeline Artifacts
- `models/final_pipeline.pkl` loads with joblib
- `models/label_encoder.pkl` exists
- EDA plots saved to `plots/`
- `docs/auto_summary.md` with required sections
- Pipeline predicts correctly on a sample row
- `predict_proba` returns 2-class probabilities

### Suite 3 — App & Dockerfile Generation
- `app.py` is syntactically valid with `/health`, `/predict`, `/predict/batch`
- `InputData` Pydantic model with correct feature fields
- Returns `probabilities` for classification
- Multi-stage `Dockerfile` with non-root user, port 8000, uvicorn CMD
- `.dockerignore` present

### Suite 4 — Live API via uvicorn
- Server starts on a free port
- `GET /health` → 200 `{"status": "ok"}`
- `POST /predict` → 200 with `prediction` + `probabilities`
- Missing optional fields are imputed (not rejected)
- `POST /predict/batch` → 2 results
- `GET /docs` (Swagger UI) → 200

### Suite 5 — Docker Build & Smoke Tests
- `docker build` succeeds
- Container starts and responds to `/health` and `/predict`
- Container cleans up correctly

---

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | All tests passed |
| `1` | One or more tests failed |

Suitable for use in CI pipelines.

---

## Related

- Template repo: [github.com/ramleo/builds_bootstrap](https://github.com/ramleo/builds_bootstrap)
- Bootstrap script: `curl -O https://raw.githubusercontent.com/ramleo/builds_bootstrap/main/bootstrap.py`

---

MIT License
