# MindGuard: Suicidal Sentence Detection

![MindGuard](mindguard-banner.png)

CSE 414 Natural Language Processing Lab project, Green University of Bangladesh.

**Authors:** Sanjida Salam Joyonti (232002215), Md. Rakin Afsar (232002252), Unmesh Ghosh Tapu (232002204)

## Overview
MindGuard classifies English text as suicide / non-suicide. We built a combined
20,000-row dataset: 5,000 author sentences (1,000 author-written + 4,000 drafted
with a language model in Bengali and translated/edited by the author) plus a
balanced 15,000-post sample from the public Kaggle Suicide Watch dataset
(CC BY-SA 4.0; labels by subreddit).

Blind verification by two independent annotators: Cohen's kappa 0.57 on the
original 1,000 (200 items) and 0.53 on the full combined 20,000 (200 items,
81.5% agreement).

## Results (test set n=4,000)
| Model | Accuracy | Suicide precision | Suicide recall | F1 |
|---|---|---|---|---|
| TF-IDF + Logistic Regression | 92.05% | 93.76% | 90.10% | 91.89% |
| TF-IDF + Linear SVM | 91.97% | 93.07% | 90.70% | 91.87% |
| TF-IDF + Naive Bayes | 90.28% | 85.85% | 96.45% | 90.84% |
| LSTM | 92.05% | 92.60% | 91.40% | 92.00% |
| DistilBERT (fine-tuned) | **96.33%** | **96.03%** | **96.65%** | **96.34%** |

## Contents
- `paper/` — IEEE-format paper (PDF + LaTeX source)
- `presentation/` — English speaking script
- `notebook/` — full-process Colab notebook (data → preprocessing → split →
  baselines → LSTM → DistilBERT → results → verification kappa)
- `results/`, `verification/` — result and verification summaries

## Limitations
Part of the data is synthetic; Kaggle labels come from the subreddit, not human
annotation; text length differs by class and source. This is a research/lab
prototype with no clinical validation — not a tool for real-life intervention.
