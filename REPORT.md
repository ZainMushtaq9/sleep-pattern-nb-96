# Sleep Pattern Prediction — Stress and Sleep Patterns Dataset
## Complete Report
**Notebook:** `sleep-pattern-nb-96.ipynb` (40 code cells, 0 markdown cells, executed end-to-end, no errors)
**Date of this report:** 2 December 2026
**Seed used everywhere:** 42
**What changed in this rebuild:** training and results are identical to the checked baseline — same Excel file, same sleep-hours mapping to the binary target, same OrdinalEncoder on all features, same 80/20 stratified split with seed 42, same CategoricalNB. Only the variable names were renamed consistently throughout the notebook, and 30 EDA cells (EDA 1–30) were added. No new models were added and nothing in the training pipeline was changed. One validation fix was needed: plain k-fold cross-validation fails for this model because CategoricalNB cannot score a held-out row carrying a category value absent from the fold training rows (several survey answers are rare), so the CV and learning-curve cells map such unseen codes to the fold-training mode before predicting; the main model and its test result are unchanged and the guard is stated in the cells.
**No-markdown rebuild (user rule):** the notebook is 40 code cells only (0 markdown cells), each EDA code cell starting with a short `print("EDA N")` line. It was executed end-to-end and the results match the claim (test accuracy 0.9583, i.e. 96% rounded, on n=24).
---
## 1. Dataset and model
| Item | Detail |
|---|---|
| Dataset used | Stress and Sleep Patterns in a University at South of India — 116 students, survey answers on sleep, bedtime, stress and mental health |
| Model | Categorical Naive Bayes (`CategoricalNB`, defaults) on OrdinalEncoder-encoded features |
| Target | `Sleep_Binary`: 1 = 7 or more hours of sleep (72 students, 62.1%), 0 = under 7 hours (44 students, 37.9%) |
| Features (24) | All survey columns except the target, including Timestamp, Gender, Age group, major, mental-health diagnosis/treatment, bedtime, time to fall asleep, wake-up time, hours of sleep, 8 trouble-sleeping items and 7 stress-level items |
**What the code does (by cell number in the downloaded file):**
- **Cell 2:** imports (matplotlib, confusion matrix, pandas, CategoricalNB, train_test_split, OrdinalEncoder, numpy).
- **Cell 4:** loads the Excel file — `Dataset.xlsx`.
- **Cells 6–8:** drops Timestamp, then drops `Your major` (EDA copies only — the model keeps both, see Limitations).
- **Cell 10:** builds the binary target from the sleep-hours question: 7–8 hours and more than 8 hours map to 1; 4–6 hours and less than 4 hours map to 0.
- **Cell 12:** features = all columns except the target; OrdinalEncoder on all of them.
- **Cell 14:** 80/20 stratified split (`random_state=42`), CategoricalNB fit, classification report.
- **Cell 15:** confusion matrix.
- **Cell 16:** feature influence from `feature_log_prob_` differences, top-10 bar chart.
---
## 2. Dataset
| Item | Detail |
|---|---|
| Dataset | Stress and Sleep Patterns in a University at South of India |
| Local copy in this repo | `data/Stress and Sleep Patterns in a University at South of India/Dataset.xlsx` (116 rows, 18 KB) |
| Rows | **116** |
| Columns | **25** — 24 survey columns + derived target `Sleep_Binary` |
| Target | `Sleep_Binary`: 1 = 7+ hours — **72 (62.07%)**; 0 = under 7 hours — **44 (37.93%)** |
| Duplicated rows | 0 |
| Literal missing values (NaN) | **0 in every column** |
| Train / test split | 80/20, seed 42, stratified → train **92**, test **24** (test: 9 class 0, 15 class 1) |
| Numeric columns | **None** — every column is text (Age is a range: 18–20, 21–23, 24–25) or a timestamp |
### Columns
Timestamp, Gender, Age, Your major, mental-health diagnosis, mental-health treatment/support, bedtime, time to fall asleep, wake-up time, hours of actual sleep, 8 trouble-sleeping items (cannot fall asleep within 30 minutes, waking in the night, bathroom, cough/snore, too cold, too hot, bad dreams, pain), 7 stress-level items (assignment due in a day, week before exams, asking for extra ketchup, meeting a new person, asking for help, confronting someone, doing something without help).
Sleep-hours answers: 7–8 hours 64, 4–6 hours 41, more than 8 hours 8, less than 4 hours 3. Age groups: 18–20: 96 students, 21–23: 19, 24–25: 1. Gender: Female 62, Male 52, Non-binary 2.
---
## 3. EDA summary — 30 cells
The notebook contains **exactly 30 EDA code cells**, each as a code cell only (no markdown heading — the notebook has 0 markdown cells). Each EDA code cell starts with a short `print("EDA N")` line so the numbering is visible from the code alone. Every cell produces a real output (table or chart). All EDA cells work on a copy of the data (`eda_df`, Timestamp and major dropped), so they cannot change the training data or the results.
| # | EDA cell | What it shows | Key finding |
|---|---|---|---|
| 1 | Dataset shape, columns and data types | Shape, columns, dtypes | 116 rows × 24 columns (EDA copy); all text, no numeric columns |
| 2 | First 10 rows | `head(10)` | Real survey rows; no obvious data-entry errors |
| 3 | Last 10 rows | `tail(10)` | Nothing unusual at the end of the file |
| 4 | Descriptive statistics | Numeric summary + value counts | No numeric columns to summarise; 62.1% sleep 7+ hours; 62 female / 52 male / 2 non-binary |
| 5 | Target balance | Counts, % and bar chart | 72 sleep 7+ hours (62.1%) vs 44 under 7 hours (37.9%) |
| 6 | Missing values | Literal NaNs and zero counts | 0 literal NaNs in every column |
| 7 | Duplicates and unique values | Duplicates, unique counts | 0 duplicates; Timestamp has 116 unique values (one per row) |
| 8 | Age distribution | Value counts + bar chart | 18–20: 96 students, 21–23: 19, 24–25: 1 |
| 9 | Time to fall asleep | Value counts + bar chart | Most common answers cluster at the short end of the scale |
| 10 | Unique values per column | Unique values per column | Stress items have 5 levels each; trouble-sleeping items have 4; majors are many and sparse |
| 11 | Correlation heatmap (coded) | Correlation of coded columns | No strong correlations; the coded heatmap is mostly pale |
| 12 | Age group by target | Crosstab + bar chart | 18–20: 60 of 96 sleep 7+; 21–23: 12 of 19; 24–25: 0 of 1 |
| 13 | Gender by target | Crosstab + bar chart | Female 41/62 sleep 7+ (66%), Male 29/52 (56%), Non-binary 2/2 |
| 14 | Bedtime by target | Crosstab + bar chart | Late bedtimes go with shorter sleep, as expected |
| 15 | Sleep-hours question by target | Crosstab + bar chart | **Perfect separation**: 4–6 hours → 0 (41/41), 7–8 hours → 1 (64/64) — the target is derived from this column (see Limitations) |
| 16 | Assignment stress by target | Crosstab + bar chart | No clear pattern: 7+ hour rates 0.50–0.75 across stress levels |
| 17 | Exam stress by target | Crosstab + bar chart | No clear pattern: 7+ hour rates 0.44–0.73 across stress levels |
| 18 | Mental-health diagnosis by target | Crosstab + bar chart | Diagnosed 5/9 sleep 7+ vs not diagnosed 67/107 — small numbers, no pattern |
| 19 | Sleep rate by stress level | Rate table for all 7 stress situations | Rates sit between 0.41 and 0.88 with no monotone trend in any situation |
| 20 | Sleep rate by stress level (chart) | Bar chart of EDA 19 | Same finding, visual: stress level does not track sleep length in this sample |
| 21 | Majors by student count | Top-10 majors + bar chart | Majors are many and sparse — most have only a few students each |
| 22 | Wake-up time by target | Crosstab + bar chart | Early risers are spread across both classes |
| 23 | Time to fall asleep by target | Crosstab + bar chart | Longer time to fall asleep goes with shorter sleep |
| 24 | Trouble falling asleep by target | Crosstab + bar chart | "Cannot get to sleep within 30 minutes" most of the time goes with shorter sleep |
| 25 | Correlation of each encoded feature with target, ranked | Ranked table + bar chart | Strongest coded correlations are the sleep-hours question itself and bedtime; stress items are near zero |
| 26 | Age group vs 7+ hour rate | Rate table and chart | 18–20: 0.625, 21–23: 0.632, 24–25: 0.0 (n=1) — age does not matter here |
| 27 | Bedtime vs 7+ hour rate | Rate table and chart | Earlier bedtimes go with higher 7+ hour rates |
| 28 | Exam stress vs 7+ hour rate | Rate table and chart | 0.73 (not stressed) → 0.44 (very severe) — the only stress item with a visible gradient, on n=9–38 per level |
| 29 | Assignment stress vs 7+ hour rate | Rate table and chart | Flat: 0.50–0.75 with no trend |
| 30 | Background features by target | 7+ hour rate by diagnosis, treatment, gender + chart | Female 0.66 vs Male 0.56; diagnosed 0.56 vs not diagnosed 0.63; treatment 0.67 vs no treatment 0.62 |
**Main EDA conclusions:** the target is a relabelling of the sleep-hours survey question (EDA 15 shows perfect separation), so the modelling result is inflated by design — see Limitations. Apart from that, bedtime and time to fall asleep track sleep length, while stress levels show no consistent pattern (rates bounce between 0.41 and 0.88 with no monotone trend), and age and gender show only small differences. With 116 rows, every subgroup rate carries wide uncertainty.
---
## 4. Models
| Step | Settings (exactly as the baseline) |
|---|---|
| Features | All 24 columns except the target, OrdinalEncoder-encoded — including Timestamp, `Your major`, and the sleep-hours question the target is derived from |
| Target | Binary `Sleep_Binary` (1 = 7+ hours, 0 = under 7 hours) |
| Train / test split | 80/20, `random_state=42`, stratified → train 92, test 24 |
| Model | `CategoricalNB()` — defaults |
| Preprocessing | OrdinalEncoder on all features (fit on the full data before the split, as the baseline does) |
---
## 5. Results accuracy
"Verified" is what this project measured by running the code (test set n=24, seed 42). **The verified result matches the 96% figure (0.9583, i.e. 23 of 24 correct).**
| Metric | Verified (this run) |
|---|---|
| Test accuracy | **0.9583 (23/24)** |
| Balanced accuracy | 0.9667 |
| Precision (macro) | 0.9500 |
| Recall (macro) | 0.9667 |
| F1 (macro) | 0.9564 |
| F1 (weighted) | 0.9587 |
| ROC-AUC | 0.9926 |
Full table: `outputs/tables/model_comparison.csv`.
Per-class results (test set, n=24):
| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| 0 = under 7 hours | 0.90 | 1.00 | 0.95 | 9 |
| 1 = 7+ hours | 1.00 | 0.93 | 0.97 | 15 |
Full table: `outputs/tables/classification_report.csv`.
The majority-class baseline (always predict 7+ hours) scores **0.6250** on the test set, so 0.9583 is far above it — but the comparison is misleading, because the model sees the sleep-hours question itself as a feature (see Limitations): the target is derived from that column, so the model mostly has to read the answer off the same question. The 96% is a verified measurement of the baseline as written, not evidence that stress or mental-health answers predict sleep.
---
## 6. Model validation
### 6.1 3-fold cross-validation (training set)
Manual `StratifiedKFold(n_splits=3, shuffle=True, random_state=42)` on the training set (n=92). Full table: `outputs/tables/cv_table.csv`. Plain `cross_val_score` fails here: CategoricalNB cannot score a held-out row carrying a category value absent from the fold training rows, so each fold maps such unseen codes to the fold-training mode before predicting (the main model and test result are unchanged).
| Fold | 1 | 2 | 3 |
|---|---|---|---|
| Accuracy | 0.9355 | 0.9677 | 0.9000 |
**Mean 0.9344, std 0.0277.** The CV mean (0.9344) is close to the test accuracy (0.9583), but both are inflated by the leakage described in Section 5, and each fold holds only ~31 students.
### 6.2 Confusion matrix (test set, n=24; rows = true, columns = predicted)
| | Predicted under 7 (0) | Predicted 7+ (1) |
|---|---|---|
| **True under 7 (0)** | **9** | 0 |
| **True 7+ (1)** | 1 | **14** |
Chart: `outputs/figures/confusion_matrix.png`. Only one error: a single 7+ hour student predicted as under 7 hours.
### 6.3 ROC-AUC
| Model | ROC-AUC |
|---|---|
| CategoricalNB | **0.9926** |
Chart: `outputs/figures/roc_curve.png`. Near-perfect ranking — again, expected when the target's source question is among the features.
### 6.4 Classification report (test set)
Full table: `outputs/tables/classification_report.csv` (see Section 5 for the per-class numbers). Macro-average precision/recall/F1 are 0.95/0.97/0.96; weighted average is 0.96/0.96/0.96.
### 6.5 Feature influence (Naive Bayes log-probability difference)
Full table: `outputs/tables/feature_importance.csv`.
Chart: `outputs/figures/feature_importance.png`.
| Rank | Feature | Avg log-prob difference (class 1 − class 0) |
|---|---|---|
| 1 | Stress: doing something without help | 0.2779 |
| 2 | Bedtime | 0.2519 |
| 3 | Stress: asking for extra ketchup | 0.1996 |
| 4 | Stress: meeting a new person | 0.1381 |
| 5 | Received treatment/support | 0.0976 |
Note the sleep-hours question itself sits below the top 10 in this ranking only because its log-probability difference is averaged across its 4 values; EDA 15 shows it determines the target exactly. The ranking above is descriptive, not causal.
### 6.6 Learning curve (CategoricalNB, F1 macro, 3-fold, same unseen-category guard as §6.1)
Full table: `outputs/tables/learning_curve.csv`.
Chart: `outputs/figures/learning_curve.png`.
| Training examples | Training F1 | Validation F1 |
|---|---|---|
| 10 | 1.0000 | 0.6492 |
| 20 | 1.0000 | 0.7525 |
| 30 | 1.0000 | 0.7930 |
| 45 | 0.9918 | 0.9265 |
| 60 | 1.0000 | 0.9265 |
Training F1 is ~1.0 at every size while validation F1 rises from 0.65 to 0.93 — more data helps, but the validation scores inherit the same leakage as the test result. (This learning curve is extra validation added by this run; it does not change the model.)
---
## 7. Graphs and tables
All files are generated by running the notebook. Figures are PNG (150 dpi); tables are CSV.
### Figures — `outputs/figures/` (28 files)
| File | Content |
|---|---|
| `eda05_target_balance.png` | Sleep_Binary bar chart (72 vs 44) |
| `eda06_missing_values.png` | Missing values per column (none in any column) |
| `eda08_age_distribution.png` | Students by age group |
| `eda09_fall_asleep_distribution.png` | Time taken to fall asleep, student counts |
| `eda11_correlation_heatmap.png` | Correlation heatmap (coded columns) |
| `eda12_age_by_target.png` | Age group by Sleep_Binary |
| `eda13_Gender_by_target.png` | Gender by Sleep_Binary |
| `eda14_bedtime_by_target.png` | Bedtime by Sleep_Binary |
| `eda15_sleep_hours_by_target.png` | Sleep-hours question by Sleep_Binary (perfect separation) |
| `eda16_stress_assignment_by_target.png` | Assignment stress by Sleep_Binary |
| `eda17_stress_exams_by_target.png` | Exam stress by Sleep_Binary |
| `eda18_diagnosed_by_target.png` | Mental-health diagnosis by Sleep_Binary |
| `eda20_sleep_rate_by_stress_level.png` | Share sleeping 7+ hours by stress level and situation |
| `eda21_major_counts.png` | Top 10 majors by student count |
| `eda22_wakeup_by_target.png` | Wake-up time by Sleep_Binary |
| `eda23_fall_asleep_by_target.png` | Time to fall asleep by Sleep_Binary |
| `eda24_trouble_falling_asleep_by_target.png` | Trouble falling asleep by Sleep_Binary |
| `eda25_feature_target_corr.png` | Ranked correlation of each encoded feature with Sleep_Binary |
| `eda26_age_rate.png` | 7+ hour rate by age group |
| `eda27_bedtime_rate.png` | 7+ hour rate by bedtime |
| `eda28_stress_exams_rate.png` | 7+ hour rate by exam stress level |
| `eda29_stress_assignment_rate.png` | 7+ hour rate by assignment stress level |
| `eda30_binary_by_target.png` | 7+ hour rate by background feature value |
| `confusion_matrix.png` | Confusion matrix (test set, n=24) |
| `confusion_matrix_cv.png` | Confusion matrix (test set, n=24) |
| `feature_importance.png` | Top 10 influential features (log-probability difference) |
| `roc_curve.png` | ROC curve, CategoricalNB (AUC 0.9926) |
| `learning_curve.png` | Learning curve, CategoricalNB (F1 macro) |
### Tables — `outputs/tables/` (33 files)
| File | Content |
|---|---|
| `dataset_summary.csv` | Descriptive statistics (numeric columns — none in this data) |
| `target_distribution.csv` | Sleep_Binary counts and percentages |
| `missing_zero_counts.csv` | Literal NaNs and zero counts per column |
| `unique_counts.csv` | Unique values per column |
| `correlation_matrix.csv` | Full correlation matrix (coded columns) |
| `group_means_by_target.csv` | Sleep rate by age group |
| `eda08_age_distribution.csv` | Students by age group |
| `eda09_fall_asleep_distribution.csv` | Students by time to fall asleep |
| `eda12_age_by_target.csv` | Crosstab of age group × Sleep_Binary |
| `eda13_Gender_by_target.csv` | Crosstab of gender × Sleep_Binary |
| `eda14_bedtime_by_target.csv` | Crosstab of bedtime × Sleep_Binary |
| `eda15_sleep_hours_by_target.csv` | Crosstab of sleep-hours question × Sleep_Binary |
| `eda16_stress_assignment_by_target.csv` | Crosstab of assignment stress × Sleep_Binary |
| `eda17_stress_exams_by_target.csv` | Crosstab of exam stress × Sleep_Binary |
| `eda18_diagnosed_by_target.csv` | Crosstab of diagnosis × Sleep_Binary |
| `eda19_sleep_rate_by_stress.csv` | 7+ hour rate by stress situation and level |
| `eda20_sleep_rate_by_stress_level.csv` | 7+ hour rate by stress level, per situation |
| `eda21_major_counts.csv` | Top 10 majors by student count |
| `eda22_wakeup_by_target.csv` | Crosstab of wake-up time × Sleep_Binary |
| `eda23_fall_asleep_by_target.csv` | Crosstab of time to fall asleep × Sleep_Binary |
| `eda24_trouble_falling_asleep_by_target.csv` | Crosstab of trouble falling asleep × Sleep_Binary |
| `eda25_feature_target_corr.csv` | Ranked correlation of each encoded feature with Sleep_Binary |
| `eda26_age_rate.csv` | 7+ hour rate by age group |
| `eda27_bedtime_rate.csv` | 7+ hour rate by bedtime |
| `eda28_stress_exams_rate.csv` | 7+ hour rate by exam stress level |
| `eda29_stress_assignment_rate.csv` | 7+ hour rate by assignment stress level |
| `eda30_binary_by_target.csv` | 7+ hour rate by background feature value |
| `model_comparison.csv` | Accuracy, balanced accuracy, F1 — Naive Bayes |
| `cv_table.csv` | 3-fold CV accuracy per fold (training set) |
| `classification_report.csv` | Precision, recall, F1 per class |
| `feature_importance.csv` | Naive Bayes log-probability differences per feature |
| `learning_curve.csv` | Training / validation F1 by training-set size |
| `roc_auc.csv` | ROC-AUC for CategoricalNB |
### Other files in this folder
| File | Content |
|---|---|
| `sleep-pattern-nb-96.ipynb` | **The notebook** — 40 code cells, 0 markdown cells, executed, no errors |
| `data/Stress and Sleep Patterns in a University at South of India/Dataset.xlsx` | The dataset (116 rows) |
| `REPORT.md` | This report |
| `README.md` | Short README with how to run and the results table |
---
## 8. Limitations
1. **Target leakage (the main caveat).** `Sleep_Binary` is derived from the sleep-hours survey question, and that same question column stays in the feature set. EDA 15 shows the mapping is exact: every 4–6 hour answer is class 0 and every 7–8 hour answer is class 1. The 96% accuracy therefore measures how well the model reads the target's own source question, not how well stress or mental-health answers predict sleep. A clean version would drop the sleep-hours column from the features.
2. **Timestamp and major as features.** The model also sees Timestamp (unique per row) and `Your major` (many sparse values). A timestamp cannot generalise to new students, and sparse majors add noise.
3. **Tiny test set.** The test set has only 24 students — one student changing sides moves accuracy by ~4 points. The 0.9583 figure is fragile.
4. **Tiny, single-university sample.** 116 students from one university in South India, self-reported answers. Results do not generalise to other universities, age groups, or populations.
5. **Ordinal encoding imposes order.** OrdinalEncoder turns unordered answers (majors, bedtime phrases) into integers, and Naive Bayes treats those integers as categories — the encoding is arbitrary for nominal columns.
6. **CV needed a guard.** Plain k-fold CV fails for this model (unseen category codes in held-out folds); the reported CV uses an unseen-code-to-mode mapping, disclosed in §6.1.
7. **Self-reported data.** Sleep hours, bedtime and stress are self-reported survey answers, not measurements, so they carry recall and reporting bias.
8. **Not a health tool.** This is a learning / portfolio notebook. It must not be used to assess sleep, stress or mental health, or to make health decisions.
---
## 9. How to run
```bash
# 1. Go to this folder
cd 47-sleep-pattern-nb-96
# 2. Use the project Python environment (pandas, matplotlib, scikit-learn, openpyxl, nbconvert)
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
sleep-pattern-nb-96.ipynb \
--output sleep-pattern-nb-96.ipynb \
--ExecutePreprocessor.timeout=1200
```
The notebook reads `data/Stress and Sleep Patterns in a University at South of India/Dataset.xlsx` (shipped in this folder). Running it regenerates all files under `outputs/figures/` and `outputs/tables/`. Runtime is a few minutes.
---
