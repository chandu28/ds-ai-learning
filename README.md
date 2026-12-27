# Data Science & AI Engineering

A hands-on learning and project portfolio focused on Data Science, Applied Machine Learning, and AI Engineering.

## Objectives

- Strengthen Python, SQL, statistics, and machine learning fundamentals.
- Build end-to-end data science and machine learning projects.
- Develop practical AI engineering skills.
- Apply software engineering and testing best practices.
- Create production-oriented, reproducible solutions.

## Technology Stack

| Area | Tools |
|---|---|
| Programming | Python 3.14 |
| Data Analysis | NumPy, Pandas, SciPy |
| Visualization | Matplotlib, Seaborn, Plotly |
| Machine Learning | Scikit-learn |
| Notebooks | Jupyter |
| Development | Cursor, Git, GitHub |
| Dependencies | uv, `uv.lock` |
| Quality | Ruff, Pytest |
| Security | Bandit, pip-audit, Gitleaks |
| CI | GitHub Actions (`.github/workflows/ci.yml`) |

Cursor is the editor used for this repository. The repo does not contain Cursor-specific project settings.

## Repository Structure

```text
ds-ai-learning/
├── .github/workflows/ci.yml
├── configs/
├── data/
│   ├── raw/                 # gitignored
│   └── processed/
├── models/                  # gitignored
├── notebooks/
├── src/
│   └── ds_ai_learning/
├── tests/
├── visualizations/
├── AGENTS.md
├── PROJECT_ARCHITECTURE.md
├── pyproject.toml
├── uv.lock
└── README.md
```

`configs/`, `data/processed/`, and `visualizations/` are present and empty. `data/raw/` and `models/` are gitignored so raw datasets and saved model artifacts stay out of Git.

## Development Setup

Requirements: macOS, Python 3.14, uv, and the Gitleaks CLI for the local secret scan. Python 3.14 is pinned in `.python-version`. Gitleaks is installed separately (Homebrew); it is not a uv dependency. Bandit and pip-audit are installed by `uv sync` from the `dev` dependency group.

```bash
git clone https://github.com/chandu28/ds-ai-learning.git
cd ds-ai-learning
uv sync
```

CI installs from the lockfile with `uv sync --locked`. Use that command locally when you want the same install CI uses.

## Code Quality & Security

Local checks match the GitHub Actions job. Run them before opening a pull request:

```bash
uv run ruff check .
uv run bandit -r src/
uv run pip-audit --skip-editable
uv run pytest
gitleaks git --redact
```

| Check | What it covers | Where it is configured |
|---|---|---|
| Ruff | Lint. Line length 88, target `py314`. | `[tool.ruff]` in `pyproject.toml`. CI runs `uv run ruff check .`. |
| Bandit | Python security issues under `src/`. Default rules. No Bandit config file. | `dev` dependency. CI runs `uv run bandit -r src/`. |
| pip-audit | Known vulnerabilities in installed dependencies. | `dev` dependency. CI runs `uv run pip-audit --skip-editable`, which skips the local editable package because it is not published on PyPI. |
| Pytest | Tests in `tests/test_*.py`. | `[tool.pytest.ini_options]` in `pyproject.toml`. |
| Gitleaks | Secrets in Git history. | Local CLI: `gitleaks git --redact`. CI: `gitleaks/gitleaks-action@v3` after a full checkout (`fetch-depth: 0`). No `.gitleaks.toml` in the repo. |

Ruff can format code, but the CI job does not run `ruff format`.

Commits are signed with SSH through local Git config (`gpg.format ssh`, `commit.gpgsign`, and an SSH signing key). The repository does not store that key or `allowed_signers`, and CI does not verify signatures. Confirm a commit locally with `git log -1 --show-signature`.

Work happens on a feature branch and merges through a pull request into `main`.

## CI workflow

Workflow file: `.github/workflows/ci.yml` (`Python CI and Security`).

It runs on pull requests targeting `main` and on pushes to `main`. Permissions are `contents: read`. One job, `quality-and-security`, runs on `ubuntu-latest`:

1. Check out the repository with full history.
2. Install uv and Python 3.14.
3. `uv sync --locked`.
4. Ruff, Bandit, pip-audit, and pytest, in that order.
5. Gitleaks over the Git history. Pull-request comments from the action are disabled (`GITLEAKS_ENABLE_COMMENTS: false`).

There is no deployment job.

## Project Roadmap

This repository will grow through practical, end-to-end projects covering:

- Data analysis and exploratory data analysis.
- Statistical analysis and experimentation.
- Machine learning and model evaluation.
- Applied AI and LLM engineering.
- Production-oriented data and ML pipelines.

## Engineering Practices

- Feature branches and pull requests into `main`.
- SSH-signed Git commits, configured outside this repository.
- Automated lint, test, and security checks in GitHub Actions.
- Reproducible experiments.
- Modular, maintainable Python code.
- Secrets, virtual environments, raw datasets, and saved models stay out of Git (see `.gitignore`).

---

**Status:** Learning and project development in progress.


## Mission 30

Mission 30 is the structured learning and project development programme for building strong Data Science and AI Engineering capabilities. This section records actual learning progress, implementation evidence, project milestones and upcoming priorities.

It is separate from the repository's engineering setup and the professional portfolio in `portfolio-deployment/`.

### Status definitions

| Status | Meaning |
|---|---|
| Planned | Not started. |
| In Progress | Work has started and evidence exists. |
| Completed | Work has been completed and verifiable evidence exists. |

A topic or project should not be marked Completed merely because it has been planned or its development environment has been configured.

Review date: 27 December 2026.

### Learning tracks

| Track | Focus areas | Status |
|---|---|---|
| Python and DSA | Python fundamentals, data structures, algorithms, complexity, problem solving and testing. | Planned |
| SQL and Database Engineering | SQL fundamentals, joins, CTEs, window functions, PostgreSQL and query optimisation. | Planned |
| Data Science and Machine Learning | Statistics, Pandas, EDA, feature engineering, supervised and unsupervised learning, model evaluation. | Planned |
| AI Engineering and LLMs | Recommendation systems, embeddings, retrieval, LLM fundamentals, evaluation and application development. | Planned |
| Product Engineering | Requirements, modular architecture, APIs, testing, Git, Docker and deployment. | Planned |
| Interview Preparation | Python, SQL, DSA, statistics, ML fundamentals, system design and project discussions. | Planned |

### Learning commitment

- Target: 30 learning hours per week.
- Initial approach: Build consistency gradually before reaching the full target.
- Primary language: Python.
- Data Engineering: Supporting skillset.
- Cloud deployment: AWS, Azure and Google Cloud concepts, with practical deployment exercises.
- Snowflake: Include relevant revision and implementation.
- Interview preparation: Target strong product-company interview standards.

### Month 1 — Project portfolio

Two independent projects will be developed during Month 1. They will use a compatible e-commerce dataset family while addressing different business problems.

#### Project A — E-commerce Customer Intelligence Platform

| Item | Description |
|---|---|
| Track | Data Science and Machine Learning |
| Status | Planned |
| Problem statement | Understand customer purchasing behaviour, identify valuable customer segments and discover retention opportunities. |
| Initial dataset | Online Retail dataset |
| Data preparation | Data cleaning, transaction validation, missing values, outlier analysis and feature engineering. |
| Analytics | Exploratory Data Analysis, revenue trends, RFM analysis and customer behaviour. |
| Machine learning | Customer segmentation using K-Means and clustering evaluation. |
| Technology | Python, Pandas, NumPy, SciPy, Scikit-learn, SQL, PostgreSQL, Matplotlib, Seaborn and Plotly. |
| Dashboard | Power BI |
| Final outcome | Reproducible customer intelligence pipeline, segmentation analysis and interactive business dashboard. |

#### Project B — E-commerce Product Recommendation Engine

| Item | Description |
|---|---|
| Track | AI Engineering |
| Status | Planned |
| Problem statement | Recommend relevant products to customers and improve product discovery. |
| Initial dataset | Online Retail dataset |
| Data preparation | Customer-product interactions, transaction preparation and product features. |
| Recommendation approaches | Popularity-based, content-based and later collaborative filtering. |
| Ranking | Similarity scoring and Top-K recommendations. |
| Evaluation | Precision@K, Recall@K, NDCG@K and catalogue coverage. |
| Technology | Python, Pandas, NumPy, Scikit-learn, SQL and PostgreSQL. |
| API | FastAPI, introduced as the project develops. |
| Dashboard | Tableau |
| Final outcome | Recommendation engine, evaluation framework, API and interactive performance dashboard. |

Project implementation and technology choices will be refined based on actual dataset characteristics and learning progress.

### Dataset strategy

| Dataset | Purpose | Status |
|---|---|---|
| [Online Retail](https://www.kaggle.com/datasets/carrie1/ecommerce-data) | Initial dataset candidate for both Month 1 projects. | Selected |
| [Online Retail II](https://www.kaggle.com/datasets/lakshmi25npathi/online-retail-dataset) | Potential alternative or extension. | Planned |
| [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) | Potential future dataset for richer customer, order, product and review analysis. | Planned |

Dataset selection does not mean that a dataset has been downloaded or validated. Those activities will be tracked separately.

### Weekly progress log

#### Week ending 14 November 2026

- No Mission 30 learning or project implementation activity recorded.

#### Week ending 27 December 2026

- Mission 30 learning tracks and project structure defined.
- Two Month 1 project directions agreed.
- Online Retail selected as the initial dataset candidate.
- Dataset download and validation remain Planned.
- No learning-track or project implementation activity recorded.

#### Week of 28 December 2026 – 3 January 2027

Status: Upcoming.

Planned priorities:

- Begin Python fundamentals and DSA practice.
- Revise SQL and database concepts.
- Start statistics, Pandas and exploratory data analysis.
- Learn recommendation-system fundamentals.
- Define project requirements and initial data schemas.
- Download and validate the Online Retail dataset.
- Record implementation evidence in the repository.

No future activities are marked Completed in advance.

### Weekly review process

At the end of each week:

1. Review progress across all six learning tracks.
2. Verify completed work through repository files, notebooks, scripts and tests.
3. Update project milestones using actual implementation evidence.
4. Record blockers and unfinished topics.
5. Define priorities for the following week.
6. Update this README and relevant project documentation.

### Next priorities

- Establish a consistent and sustainable learning routine.
- Complete initial dataset download and validation.
- Create separate implementation structures for both projects.
- Build strong Python, SQL, Data Science and AI Engineering fundamentals.
- Gradually progress from baseline implementations to production-oriented solutions.

---

**Current status:** Mission 30 learning tracks and both Month 1 projects are Planned. Online Retail is the agreed initial dataset candidate; download and validation are Planned. Last reviewed: 27 December 2026.
