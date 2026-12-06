# Study roadmap: data science and machine learning

## Where we are going

**Goal (by May 2, 2027):** a solid, end-to-end command of data science and machine learning, from fundamentals to models in production:

- strong foundations in Python, statistics, SQL, classical ML and deep learning;
- **two applied projects live**, each with clean code, tests, documentation, an API and a public demo:
  - [`portfolio-optimizer`](https://github.com/Nathanwlima/portfolio-optimizer): quantitative finance (Markowitz, risk parity, Black-Litterman, backtesting);
  - [`nm-qc-ai`](https://github.com/Nathanwlima/nm-qc-ai): computer vision for nuclear medicine QC, built on my medical physics background.

**Pace:** 2-3 hours a day, every day. **Total:** 21 weeks (Dec 7, 2026 → May 2, 2027).

## Timeline

| # | Module | Weeks | Dates | Main deliverable |
|---|---|---|---|---|
| 1 | Python and tooling | 1 | Dec 7 – Dec 13, 2026 | Markowitz with NumPy in `portfolio-optimizer`, with tests |
| 2 | Statistics and probability | 2 | Dec 14 – Dec 27, 2026 | Return estimation and uncertainty notebook (bootstrap, confidence intervals) |
| 3 | pandas and matplotlib | 2 | Dec 28, 2026 – Jan 10, 2027 | Real price-data pipeline and EDA; DICOM loading in `nm-qc-ai` |
| 4 | SQL | 1 | Jan 11 – Jan 17, 2027 | Price database (SQLite/PostgreSQL) feeding the optimizer |
| 5 | Classical ML (scikit-learn) | 4 | Jan 18 – Feb 14, 2027 | Risk parity, Black-Litterman and backtesting; classical NEMA metrics |
| 6 | Deep learning (PyTorch) | 3 | Feb 15 – Mar 7, 2027 | First neural networks trained from scratch; synthetic QC image generator |
| 7 | Computer vision | 3 | Mar 8 – Mar 28, 2027 | CNN artifact classifier + Grad-CAM in `nm-qc-ai` |
| 8 | MLOps | 3 | Mar 29 – Apr 18, 2027 | Both projects with FastAPI, Docker, CI and a public deploy |
| 9 | Review and capstone | 2 | Apr 19 – May 2, 2027 | Consolidated review and final write-ups of both projects |

```
Dec 2026        Jan 2027              Feb 2027              Mar 2027              Apr 2027              May
|M1|--M2--|--M3--|M4|--------M5--------|-----M6-----|-----M7-----|-----M8-----|--M9--|
                                       ^ portfolio-optimizer v1                   ^ goal
```

## Competencies by module

### Module 1: Python and tooling (1 week)
- Essential syntax, comprehensions, functions, classes, type hints
- NumPy: vectorization, linear algebra, random number generation
- Git and GitHub: branches, commits, pull requests
- Project structure, virtual environments, pytest

### Module 2: Statistics and probability (2 weeks)
- Random variables, key distributions, law of large numbers, central limit theorem
- Estimation, confidence intervals, bootstrap
- Hypothesis testing: what a p-value really is, power, multiple comparisons
- Bayesian inference: priors, likelihood, posteriors (the basis of Black-Litterman)
- A/B testing and experiment design

### Module 3: pandas and matplotlib (2 weeks)
- DataFrames, indexing, groupby, merge, time series and resampling
- Data cleaning and missing values
- Exploratory data analysis and storytelling with charts

### Module 4: SQL (1 week)
- SELECT, JOINs, GROUP BY, subqueries, CTEs, window functions
- Analytical SQL problems
- Using SQL from Python

### Module 5: Classical ML with scikit-learn (4 weeks)
- Regression and classification: linear/logistic, trees, random forests, gradient boosting (XGBoost/LightGBM)
- Bias-variance trade-off, regularization, cross-validation, metrics
- Feature engineering, pipelines, hyperparameter tuning
- Unsupervised learning: PCA, clustering
- Numerical optimization (the basis of every model and of portfolio optimization)

### Module 6: Deep learning with PyTorch (3 weeks)
- Tensors, autograd, training loops
- MLPs, optimizers, regularization (dropout, batch norm, early stopping)
- Experiment tracking and reproducibility

### Module 7: Computer vision (3 weeks)
- CNNs, data augmentation, transfer learning
- Medical imaging: DICOM, preprocessing, small datasets
- Anomaly detection (autoencoders) and explainability (Grad-CAM)

### Module 8: MLOps (3 weeks)
- Model serving with FastAPI
- Docker, environment management
- CI/CD with GitHub Actions, automated tests
- Cloud deployment and basic monitoring

### Module 9: Review and capstone (2 weeks)
- Consolidated review of statistics, ML theory, SQL and Python
- ML system design: from problem framing to monitoring
- Technical write-ups of both projects
- Presenting the projects clearly (short and long versions)

## Project deliverables by module

| Module | `portfolio-optimizer` | `nm-qc-ai` |
|---|---|---|
| 1 | Package skeleton, portfolio stats, minimum-variance and tangency portfolios with NumPy, tests | — |
| 2 | Estimation error in μ and Σ, bootstrap of the efficient frontier | Statistical framing of QC tolerances |
| 3 | Load and clean real price data (B3 / global), EDA notebook | DICOM loading with `pydicom`, flood field visualization |
| 4 | Price storage in a SQL database | QC results table schema |
| 5 | Constrained Markowitz (SciPy), risk parity, Ledoit-Wolf, Black-Litterman, backtesting | Integral/differential uniformity, linearity and resolution per NEMA NU 1 |
| 6 | — | Synthetic image generator with controlled artifacts; first PyTorch model |
| 7 | — | CNN artifact classifier, autoencoder anomaly detection, Grad-CAM |
| 8 | FastAPI + Streamlit, Docker, CI, public deploy | FastAPI + web UI, Docker, CI, public deploy |
| 9 | Polished README, demo video/GIF | Polished README, demo video/GIF, technical write-up |

## Milestones

| Date | Milestone |
|---|---|
| Dec 13, 2026 | **M1:** first working module of `portfolio-optimizer` on GitHub, tested |
| Jan 17, 2027 | **M2:** data foundations done (statistics, pandas, SQL); real data flowing into both projects |
| Feb 14, 2027 | **M3:** `portfolio-optimizer` v1 complete (all allocation models + backtest); NEMA metrics in `nm-qc-ai` |
| Mar 28, 2027 | **M4:** deep learning model for QC artifacts working, with explainability |
| Apr 18, 2027 | **M5:** both projects deployed and publicly accessible |
| May 2, 2027 | **M6:** study plan complete; both projects documented and finalized |

## Review checkpoints

- **Daily:** close each session with "where we stopped" and "next step".
- **Weekly (Sundays):** review exercises, update the progress table in the [README](README.md), adjust the next week.
- **End of each module:** short self-assessment (10-15 questions) and a project review; only move on when the module deliverable is done.
- **Monthly:** revisit this roadmap (around Jan 3, Feb 7, Mar 7, Apr 4) and shift dates if needed.

## Continuous practice (from Module 5 onwards)

- **Spaced review:** 3 short sessions per week revisiting earlier topics (SQL, Python, statistics, ML theory).
- **Write-ups:** a short technical note at each milestone documenting what was built and learned.
