# Early-Stage Diabetes from Symptoms

**Course:** SE309 AI and Data Science for Innovation in Health Science · Fall 2026–27
**Topic code:** SE309-35   ·   **Working as:** Individual

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/slacnr/se309-35-early-diabetes/blob/main/notebooks/project.ipynb)

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Sıla Çınar | 220201308 | [@slacnr](https://github.com/slacnr) |

## What the project does

The project asks whether a short yes/no symptom questionnaire, plus age and gender, can tell apart people with and without diabetes, and which symptoms carry the signal. It uses the public UCI *Early Stage Diabetes Risk Prediction* dataset (patients of Sylhet Diabetes Hospital, Bangladesh). It compares a **decision tree** and **Naive Bayes** against a majority-class baseline using sensitivity and specificity, and turns the tree into **readable IF–THEN rules**. One finding shapes the whole evaluation: **52 % of the rows in the original file are exact duplicates**. The project removes them and measures how much they change the scores. The result is meant for learning and discussion. It is **not** a diagnostic tool.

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

## Data

| Dataset | Source (link) | Size | Licence / terms of use |
|---|---|---|---|
| Early Stage Diabetes Risk Prediction | [UCI Machine Learning Repository, id 529](https://archive.ics.uci.edu/dataset/529/early+stage+diabetes+risk+prediction+dataset) | 520 rows × 17 columns (251 unique rows) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

Original study: Islam, M. M. F., Ferdousi, R., Rahman, S., & Bushra, H. Y. (2020). *Likelihood prediction of diabetes at early stage using data mining techniques.* In Computer Vision and Machine Intelligence in Medical Image Analysis (pp. 113–125). Springer.

> Only public or properly released data is used. No real patient records, and no identifiable health data uploaded to online tools.

**Data note (short version; the full one is in Section 2 of the notebook)**

- **Who:** people aged 16–90 who answered a questionnaire at Sylhet Diabetes Hospital, Bangladesh. How the non-diabetic people were chosen is not documented.
- **Why, when, where:** collected for research and published in 2020. The exact collection years are not reported.
- **Columns:** age, gender, 14 yes/no symptoms, and the label (Positive / Negative for diabetes). The diagnostic criteria are not reported.
- **Missing or impossible values:** none. However, 269 of the 520 rows are exact copies of another row. The source does not say whether they are repeated entries or different people with the same answers.
- **Timing:** it is unclear whether people answered before or after they knew their diagnosis, which could make the classic symptoms look more predictive than they are.
- **Consent:** not described on the UCI page. The file contains no names or IDs.

## Methods

1. **Cleaning:** exact duplicates were removed (520 → 251 rows). Yes/No answers were encoded as 1/0.
2. **Split:** 75 % training (188 people) and 25 % test (63 people), stratified by class, seed 42. The split was made before any modelling.
3. **Models:**
   - **Baseline:** always predicts the most frequent class ("Positive").
   - **Decision tree:** depth and minimum leaf size were chosen by 5-fold cross-validation on the training set (best: depth 4, at least 5 people per leaf).
   - **Categorical Naive Bayes:** uses the yes/no answers and age in five fixed bands, with Laplace smoothing.
4. **Evaluation:** sensitivity (share of diabetics found), specificity (share of non-diabetics cleared), precision, accuracy and ROC AUC. Because the test set is small, the split was also repeated 100 times.

## Results

Test set: 63 people (43 diabetic, 20 not), after removing duplicate rows, with a 75/25 stratified split and seed 42.

| Model | Sensitivity | Specificity | Precision | Accuracy | ROC AUC | Missed diabetics | False alarms |
|---|---|---|---|---|---|---|---|
| Baseline (always "Positive") | 1.000 | 0.000 | 0.683 | 0.683 | 0.500 | 0 | 20 |
| **Decision tree** (depth 4, min. leaf 5) | **0.884** | 0.900 | 0.950 | **0.889** | 0.935 | **5** | 2 |
| Naive Bayes (categorical) | 0.721 | **1.000** | 1.000 | 0.810 | **0.937** | 12 | 0 |

These numbers come from one split of 63 people. In 5-fold cross-validation on the training set the two models are closer. Decision tree: sensitivity 0.92 ± 0.06, specificity 0.85 ± 0.06. Naive Bayes: sensitivity 0.88 ± 0.04, specificity 0.86 ± 0.05.

![Confusion matrices](images/confusion_matrices.png)

**Main findings**
- **Polyuria** (frequent urination) and **polydipsia** (excessive thirst) carry most of the signal. About 70 % of diabetics report each of them, compared with 5–6 % of non-diabetics. The two-question rule "polyuria OR polydipsia → Positive" alone reaches a sensitivity of 0.79 and a specificity of 0.95.
- The decision tree's rules start with these two symptoms. Anyone with either symptom is classed as Positive. For people with neither, the tree uses gender and one more symptom (alopecia or genital thrush).

  ![Decision tree](images/decision_tree.png)
- **Gender reflects how the sample was collected.** 88 % of the women in the data are diabetic, compared with 58 % of the men. Both models use this, and it would not carry over to another population.
- **The effect of the duplicates depends on the model.** If they are kept, 70 % of the test rows have an exact copy in the training set. Average accuracy over 100 random splits:

  | Model | Duplicates removed | Duplicates kept |
  |---|---|---|
  | Unrestricted tree | 0.88 | 0.96 |
  | Decision tree (depth 4) | 0.87 | 0.90 |
  | Naive Bayes | 0.87 | 0.87 |

  A tree without a depth limit can memorise the copies, so its very high score is mostly an effect of the duplicates.
- **Neither model is clearly better.** On the single test set the tree misses fewer diabetics (5 against 12). Averaged over 100 splits, both reach 0.87 accuracy: the tree has the higher sensitivity (0.91 against 0.87) and Naive Bayes the higher specificity (0.87 against 0.77). For screening, higher sensitivity matters more, because a missed diabetic may not get a blood test.
- The missed diabetics are mostly people **without** the classic symptoms. A symptom questionnaire is weakest exactly where early detection matters most.

## Limitations

- All data comes from one hospital in one country, so the results may not apply to other populations.
- The link between gender and diabetes probably comes from how people were recruited.
- Only 251 unique rows remain, so all scores are uncertain by several percentage points.
- If the duplicate rows are really different people, removing them changes the true mix of patients.
- The model must not be used to diagnose anyone. A person without the classic symptoms could be told they are fine and miss a blood test.

## Conclusion

A short questionnaire separates the two groups in this dataset fairly well (about 87 % accuracy on average), and two questions, about frequent urination and excessive thirst, carry most of the signal. The scores depend on how duplicate rows are handled and on how this sample was collected, so they should not be expected to hold for the general population.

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

This is an individual project with one member. The help I got from an AI assistant is listed in the next section.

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

- Video (Google Drive, in English, about 6.5 minutes): **[Watch the presentation](https://drive.google.com/file/d/1LOk_GLZt7R_eHxv52jYT0x9UHFF9Aj7F/view?usp=sharing)**
