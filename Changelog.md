# Changelog — ml-samd-validator

Format follows [Keep a Changelog](https://keepachangelog.com/). Dates are commit dates from `git log`. No tagged releases exist; `pyproject.toml` declares version `0.1.0`.

## [Unreleased]
- Docs: add `Changelog.md` and `overview_architecture.md` (branch `docs/standard-docs`).

## 2026-09-22
### Added
- `SopReview` / `SopReviewFinding` schemas: a `sop-review-tool` 21 CFR 820 gap analysis can be attached to a `ProposedChange`. SOP gaps can only lower a `PccpDecision` confidence band, never raise it, and never change the decision. Gaps are listed in the report and JSON export; schema docs and `dashboard/src/types.ts` updated; tests added in `tests/test_core.py`.

## 2026-09-20
### Added
- Phase 1: scaffold of FastAPI app, Vite dashboard, `pyproject.toml`, README, MIT license.
- Phase 2: Pydantic v2 schemas (baseline, PCCP, snapshot, model card) and tests.
- Phase 3: drift detection, PCCP evaluation and subgroup fairness with three-band confidence routing.
- Phase 4: model card, PDF / Markdown / JSON report generator, `ValidationEvidence` schema and documentation (`docs/validation-evidence-schema.md`, `docs/validation-evidence.schema.json`).
- Phase 5: FastAPI endpoints (baseline, PCCP, snapshot, drift, model card) and React dashboard with seed mode.
- Phase 6: 100% branch coverage (per commit message), CI and Pages workflows, README rewrite, `main` branch.
- Phase 7: portfolio polish, ML/regulatory bridge in README, architecture doc backlink.
- README: dashboard screenshot, table of contents, core use case, badges, related-project links (`traceability-matrix-dhf`, `part11-audit-trail`).
### Changed
- Band routing: confidence is now verdict-conditional, so a well-powered stable result is HIGH and passes through.
- README: GitHub owner set; owner placeholder note removed.

## Not built (planned)
- MLflow / DVC registry integration (roadmap P03, planned Feb 2027, not built).
- A coverage-failure gate in CI: `ci.yml` runs `pytest --cov --cov-branch` but sets no `--cov-fail-under`, so the 100% figure is reported, not enforced.
- Persistence: baselines, PCCPs, snapshots and decisions are held in memory (`app/main.py`).
