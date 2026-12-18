# Data Science & ML Study Notes

My study notebook for going deep into **data science and machine learning**, from fundamentals to models in production.
Each lesson has theory, runnable code and an exercise, in notebooks that run in VS Code or Google Colab.

**📍 Big picture:** see the [ROADMAP](ROADMAP.md) for the end goal, the two-phase, 24-week timeline (Dec 2026 → May 2027), milestones and project deliverables.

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
| | **Phase 1: Machine learning foundations** | | |
| 1 | Python and tooling | [`module-01-python`](module-01-python) | syntax, NumPy, Git |
| 2 | Statistics and linear regression | [`module-02-statistics`](module-02-statistics) | least squares, inference for regression |
| 3 | The ML workflow and model evaluation | [`module-03-ml-workflow`](module-03-ml-workflow) | ML vs. statistics, pipelines, cross-validation, metrics |
| 4 | Supervised learning | [`module-04-supervised-learning`](module-04-supervised-learning) | logistic regression, Ridge/LASSO, kNN, Naive Bayes, SVM, trees, ensembles |
| 5 | Unsupervised learning | [`module-05-unsupervised-learning`](module-05-unsupervised-learning) | clustering, PCA, t-SNE, UMAP |
| 6 | Neural networks and interpretability | [`module-06-neural-networks`](module-06-neural-networks) | MLPs, backpropagation, SHAP, LIME |
| 7 | Text, LLMs and learning analytics | [`module-07-text-llms`](module-07-text-llms) | TF-IDF, LDA, embeddings, LLMs, educational data mining |
| 8 | Ethics, reproducibility and review | [`module-08-ethics-review`](module-08-ethics-review) | bias, privacy, reproducibility, integrative project |
| | **Phase 2: Deep learning, computer vision and production** | | |
| 9 | Deep learning (PyTorch) | [`module-09-deep-learning`](module-09-deep-learning) | neural networks, training, regularization |
| 10 | Computer vision | [`module-10-computer-vision`](module-10-computer-vision) | CNNs, transfer learning, medical imaging |
| 11 | SQL | [`module-11-sql`](module-11-sql) | queries, joins, aggregations, window functions |
| 12 | MLOps | [`module-12-mlops`](module-12-mlops) | FastAPI, Docker, deployment, monitoring |
| 13 | Review and capstone | [`module-13-capstone`](module-13-capstone) | consolidated review, ML system design, project write-ups |

Everything in Python (scikit-learn as the main library). From Module 3 on, each module closes with an end-to-end mini-project.

## Progress

| Module | Lesson | Topic | Status |
|---|---|---|---|
| 1 | [01](module-01-python/lesson-01-numpy) | Essential Python syntax + NumPy | 🟡 exercise in progress |
| 2 | 01 | Linear regression and least squares | ⚪ |

Legend: ✅ done · 🟡 in progress · ⚪ not started

## Applied projects

- [`portfolio-optimizer`](https://github.com/Nathanwlima/portfolio-optimizer): portfolio optimization (Markowitz, risk parity, Black-Litterman).
- [`nm-qc-ai`](https://github.com/Nathanwlima/nm-qc-ai): AI for quality control of nuclear medicine images.

## Getting started

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install numpy pandas matplotlib scikit-learn jupyter
```

Or open any notebook directly in Colab: `File > Open notebook > GitHub`.

> Large data (e.g. DICOM images) is not committed to Git; it lives on Drive. See `.gitignore`.
