# AI Projects by Datshin

A portfolio of small, working AI and Human Data Management projects: data quality, annotation QA, LLM evaluation, AI operations, and AI applied to rebar detailing and BIM. Projects are added one at a time.

Each project lives in its own folder under `projects/`, runs on its own, and includes sample data, tests and documentation. All data is synthetic or publicly licensed. The projects are built with AI assistance as a learning and portfolio exercise.

## Progress

Published: 6

| # | Project | Category | Stack | Tests |
|---|---|---|---|---|
| 001 | [Human-in-the-Loop Rebar QA System](projects/hdm-001-human-in-the-loop-rebar-qa) | F: HDM + Rebar | Python, SQLite, pytest | 28 passed |
| 002 | [AI Annotation Quality Control Dashboard](projects/hdm-002-annotation-quality-control-dashboard) | A: Human Data Management | Python, pandas, Streamlit, Plotly, pytest | 23 passed |
| 003 | [LLM Response Evaluation and Scoring Engine](projects/hdm-003-llm-response-evaluation-scoring-engine) | B: AI Training & LLM Evaluation | Python (standard library), pytest | 38 passed |
| 004 | [Automated BBS Validator](projects/hdm-004-automated-bbs-validator) | C: Rebar Detailing & Structural AI | Python, openpyxl, pytest | 77 passed |
| 005 | [Human Data Operations KPI Dashboard](projects/hdm-005-human-data-operations-kpi-dashboard) | E: AI Project Management & Operations | Python, pandas, HTML/SVG, pytest | 19 passed |
| 006 | [Multi-Annotator Agreement Analyzer](projects/hdm-006-multi-annotator-agreement-analyzer) | A: Human Data Management | Python (standard library), pytest | 30 passed |

Test counts were re-run on 2026-12-08 (Python 3.13, Linux): all 215 tests pass. CI runs each project's suite on Python 3.10 and 3.12 (`.github/workflows/ci.yml`).

## Where things are

- `projects/` — one folder per project
- `portfolio_index.md` — searchable index
- `project_registry.csv` / `project_registry.json` — machine-readable registry
- `skills_matrix.md` — skills covered so far
- `portfolio_roadmap.md` — category targets and phases
- `execution_history.md` — run log
- `quality_metrics.md` — the author's self-assessment against a publishing rubric (not an external review)
