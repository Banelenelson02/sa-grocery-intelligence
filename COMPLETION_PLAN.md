# SA Grocery Intelligence: completion plan

> Prepared 4 December 2026. Target: 31 January 2027. This is a proposed scope, not a claim of completion or a guarantee of delivery. Check the latest branch and update this checklist as work progresses.

## Release objective

Finish a trustworthy, reproducible grocery price analytics platform with an offline demo and optional live/historical ingestion.

## Audit baseline

Repository includes Python ETL, PostgreSQL, FastAPI, React, Airflow DAG files, price trends and a budget-aware basket endpoint. README records a 30 October local snapshot of 13 products, 4 stores and 558 records; these are historical documented values, not a current measurement. Main checks passed on 18 November 2026. Source access is plan-dependent.

Start by inspecting:
- `README.md`
- `etl/pipeline.py`
- `etl/extract/`
- `db/migrations/`
- `api/routers/basket.py`
- `dags/`
- `frontend/src/`
- `tests/`

## Implementation checklist

### 1. Reproducible data and source contracts

- [ ] Run the baseline pipeline and tests with an isolated database. Create a versioned, clearly labelled synthetic or permitted sample fixture and a no-API demo path.
- [ ] Keep observed, historical and sample prices distinct; document source, date, unit, currency, store and limitations. Never claim live retailer coverage from seeded data.
- [ ] Improve product/category mapping, quantity/unit normalization and rejection reasons; ensure API restrictions are surfaced.

**Acceptance criteria:** Offline demo works without a paid key; repeated loads are idempotent and provenance stays visible.

### 2. Analytics and basket accuracy

- [ ] Verify price freshness and deterministic latest-price selection, money rounding, missing items and duplicate request rejection.
- [ ] Test single-store and split-store baskets, exact budgets, incomplete baskets and empty datasets. Clearly state when transport costs are excluded.
- [ ] Review category mapping and trend/inflation labels; do not present project-level changes as official CPI.

**Acceptance criteria:** Hand-calculated fixtures match API output; missing prices never appear as a misleading complete basket.

### 3. Scheduling and frontend

- [ ] Exercise Airflow DAGs in a disposable environment or document a tested manual scheduler fallback. Report partial/failed extraction and retry behavior.
- [ ] Show price dates, provenance and data availability in the UI; handle API failures, loading and empty states; verify mobile layout.

**Acceptance criteria:** A scheduled or repeatable run exposes useful status and the UI communicates data limitations.

### 4. Release

- [ ] Run pytest, frontend build and CI checks. Verify fresh Docker Compose startup and migration/seed behavior.
- [ ] Update API docs, data dictionary, README and recorded demo; include actual measured coverage only.

**Acceptance criteria:** Reviewer can reproduce an end-to-end demo and understand data limitations without buying an API plan.

## Verification commands

```sh
docker compose up -d --build
python -m pytest
cd frontend && npm ci && npm run build
# Use a disposable database and documented environment; do not reset existing volumes.
```

## Out of scope for this release

Machine-learning recommendations, automated retailer scraping, real-time guarantees and broad paid data coverage.

## Copy this prompt into Codex

```text
You are helping me finish SA Grocery Intelligence for my portfolio. Read COMPLETION_PLAN.md and the current repository instructions, README, tests, git status and relevant source files. Compare the plan against the actual current branch; do not repeat completed work. Start with the first incomplete phase only. Report the baseline and proposed files to change. Work on a feature branch, preserve existing behavior, and make small testable changes. Use installed skills only where useful: Agent Skills for engineering, Ponytail for simplicity, Graphify for architecture and Playwright for applicable browser checks. Do not install tools, use paid APIs, expose secrets, push, merge, deploy, change production data or perform destructive actions without my explicit approval. Use synthetic data and an isolated test environment. Run relevant tests, report exact commands and results (including failures or unavailable checks), update the checklist only for verified work, and explain your engineering decisions so I can learn. Stop after the phase and recommend the next step.
```

For later sessions: tell Codex to read this file again, review the current branch and continue from the first unchecked acceptance criterion. Never mark a task complete just because code exists.

## Definition of done

- [ ] The core workflow works from a fresh checkout using documented setup.
- [ ] Relevant automated tests pass and actual results are recorded.
- [ ] Known limitations and security/privacy considerations are documented.
- [ ] README, screenshots or demo accurately describe implemented functionality.
- [ ] No secrets, personal data or paid dependencies are needed for the portfolio demo.

## Progress log

| Date | Phase / commit | Tests and outcome | Next step |
| --- | --- | --- | --- |
| 2026-12-04 | Completion plan added | Implementation not started by this documentation change | Verify baseline |
