# CSE 414 — Combined 20,000 Dataset Results (13 Dec 2026)

Verified from the user's full-process Colab run on 13 Dec 2026 evening;
full_process_20000_results.csv downloaded from his Google Drive and
checked. All five models below were trained on the combined 14,000 train
split and tested on the same 4,000-row test set. The earlier
author-5,000-only numbers at the end are a labelled comparison only.

## Dataset

| Item | Value |
|---|---|
| Combined total | 20,000 rows |
| Suicide / non-suicide | 10,000 / 10,000 |
| Duplicate texts / empty rows | 0 / 0 |
| Author part | 5,000 sentences (2,500 / 2,500): 1,000 author-written + 4,000 drafted with ChatGPT in Bengali and translated/edited by the author |
| Kaggle part | 15,000 Reddit posts (7,500 / 7,500), balanced sample, random_state=42, from nikhileswarkomati/suicide-watch (CC BY-SA 4.0; suicide = r/SuicideWatch, non-suicide = r/teenagers, labels by subreddit, not human annotation) |
| Split | 14,000 train / 2,000 validation / 4,000 test, stratified by label + source |
| Test set composition | 1,000 author sentences + 3,000 Kaggle posts |

### Word lengths

| Part | Suicide mean | Non-suicide mean |
|---|---|---|
| Author sentences | 22.6 words | 21.5 words |
| Kaggle posts | 198.7 words (median 122) | 64.3 words (median 31) |
| Combined overall | 154.6 words | 53.6 words |

Length differs strongly by class and source (Kaggle suicide posts are about
3x longer than Kaggle non-suicide posts, and far longer than author
sentences), so length itself is a possible confound — see Limitations in
the paper.

## All models — combined test set (n = 4,000)

TF-IDF: English stopwords removed, 5,000 features, 1–2 grams. LSTM: vocab
10,000, sequence length 100, Embedding 128, LSTM 64, 5 epochs. DistilBERT
fine-tuned: 3 epochs, batch 16, lr 2e-5, max length 256 tokens. Same
preprocessing as before (lowercase, URL removal, letters and spaces).

| Model | Accuracy | Suicide precision | Suicide recall | Suicide F1 | Macro F1 |
|---|---|---|---|---|---|
| TF-IDF + Logistic Regression | 92.05% | 93.76% | 90.1% | 91.89% | 92.05% |
| TF-IDF + Linear SVM | 91.97% | 93.07% | 90.7% | 91.87% | 91.97% |
| TF-IDF + Naive Bayes | 90.28% | 85.85% | 96.45% | 90.84% | 90.24% |
| LSTM | 92.05% | 92.6% | 91.4% | 92.0% | 92.05% |
| BERT (DistilBERT, fine-tuned) | **96.33%** | **96.03%** | **96.65%** | **96.34%** | **96.32%** |

## Per-source test results

### Author sentences only (n = 1,000)

| Model | Accuracy | Suicide recall |
|---|---|---|
| TF-IDF + Logistic Regression | 96.0% | 93.6% |
| TF-IDF + Linear SVM | 96.6% | 95.0% |
| TF-IDF + Naive Bayes | 97.5% | **99.8%** |
| LSTM | 97.4% | 96.6% |
| BERT (DistilBERT, fine-tuned) | **99.4%** | 99.4% |

### Kaggle posts only (n = 3,000)

| Model | Accuracy | Suicide recall |
|---|---|---|
| TF-IDF + Logistic Regression | 90.73% | 88.93% |
| TF-IDF + Linear SVM | 90.43% | 89.27% |
| TF-IDF + Naive Bayes | 87.87% | 95.33% |
| LSTM | 90.27% | 89.67% |
| BERT (DistilBERT, fine-tuned) | **95.3%** | **95.73%** |

## Reading the numbers honestly

- DistilBERT is best on the combined dataset (96.33% accuracy, 96.65%
  suicide recall), about 4.3 points above the best baseline; the LSTM
  (92.05%) only ties Logistic Regression.
- Baseline accuracy fell from ~98.5% on the author-only synthetic dataset
  to ~92.1% on the combined dataset because real Reddit posts are longer,
  noisier, and labelled by subreddit rather than by human annotation.
- Every model does better on author sentences (96–99.4%) than on Kaggle
  posts (88–95.3%), which shows the synthetic sentences are easier and
  more regular than real posts.
- Naive Bayes recall (96.45% combined) is close to BERT's, but its suicide
  precision is the lowest (85.85%) — fewest missed suicide cases among
  baselines, most false alarms.
- BERT inputs were truncated at 256 tokens (LSTM at 100), so the ends of
  long Kaggle posts were not seen — a stated limitation.

## Earlier comparison: author 5,000 dataset only (NOT combined results)

These were run earlier on the author 5,000 dataset's 1,000-sentence test
set, before the Kaggle posts were added. Keep them labelled as such.

| Model | Accuracy | Suicide precision | Suicide recall | Suicide F1 | Macro F1 |
|---|---|---|---|---|---|
| LSTM | 98.3% | 99.19% | 97.4% | 98.28% | 98.3% |
| BERT (DistilBERT, fine-tuned) | 99.7% | 99.6% | 99.8% | 99.7% | 99.7% |

LSTM and DistilBERT have since been re-run on the combined dataset — see
the main tables above.

## Verification status

- First round (done): 200 sentences from the original 1,000, two classmates
  blind — agreement 78.5%, Cohen's kappa = 0.57; 43 disagreements recorded,
  not yet adjudicated.
- Second round (pending): 200 sentences from the full author 5,000 —
  kappa **[TO FILL]** after the classmates return the sheet. Never invented.
- Kaggle labels come from the subreddit, so classmate verification applies
  to the author part, not to the Kaggle part.
