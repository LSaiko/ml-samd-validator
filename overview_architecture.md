# Architecture overview — ml-samd-validator

Concise map. Full design, band definitions and statistics rationale: [docs/architecture.md](docs/architecture.md). Evidence export contract: [docs/validation-evidence-schema.md](docs/validation-evidence-schema.md).

## Purpose
Evaluate a deployed model's periodic performance snapshots against a locked baseline and a Predetermined Change Control Plan (PCCP), and emit structured evidence for a human reviewer. It does not train models, classify clinical inputs, or make go/no-go decisions.

## Module map
| Path | Role |
|---|---|
| `schemas/models.py` | Pydantic v2 models (`extra="forbid"`): `ModelBaseline`, `PerformanceSnapshot`, PCCP, `ProposedChange`, `SopReview`, `ModelCard`, reports, `ValidationEvidence` |
| `app/core.py` | `detect_drift`, `evaluate_change`, `check_subgroups`; z-test and confidence logic |
| `app/report.py` | `build_model_card`, `render_markdown`, `render_pdf` (reportlab), `export_json` |
| `app/main.py` | FastAPI: `/health`, `/baseline`, `/pccp`, `/snapshot`, `/drift/{id}`, `/pccp/evaluate`, `/pccp/log/{id}`, `/model-card/{id}` |
| `dashboard/` | React / TypeScript / Vite; drift chart, PCCP log, subgroup table; seed data when `VITE_API_BASE` is unset |
| `tests/` | `test_api`, `test_core`, `test_report`, `test_schemas` |
| `.github/workflows/` | `ci.yml` (ruff, mypy, pytest with branch coverage on Python 3.12 and 3.13; dashboard `tsc` and build), `pages.yml` (dashboard to GitHub Pages) |

## Data flow
```
ModelBaseline (locked) + PerformanceSnapshot (+ optional PCCP)
  -> detect_drift   : per-metric two-proportion z-test -> verdict + confidence + band
  -> check_subgroups: same test per subgroup x metric
ProposedChange (+ optional SopReview) + PCCP
  -> evaluate_change: pre-authorized | requires new submission | insufficient information
all findings -> build_model_card -> ValidationEvidence -> Markdown / PDF / JSON
```
State (baselines, PCCPs, snapshots, decisions) is held in in-memory dicts in `app/main.py`.

## Key decisions
- **Summary statistics, not raw scores.** Snapshots carry metrics and sample size, so PSI / KL divergence does not apply; a two-proportion z-test is used (see `docs/architecture.md`).
- **Verdict-conditional confidence.** Stable verdicts use an equivalence-style probability (TOST idea), so thin samples get a low band instead of a free pass. Introduced in commit `e4eb36d` (2026-09-20).
- **Three-band routing** HIGH >= 0.80, AMBIGUOUS 0.55-0.79, LOW < 0.55; `requires_human_review` unless overall HIGH and all stable.
- **SOP evidence can only demote.** `app/core.py` notes that SOP gaps lower a band; interpreting a gap is left to the human.
- **Strict schemas.** `extra="forbid"` on owned models; `SopReviewFinding` uses `extra="ignore"` because the producer is another repo.
- **IEC 62304 class derived from SaMD risk class** (I->A, II->B, III/IV->C), marked provisional.

## Constraints
Python >= 3.12, Pydantic v2, `pathlib.Path` only, secrets via `os.getenv`, no albumentations. See `CLAUDE.md`.

## Known limitations
- In-memory store (code comment: swap for sqlite if persistence is needed).
- Calibration-slope SE is approximated as `1/sqrt(n)` (documented simplification).
- CI reports coverage but does not fail below a threshold.
- Demo data is synthetic; no real model is validated.

## Planned, not built
MLflow / DVC model registry with validator-gated promotion (roadmap P03, planned Feb 2027). Nothing in this repo integrates with MLflow or DVC today.

## Regulatory framing
Research / portfolio use. Reports use IEC 62304 and ISO 14971 language and state that they are evidence, not a release decision; no compliance claim is made.
