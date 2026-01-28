# Topic Modeling Evaluation Metrics

This document summarizes the evaluation strategy, hyperparameters, and comparative metrics used in the Airbnb Guest Review Topic Modeling project.

Because this is an **unsupervised learning task**, traditional supervised metrics such as accuracy, precision, recall, or F1-score are **not applicable**.

---

## Models Evaluated

- Latent Dirichlet Allocation (LDA)
- Non-negative Matrix Factorization (NMF)

Both models were trained on TF-IDF representations of cleaned Airbnb guest reviews.

---

## Hyperparameters

### LDA (Latent Dirichlet Allocation)

- Number of topics: 12
- Max iterations: 20
- Learning method: batch
- Random state: 42
- Input features: TF-IDF (max_features = 10,000)
- Train/Test split: 80% / 20%

### NMF (Non-negative Matrix Factorization)

- Number of topics: 12
- Initialization: nndsvda
- Max iterations: 400
- Alpha_W: 0.0
- Alpha_H: 0.0
- L1 ratio: 0.0
- Random state: 42
- Input features: TF-IDF (max_features = 10,000)
- Train/Test split: 80% / 20%

---

## Evaluation Strategy

Since no ground-truth topic labels exist, model evaluation relied on:

- Topic interpretability (manual inspection of top keywords)
- Stability across train/test splits
- Quantitative proxy metrics (perplexity for LDA)
- Computational efficiency and scalability

---

## Quantitative Metrics

A structured comparison of both models is provided in:

`topic_modeling_metrics.csv`

Metrics include:
- Training runtime
- Stability of topic rankings (train vs test)
- Interpretability score (qualitative)
- Scalability assessment

---

## Model Comparison Summary

| Criterion              | LDA        | NMF        |
|------------------------|------------|------------|
| Computational Cost     | High       | Low        |
| Topic Interpretability | Moderate   | High       |
| Stability              | Good       | Excellent  |
| Scalability            | Limited    | Strong     |
| TF-IDF Compatibility  | Moderate   | High       |

---

## Final Model Selection

While LDA provided a strong probabilistic baseline, **NMF was selected as the final model** due to:

- Faster convergence on large datasets
- More stable topic distributions
- Higher interpretability of discovered topics
- Better alignment with TF-IDF feature representations

All business insights and conclusions are therefore derived from the NMF topic model.
