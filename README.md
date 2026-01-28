# Airbnb Guest Review Topic Modeling

## Project Overview
This project applies **unsupervised topic modeling** techniques to analyze Airbnb guest reviews and uncover latent themes in customer feedback.

The objective is to understand what factors most strongly influence guest satisfaction by extracting meaningful patterns from unstructured text data.

Two topic modeling approaches were evaluated:
- **Latent Dirichlet Allocation (LDA)** as a probabilistic baseline
- **Non-negative Matrix Factorization (NMF)** as the final selected model

---

## Dataset
- **File:** `reviews.csv`
- **Size:** ~219,000 guest reviews
- **Type:** Unstructured text (review comments)

A cleaned and preprocessed version of the dataset is also provided:
- **File:** `reviews_preprocessed.xlsx`

---

## Repository Contents

| File | Description |
|-----|------------|
| `Reviews Data Wrangling and EDA.ipynb` | Data cleaning and exploratory data analysis |
| `02_Text_Preprocessing_and_Modeling_Prep.ipynb` | Text preprocessing and TF-IDF feature engineering |
| `03_Topic_Modeling.ipynb` | Topic modeling using LDA and NMF |
| `final_report.ipynb` | Final narrative notebook summarizing results |
| `reviews.csv` | Raw review dataset |
| `reviews_preprocessed.xlsx` | Cleaned and preprocessed dataset |
| `metrics.csv` | Model hyperparameters and evaluation metrics |
| `metrics.md` | Human-readable description of modeling metrics |
| `Final_Airbnb_Topic_Modeling_Report.pdf` | Final written report |
| `README.md` | Project documentation |

---

## Data Preprocessing
Key preprocessing steps include:
- Text normalization (lowercasing, punctuation removal)
- Stopword removal
- Lemmatization
- Removal of short and low-information reviews

These steps ensure a clean and consistent corpus for modeling.

---

## Exploratory Data Analysis (EDA)
EDA focuses on understanding the structure of the text data:
- Review length distributions (words and characters)
- Word frequency analysis
- Identification of dominant terms and patterns

Insights from EDA informed preprocessing thresholds and feature engineering decisions.

---

## Feature Engineering
Text was transformed using **TF-IDF vectorization** with:
- Unigrams and bigrams
- Vocabulary pruning using `min_df` and `max_df`
- Fixed vocabulary size for scalability

TF-IDF was selected to emphasize informative terms while reducing noise.

---

## Modeling Approach

### Latent Dirichlet Allocation (LDA)
- Probabilistic topic modeling baseline
- Computationally expensive on large corpora
- Used for comparison purposes

### Non-negative Matrix Factorization (NMF)
- Faster convergence
- Produces sparse, interpretable topics
- Well-suited for TF-IDF representations

A **train/test split** was used to assess topic stability across data partitions.

---

## Evaluation Strategy
Because topic modeling is unsupervised, evaluation relies on:
- Topic interpretability
- Stability across train and test sets
- Proxy quantitative metrics (e.g., perplexity for LDA)
- Computational efficiency

Traditional supervised metrics are not applicable due to the absence of ground-truth labels.

---

## Metrics
All model configurations and evaluation results are documented in:
- **`metrics.csv`**
- **`metrics.md`**

These files include hyperparameters, dataset sizes, stability observations, and runtime characteristics.

---

## Final Model Selection
While LDA served as a strong theoretical baseline, **NMF was selected as the final model** due to:
- Faster training time
- Stronger topic stability
- Clearer semantic separation

All final insights and conclusions are based on the NMF model.

---

## Limitations & Future Work
- Topic coherence was not exhaustively optimized due to computational constraints
- Evaluation includes qualitative judgment
- Future extensions may include:
  - Coherence tuning
  - Temporal topic analysis
  - Sentiment-aware or supervised modeling

---

## Author
Esh Selvi  
Springboard Data Science Career Track
