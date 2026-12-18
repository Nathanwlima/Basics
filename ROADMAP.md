# Study roadmap: data science and machine learning

## Where we are going

The plan has two phases.

**Phase 1: Machine learning foundations (Dec 7, 2026 → Feb 28, 2027).** A broad, solid command of machine learning as a research tool: how ML differs from classical statistical modeling, the full modeling workflow, the main supervised and unsupervised methods, model evaluation and interpretability, text analysis and LLMs, learning analytics, and the ethics of working with data about people. The emphasis is on **understanding each method well enough to explain it, apply it and discuss its results critically**, not on implementing everything from scratch.

**Phase 2: Deep learning, computer vision and production (Mar 1 → May 23, 2027).** Going deeper into neural networks, computer vision, SQL and MLOps, and finishing the two applied projects:

- [`portfolio-optimizer`](https://github.com/Nathanwlima/portfolio-optimizer): quantitative finance (Markowitz, risk parity, Black-Litterman, backtesting);
- [`nm-qc-ai`](https://github.com/Nathanwlima/nm-qc-ai): computer vision for nuclear medicine QC, built on my medical physics background.

**Pace:** 2-3 hours a day, every day. **Total:** 24 weeks (Dec 7, 2026 → May 23, 2027).

## Tools

Everything is done in **Python**: NumPy, pandas, matplotlib and scikit-learn throughout, plus PyTorch, SHAP and text libraries (scikit-learn's text tools, gensim or sentence-transformers) where a topic needs them.

Every topic gets theory, code and an exercise. From Module 3 on, each module also closes with a **mini-project**: a small end-to-end analysis on a real dataset (framing, cleaning, modeling, evaluation and a short written interpretation), so that by March I can design and guide projects of this kind on my own.

## Timeline

### Phase 1: Machine learning foundations

| Week | Dates | Topics | Module |
|---|---|---|---|
| 0 | Dec 7 – Dec 14, 2026 | Python syntax, NumPy, Git (Lesson 1) | 1 |
| 1 | Dec 15 – Dec 21 | Finish Lesson 1; linear regression and least squares | 1, 2 |
| 2 | Dec 22 – Dec 28 | ML vs. statistics (Breiman's "two cultures"); types of learning; the modeling workflow; train/test split | 3 |
| 3 | Dec 29, 2026 – Jan 4, 2027 | Overfitting, bias-variance trade-off, cross-validation, evaluation metrics | 3 |
| 4 | Jan 5 – Jan 11 | Logistic regression; regularization: Ridge, LASSO, Elastic Net | 4 |
| 5 | Jan 12 – Jan 18 | k-nearest neighbors, Naive Bayes, support vector machines | 4 |
| 6 | Jan 19 – Jan 25 | Decision trees, random forests, gradient boosting | 4 |
| 7 | Jan 26 – Feb 1 | k-means, hierarchical clustering, DBSCAN; PCA, t-SNE, UMAP | 5 |
| 8 | Feb 2 – Feb 8 | Introduction to neural networks; interpretability (SHAP, LIME) | 6 |
| 9 | Feb 9 – Feb 15 (lighter week) | Text as data: bag of words, TF-IDF, topic models (LDA), word embeddings | 7 |
| 10 | Feb 16 – Feb 22 | LLMs as research tools; educational data mining and learning analytics | 7 |
| 11 | Feb 23 – Feb 28 | Ethics, bias, privacy, reproducibility; integrative end-to-end project; Phase 1 review | 8 |

### Phase 2: Deep learning, computer vision and production

| # | Module | Weeks | Dates | Main deliverable |
|---|---|---|---|---|
| 9 | Deep learning (PyTorch) | 3 | Mar 1 – Mar 21, 2027 | Neural networks trained from scratch; synthetic QC image generator |
| 10 | Computer vision | 3 | Mar 22 – Apr 11, 2027 | CNN artifact classifier + Grad-CAM in `nm-qc-ai` |
| 11 | SQL | 1 | Apr 12 – Apr 18, 2027 | Price database (SQLite/PostgreSQL) feeding the optimizer |
| 12 | MLOps | 3 | Apr 19 – May 9, 2027 | Both projects with FastAPI, Docker, CI and a public deploy |
| 13 | Review and capstone | 2 | May 10 – May 23, 2027 | Consolidated review and final write-ups of both projects |

```
Dec 2026     Jan 2027              Feb 2027            Mar 2027           Apr 2027            May
|M1|M2|--M3--|-----M4-----|M5|M6|--M7--|M8|-----M9-----|----M10----|M11|----M12----|-M13-|
                                         ^ Phase 1 done                                  ^ goal
```

## Competencies by module

### Phase 1

#### Module 1: Python and tooling (1 week)
- Essential syntax, comprehensions, functions, classes, type hints
- NumPy: vectorization, linear algebra, random number generation
- Git and GitHub: branches, commits, pull requests

#### Module 2: Statistics and linear regression (1 week)
- Expectation, variance, covariance and correlation (reviewed as needed)
- Linear regression as least squares: derivation, the normal equations, geometric view
- Inference for regression coefficients; residual analysis
- Statistics topics (distributions, hypothesis testing, Bayesian inference) are covered *in context* along Phase 1, when a method needs them

#### Module 3: The ML workflow and model evaluation (2 weeks)
- ML vs. classical statistical modeling: prediction vs. explanation (Breiman, 2001)
- Supervised, unsupervised and semi-supervised learning
- The workflow: problem framing, data cleaning and EDA with pandas/matplotlib, preprocessing, pipelines, train/validation/test
- Overfitting, bias-variance trade-off, cross-validation, hyperparameter tuning
- Metrics: MSE/MAE/R², accuracy, precision, recall, F1, ROC/AUC, confusion matrix; class imbalance

#### Module 4: Supervised learning (3 weeks)
- Logistic regression; regularization: Ridge, LASSO, Elastic Net (and the link to shrinkage estimators)
- k-nearest neighbors, Naive Bayes (Bayes' theorem in practice), support vector machines and kernels
- Decision trees, random forests, gradient boosting (XGBoost/LightGBM)

#### Module 5: Unsupervised learning (1 week)
- Clustering: k-means, hierarchical, DBSCAN; choosing and validating clusters
- Dimensionality reduction: PCA, t-SNE, UMAP; what each one preserves and distorts

#### Module 6: Neural networks and interpretability (1 week)
- Perceptron, multilayer networks, backpropagation, training with scikit-learn and a first look at PyTorch
- Global and local interpretability: feature importance, partial dependence, SHAP, LIME

#### Module 7: Text, LLMs and learning analytics (2 weeks)
- Text as data: tokenization, bag of words, TF-IDF, topic models (LDA), word embeddings
- LLMs: how they work at a high level, embeddings, using LLMs to code and classify qualitative data, validity and reliability of LLM-assisted analysis
- Educational data mining and learning analytics: typical data, questions and methods

#### Module 8: Ethics, reproducibility and review (1 week)
- Algorithmic bias and fairness, privacy and anonymization, informed consent
- Reproducibility: seeds, environments, versioning data and code
- Integrative project: one complete study, from research question to written results, choosing among all Phase 1 methods
- Phase 1 review

### Phase 2

#### Module 9: Deep learning with PyTorch (3 weeks)
- Tensors, autograd, training loops
- MLPs, optimizers, regularization (dropout, batch norm, early stopping)
- Experiment tracking and reproducibility

#### Module 10: Computer vision (3 weeks)
- CNNs, data augmentation, transfer learning
- Medical imaging: DICOM, preprocessing, small datasets
- Anomaly detection (autoencoders) and explainability (Grad-CAM)

#### Module 11: SQL (1 week)
- SELECT, JOINs, GROUP BY, subqueries, CTEs, window functions
- Using SQL from Python

#### Module 12: MLOps (3 weeks)
- Model serving with FastAPI
- Docker, environment management
- CI/CD with GitHub Actions, automated tests
- Cloud deployment and basic monitoring

#### Module 13: Review and capstone (2 weeks)
- Consolidated review of statistics, ML theory, SQL and Python
- ML system design: from problem framing to monitoring
- Technical write-ups of both projects

## Project deliverables by module

In Phase 1 the projects move at a lighter pace, picking up what each topic naturally gives them.

| Module | `portfolio-optimizer` | `nm-qc-ai` |
|---|---|---|
| 1 | Package skeleton, portfolio stats, minimum-variance and tangency portfolios with NumPy, tests | — |
| 2 | Estimation error in μ and Σ; factor regression of returns | Statistical framing of QC tolerances |
| 3 | Load and clean real price data, EDA notebook; walk-forward validation | DICOM loading with `pydicom`, flood field visualization |
| 4 | Shrinkage covariance (Ledoit-Wolf) | Integral/differential uniformity per NEMA NU 1 |
| 5 | PCA of returns; hierarchical risk parity | Clustering of QC results |
| 6 | — | First classifier on NEMA features, with SHAP |
| 9 | Constrained Markowitz (SciPy), risk parity, Black-Litterman, backtesting | Synthetic image generator with controlled artifacts; first PyTorch model |
| 10 | — | CNN artifact classifier, autoencoder anomaly detection, Grad-CAM |
| 11 | Price storage in a SQL database | QC results table schema |
| 12 | FastAPI + Streamlit, Docker, CI, public deploy | FastAPI + web UI, Docker, CI, public deploy |
| 13 | Polished README, demo video/GIF | Polished README, demo video/GIF, technical write-up |

## Milestones

| Date | Milestone |
|---|---|
| Dec 21, 2026 | **M1:** Lesson 1 done; linear regression derived and implemented |
| Jan 4, 2027 | **M2:** full ML workflow with cross-validation and proper metrics on a real dataset |
| Jan 25, 2027 | **M3:** all main supervised methods covered, each with a mini-project |
| Feb 8, 2027 | **M4:** unsupervised learning, neural networks and interpretability covered |
| Feb 28, 2027 | **M5:** Phase 1 complete: text analysis, LLMs, learning analytics, ethics; integrative project done; working autonomously across the whole ML workflow |
| Apr 11, 2027 | **M6:** deep learning model for QC artifacts working, with explainability |
| May 9, 2027 | **M7:** both projects deployed and publicly accessible |
| May 23, 2027 | **M8:** study plan complete; both projects documented and finalized |

## Review checkpoints

- **Daily:** close each session with "where we stopped" and "next step".
- **Weekly (Sundays):** review exercises, update the progress table in the [README](README.md), adjust the next week.
- **End of each module:** short self-assessment (10-15 questions); only move on when the main ideas are clear.
- **Monthly:** revisit this roadmap (around Jan 3, Feb 7, Mar 7, Apr 4, May 2) and shift dates if needed. From March the pace may be lower, so Phase 2 dates are the most likely to move.

## Continuous practice

- **Spaced review:** 3 short sessions per week revisiting earlier topics.
- **Reading:** one paper or book chapter per topic, with a short written summary of its main argument.
- **Write-ups:** a short technical note at each milestone documenting what was built and learned.
