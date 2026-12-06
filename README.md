# Data Science & ML Study Notes

My study notebook for going deep into **data science and machine learning**, from fundamentals to models in production.
Each lesson has theory, runnable code and an exercise, in notebooks that run in VS Code or Google Colab.

**📍 Big picture:** see the [ROADMAP](ROADMAP.md) for the end goal, the 21-week timeline (Dec 2026 → May 2027), milestones and project deliverables.

## Layout

```
module-XX-name/
  lesson-XX-topic/
    lesson.ipynb      theory + code (markdown, LaTeX and Python)
    exercise.ipynb    problem statement and my solution
    feedback.md       review and comments
```

## Curriculum

| # | Module | Folder | Main topics |
|---|---|---|---|
| 1 | Python and tooling | [`module-01-python`](module-01-python) | syntax, NumPy, functions and classes, Git, pytest |
| 2 | Statistics and probability | [`module-02-statistics`](module-02-statistics) | distributions, inference, hypothesis testing, p-values, Bayesian methods |
| 3 | pandas and matplotlib | [`module-03-pandas-matplotlib`](module-03-pandas-matplotlib) | data cleaning, EDA, visualization |
| 4 | SQL | [`module-04-sql`](module-04-sql) | queries, joins, aggregations, window functions |
| 5 | Classical ML (scikit-learn) | [`module-05-classical-ml`](module-05-classical-ml) | regression, classification, trees, XGBoost, PCA, validation |
| 6 | Deep learning (PyTorch) | [`module-06-deep-learning`](module-06-deep-learning) | neural networks, training, regularization |
| 7 | Computer vision | [`module-07-computer-vision`](module-07-computer-vision) | CNNs, transfer learning, medical imaging |
| 8 | MLOps | [`module-08-mlops`](module-08-mlops) | FastAPI, Docker, deployment, monitoring |
| 9 | Review and capstone | [`module-09-capstone`](module-09-capstone) | consolidated review, ML system design, project write-ups |

## Progress

| Module | Lesson | Topic | Status |
|---|---|---|---|
| 1 | [01](module-01-python/lesson-01-numpy) | Essential Python syntax + NumPy | 🟡 exercise in progress |
| 1 | 02 | Functions, classes and type hints | ⚪ |
| 1 | 03 | Hands-on Git | ⚪ |
| 1 | 04 | pytest and the first Portfolio Optimizer module | ⚪ |
| 1 | 05 | Markowitz with NumPy | ⚪ |
| 1 | 06-07 | Review and GitHub delivery | ⚪ |

Legend: ✅ done · 🟡 in progress · ⚪ not started

## Applied projects

- [`portfolio-optimizer`](https://github.com/Nathanwlima/portfolio-optimizer): portfolio optimization (Markowitz, risk parity, Black-Litterman).
- [`nm-qc-ai`](https://github.com/Nathanwlima/nm-qc-ai): AI for quality control of nuclear medicine images.

## Getting started

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install numpy pandas matplotlib jupyter
```

Or open any notebook directly in Colab: `File > Open notebook > GitHub`.

> Large data (e.g. DICOM images) is not committed to Git; it lives on Drive. See `.gitignore`.
