# Early-Stage Diabetes from Symptoms

**Course:** SE309 AI and Data Science for Innovation in Health Science · Fall 2026–27
**Topic code:** SE309-35   ·   **Working as:** Individual

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/slacnr/se309-35-early-diabetes/blob/main/notebooks/project.ipynb)

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Sıla Çınar | 220201308 | [@slacnr](https://github.com/slacnr) |

## What the project does

The project asks whether a short yes/no symptom questionnaire, plus age and gender, can tell apart people with and without diabetes, and which symptoms carry the signal. It uses the public UCI *Early Stage Diabetes Risk Prediction* dataset (patients of Sylhet Diabetes Hospital, Bangladesh). It compares a **decision tree** and **Naive Bayes** against a majority-class baseline using sensitivity and specificity, and turns the tree into **readable IF–THEN rules**. One finding shapes the whole evaluation: **52 % of the rows in the original file are exact duplicates**. The project removes them and shows how much keeping them inflates the scores. The result is meant for learning and discussion. It is **not** a diagnostic tool.

## How to install and run

### Google Colab (recommended)
1. Click the **Open in Colab** badge above, or in Colab choose **File → Open notebook → GitHub** and paste `https://github.com/slacnr/se309-35-early-diabetes`, then open `notebooks/project.ipynb`.
2. Choose **Runtime → Run all**. The notebook loads the data from this repository by itself. No other step is needed and nothing has to be installed.

### Locally
```bash
git clone https://github.com/slacnr/se309-35-early-diabetes.git
cd se309-35-early-diabetes
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook notebooks/project.ipynb
```
When it runs locally, the notebook reads `data/diabetes_data_upload.csv` and saves its figures to `images/`.

## Results

Test set: 63 people (43 diabetic, 20 not), after removing duplicate rows, with a 75/25 stratified split and seed 42.

| Model | Sensitivity | Specificity | Precision | Accuracy | ROC AUC | Missed diabetics | False alarms |
|---|---|---|---|---|---|---|---|
| Baseline (always "Positive") | 1.000 | 0.000 | 0.683 | 0.683 | 0.500 | 0 | 20 |
| **Decision tree** (depth 4, min. leaf 5) | **0.884** | 0.900 | 0.950 | **0.889** | 0.935 | **5** | 2 |
| Naive Bayes (categorical) | 0.721 | **1.000** | 1.000 | 0.810 | **0.937** | 12 | 0 |

5-fold cross-validation on the training set gives similar figures. Decision tree: sensitivity 0.92 ± 0.06, specificity 0.85 ± 0.06. Naive Bayes: sensitivity 0.88 ± 0.04, specificity 0.86 ± 0.05.

![Confusion matrices](images/confusion_matrices.png)

**Main findings**
- **Polyuria** (frequent urination) and **polydipsia** (excessive thirst) carry most of the signal. About 70 % of diabetics report each of them, compared with 5–6 % of non-diabetics. The two-question rule "polyuria OR polydipsia → Positive" alone reaches a sensitivity of 0.79 and a specificity of 0.95.
- The decision tree's rules start with these two symptoms. Only people with neither symptom are split further, by gender and one more symptom.

  ![Decision tree](images/decision_tree.png)
- **Gender reflects how the sample was collected.** 88 % of the women in the data are diabetic, compared with 58 % of the men. Both models use this, and it would not carry over to another population.
- **Duplicates inflate the scores.** If duplicates are kept, 70 % of the test rows have an exact copy in the training set. An unrestricted tree then reaches 96 % accuracy instead of 89 %.
- For screening, the tree's trade-off is better: it misses fewer diabetics. Naive Bayes ranks people just as well (same AUC), but its default threshold is too strict.
- The missed diabetics are mostly people **without** the classic symptoms. A symptom questionnaire is weakest exactly where early detection matters most.

## Data

| Dataset | Source (link) | Size | Licence / terms of use |
|---|---|---|---|
| Early Stage Diabetes Risk Prediction | [UCI Machine Learning Repository, id 529](https://archive.ics.uci.edu/dataset/529/early+stage+diabetes+risk+prediction+dataset) | 520 rows × 17 columns (251 unique rows) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

Original study: Islam, M. M. F., Ferdousi, R., Rahman, S., & Bushra, H. Y. (2020). *Likelihood prediction of diabetes at early stage using data mining techniques.* In Computer Vision and Machine Intelligence in Medical Image Analysis (pp. 113–125). Springer.

> Only public or properly released data is used. No real patient records, and no identifiable health data uploaded to online tools.

The full **data note** (who, why, when/where, label, missingness, impossible values, timing, consent) is in Section 2 of the notebook.

## Folder structure

```
├── README.md
├── data/
│   └── diabetes_data_upload.csv   # original UCI file, unchanged
├── notebooks/
│   └── project.ipynb              # the whole project (course template, sections 1–11), with outputs
└── images/                        # figures saved by the notebook and used in this README
```

## Who did what

This is an individual project, so all of the work is mine.

| Member | Main responsibilities | Main files / parts |
|---|---|---|
| Sıla Çınar (@slacnr) | Topic choice, data download and data note, exploration, duplicate analysis, preparation, decision tree and Naive Bayes models, evaluation, rules and interpretation, limitations, README, presentation video | `notebooks/project.ipynb` (§1–§11), `README.md`, `data/`, `images/` |

## External code, libraries and AI tools

| What | Used for | Where |
|---|---|---|
| pandas, NumPy | loading, cleaning and summarising the data | notebook, all sections |
| scikit-learn | train/test split, cross-validation, decision tree, Naive Bayes, metrics | notebook §5–§7 |
| Matplotlib | figures | notebook §4, §7 |
| Claude (Anthropic AI assistant) | help structuring the notebook, writing and debugging code, and drafting explanatory text. I ran and checked all results. | notebook §1–§10, README |

No code was copied from other projects.

## Presentation video

- Video (Google Drive): **<add the link here; set sharing to "Anyone with the link">**
