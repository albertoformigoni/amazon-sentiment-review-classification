# Multi-Class Sentiment Classification of Amazon Food Reviews

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.10.0-EE4C2C?logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-5.0.0-FFD21E?logo=huggingface&logoColor=black)
![sklearn](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

Comparative study of three NLP paradigms for **3-class sentiment classification** (Negative - Neutral - Positive) on the [Amazon Fine Food Reviews](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews) corpus.

---

## Results

| Model | Macro F1 | Accuracy |
|---|---|---|
| **RoBERTa-base** (fine-tuned) | **0.8611** | **90.0%** |
| TF-IDF + Logistic Regression | 0.7582 | 80.6% |
| VADER (threshold-tuned) | 0.4401 | 66.9% |

---

## Confusion Matrices

<p align="center">
  <img src="figures/cm_tfidf_dark.png" width="30%"/>
  <img src="figures/cm_vader_dark.png" width="30%"/>
  <img src="figures/cm_roberta_dark.png" width="30%"/>
</p>
<p align="center"><i>TF-IDF + LogReg &nbsp;-&nbsp; VADER &nbsp;-&nbsp; RoBERTa-base</i></p>

---

Full report: [`report.pdf`](report.pdf)

