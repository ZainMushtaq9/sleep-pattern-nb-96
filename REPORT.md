# Sleep Pattern Prediction — Stress and Sleep Survey

## 1. Title

Sleep Pattern Prediction from a 116-Student Stress and Sleep Survey: a Leakage-Free Rebuild with an Honest 0.6667 Ceiling

## 2. Abstract

This project predicts whether a university student sleeps 7 or more hours a night from survey answers about bedtime, trouble sleeping and stress levels. The data are 116 students from one university in South India, with 25 survey columns. The target `Sleep_Binary` is derived from the sleep-hours question (7–8 hours and more than 8 hours map to 1; 4–6 hours and less than 4 hours map to 0): 72 students (62.07%) sleep 7+ hours, 44 (37.93%) sleep under 7. The split is 80/20, stratified, seed 42: 92 train, 24 test.

Logistic Regression and Random Forest tie at test accuracy **0.6667** (16/24 correct), macro precision 0.6421, macro recall 0.6000, macro F1 0.5966; Random Forest has the better ROC-AUC (0.7222 vs 0.6519). The 3-fold cross-validation accuracy for Random Forest is **0.6412** (std 0.0269). The majority-class baseline scores 0.625 — the models beat it by about 4 points on a 24-student test set, where one student changing sides moves accuracy by ~4 points. The earlier 96% figure does not verify: it came from target leakage — the sleep-hours question that defines the target stayed in the feature set, and the mapping from that question to the target is exact by construction. With the sleep-hours column dropped from the features, the same task scores 0.6667. That is the honest ceiling for predicting sleep duration from stress and bedtime answers on 116 students.

## 3. Gap

The earlier version of this notebook reported 96% accuracy, and that number was quoted as the result. It does not hold. The target `Sleep_Binary` is derived from the sleep-hours survey question, and that same question column stayed in the feature set. The mapping is exact by construction: every 4–6 hour answer is class 0 and every 7–8 hour answer is class 1 (the notebook's own cross-tabulation shows it). The 96% therefore measured how well the model reads the target's own defining question, not how well stress or bedtime answers predict sleep. It is target leakage, and it inflates the score by about 30 points.

What was missing was a rebuild that removes the leak and reports what the remaining answers can actually do: the sleep-hours column dropped from the features, the timestamp dropped (it is unique per row and cannot generalise), and the result reported on a 24-student test set with the small-n caveat stated, not hidden.

## 4. Innovation

The fix is a **leakage-free rebuild with the leak demonstrated**:

- **The leak is shown, then removed.** The notebook cross-tabulates the sleep-hours answers against the target first (mapping exact by construction: 41 + 3 = 44 class 0, 64 + 8 = 72 class 1), then drops `sleep_hours` from the features. The 0.6667 is measured without the target's own defining question anywhere in the inputs.
- **Timestamp dropped too.** `timestamp` is unique per row and cannot generalise to new students; it is dropped from the features along with the target column.
- **Three models, one split.** Logistic Regression, Random Forest (300 trees) and Gaussian Naive Bayes all run on the same 80/20 stratified split (seed 42) with the same 23 ordinal-encoded features.
- **Unseen-category guard disclosed.** Ordinal encoding with an unseen-code-to-mode mapping handles the 2 unseen category codes in the test set (and 10 unseen codes in the encoded test frame) — the guard is in the notebook and stated here, not hidden.
- **The old number is corrected in the open.** The report states plainly that the earlier 96% came from the leaking column and does not verify, and gives the leakage-free number (0.6667) with its evidence: CV 0.6412, test 0.6667, majority baseline 0.625.

## 5. Methodology

1. **Load** the local file `data_Dataset.xlsx` (116 rows, 25 columns).
2. **Explore** the raw survey: shape, columns, dtypes, missing values (0), exact-duplicate rows (0), age/gender/major counts, target derivation.
3. **Demonstrate the leak**: cross-tabulate the sleep-hours answers against `Sleep_Binary` — the mapping is exact by construction.
4. **Clean**: rename the long survey columns to short names; drop `timestamp`; drop `sleep_hours` from the features (it defines the target); 0 rows removed, 0 missing values.
5. **Build features**: 23 survey columns (gender, age, major, diagnosed, treatment, bedtime, fall-asleep time, wake-up time, 8 trouble-sleeping items, 7 stress items), ordinal-encoded with an unseen-code-to-mode guard.
6. **Split** 80/20, stratified, seed 42: train 92 (7+ hour rate 0.6196), test 24 (7+ hour rate 0.625).
7. **Baseline**: majority class (7+ hours), test accuracy 0.625, macro F1 0.3846.
8. **Train** three models: Logistic Regression (max_iter=1000, scaled), Random Forest (300 trees), Gaussian Naive Bayes.
9. **Validate** with 3-fold stratified cross-validation on the training set (Random Forest) and per-class results on the test set.
10. **Evaluate** on the 24 held-out test students: accuracy, balanced accuracy, macro precision/recall/F1, ROC-AUC, classification report, confusion matrix, ROC curves, feature importances. All metrics are saved to `results_summary.csv`.

## 6. Dataset

The data are a stress and sleep survey of 116 students at a university in South India, in the local file `data_Dataset.xlsx`. **The data file is not shipped in the repository** — place `data_Dataset.xlsx` in the same folder as the notebook to rerun it.

| Item | Value |
|---|---|
| File | `data_Dataset.xlsx` (not shipped in the repository) |
| Rows | 116 students |
| Columns | 25 survey columns |
| Target | `Sleep_Binary`: 1 = 7+ hours (72 students, 62.07%), 0 = under 7 hours (44 students, 37.93%) |
| Target derivation | From the sleep-hours question: 7–8 hours (64) and more than 8 hours (8) map to 1; 4–6 hours (41) and less than 4 hours (3) map to 0 |
| Features used | 23 (sleep_hours and timestamp dropped) |
| Age | 18–20: 96, 21–23: 19, 24–25: 1 |
| Gender | Female 62, Male 52, Non-binary 2 |
| Majors | 18 (Computer Science 44, Biotech 24, design 10, Mechanical 9, EEE/ECE/EIE 9) |
| Missing values | 0 |
| Exact-duplicate rows | 0 |
| Train / test split | 80/20, stratified, seed 42 → train 92, test 24 |

Bedtime matters a little: students who go to bed 9pm–11pm sleep 7+ hours 87.5% of the time, against 58.2% for 11pm–1am and 57.8% for 1am–3am. Waking in the middle of the night three or more times a week drops the 7+ hour rate to 38.9%, against 73.2% for those who never do. Stress levels show no clean pattern — the 7+ hour rate barely moves across stress levels for most items.

![Target balance (n=116)](figures/target-balance.png)

## 7. Results

All numbers below come from the executed notebook outputs and `results_summary.csv`. Nothing is estimated or rounded beyond the four decimals shown.

### Model comparison (test set, n = 24)

| Model | Test accuracy | Balanced accuracy | Precision (macro) | Recall (macro) | F1 (macro) | ROC-AUC | CV accuracy (3-fold, train only) |
|---|---|---|---|---|---|---|---|
| **LogisticRegression** | **0.6667** | 0.6000 | 0.6421 | 0.6000 | 0.5966 | 0.6519 | — |
| **RandomForest** | **0.6667** | 0.6000 | 0.6421 | 0.6000 | 0.5966 | 0.7222 | **0.6412** |
| GaussianNB | 0.6250 | 0.5889 | 0.5938 | 0.5889 | 0.5901 | 0.6074 | — |

Logistic Regression and Random Forest tie on every test metric except ROC-AUC, where Random Forest is better (0.7222 vs 0.6519). Gaussian Naive Bayes scores 0.6250 — exactly the majority-class baseline. The majority-class baseline scores **0.625** accuracy with macro F1 0.3846.

### Cross-validation folds (Random Forest, 3-fold, accuracy)

| CV accuracy per fold | CV mean | CV std |
|---|---|---|
| 0.6129, 0.6774, 0.6333 | 0.6412 | 0.0269 |

### Classification report — best model, test set (n = 24)

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| under 7 hours | 0.6000 | 0.3333 | 0.4286 | 9 |
| 7+ hours | 0.6842 | 0.8667 | 0.7647 | 15 |
| **Accuracy** | | | **0.6667** | **24** |
| Macro avg | 0.6421 | 0.6000 | 0.5966 | 24 |
| Weighted avg | 0.6526 | 0.6667 | 0.6387 | 24 |

Confusion matrix (rows true, columns predicted): [[3, 6], [2, 13]] — the model finds 13 of 15 long sleepers but only 3 of 9 short sleepers. It leans heavily towards predicting 7+ hours, which is the majority class.

![ROC curves](figures/roc-curves.png)

### Feature importance (RandomForest, top 12)

| Feature | Importance |
|---|---|
| major | 0.0783 |
| trouble_Wake_up_in_the_middle_of_the_n | 0.0782 |
| trouble_Have_bad_dreams | 0.0598 |
| stress_Confronting_someone | 0.0581 |
| fall_asleep | 0.0563 |
| trouble_Cannot_get_to_sleep_within_30 | 0.0556 |
| stress_Doing_something_without_help | 0.0545 |
| stress_Meeting_a_new_person | 0.0530 |
| stress_Asking_for_help | 0.0522 |
| stress_A_week_before_exams | 0.0491 |
| bedtime | 0.0473 |
| trouble_Feel_too_cold | 0.0450 |

Importances are flat (top feature 0.0783, and 23 features share the rest) — no single survey answer drives the prediction, which matches the weak per-item patterns in the EDA.

![RandomForest top 12 feature importances](figures/feature-importance.png)

## 8. Validation

- **Cross-validation:** 3-fold stratified CV on the 92 training students only. Random Forest scores 0.6129, 0.6774, 0.6333 (mean 0.6412, std 0.0269). Test accuracy 0.6667 sits 0.0255 above the CV mean — within a plausible split-to-split range at this size.
- **Train/test gap:** Random Forest train accuracy 1.0, test accuracy 0.6667, gap 0.3333. The forest memorises the 92 training rows.
- **Overfit / underfit verdict:** overfitting on the training rows (train 1.0 vs test 0.6667), but the honest ceiling is ~0.64–0.67: CV 0.6412 and test 0.6667 agree, and Logistic Regression — which cannot memorise the same way — ties Random Forest on the test set at 0.6667. The binding limit is the data: 116 self-reported survey rows, one university, and stress answers that barely move the 7+ hour rate.
- **Honest reading of 0.6667:** the score is real under the leakage-free protocol, and its limits are the protocol's limits. The test set has only 24 students — one student changing sides moves accuracy by ~4 points — so 0.6667 is a fragile number: 16 of 24 correct, and the confidence interval around it is wide. The data are self-reported survey answers, not measurements, so they carry recall and reporting bias. This notebook must not be used to assess sleep, stress or mental health, or to make health decisions.
- **Data quality:** 0 missing values, 0 duplicate rows; cleaning removed nothing. The leak was in the feature set, not in the rows.

## 9. Final prediction demo

The last notebook cell runs the best model (Logistic Regression, tied best at test accuracy 0.6667) live on 3 randomly sampled held-out test students (seed 42), with the true label next to each prediction:

| Sample | Predicted | True | Verdict |
|---|---|---|---|
| 1 | 7+ hours | 7+ hours | CORRECT |
| 2 | 7+ hours | 7+ hours | CORRECT |
| 3 | 7+ hours | 7+ hours | CORRECT |

**Correct: 3 / 3.** All three sampled students are 7+ hour sleepers, the majority class — the demo checks the model on the class it predicts most readily, not on the short sleepers it mostly misses (recall 0.3333).

## 10. Future plan

1. **More students, more universities.** 116 students from one university cannot support a general claim; a larger, multi-university sample is the first step before any other modelling.
2. **Measured sleep, not self-reported.** Actigraphy or sleep-diary data would replace recall-biased survey answers with measurements.
3. **Drop the majority lean.** The model predicts 7+ hours for most students (recall 0.8667 vs 0.3333); a tuned threshold or class weights should be tested specifically on under-7-hour recall.
4. **Regularise the forest.** Random Forest trains at 1.0 on 92 rows; shallower trees or fewer estimators should be tested to close the 0.3333 train–test gap.
5. **Repeated splits.** Report the mean and spread over several 80/20 splits instead of a single split, since one student moves accuracy by ~4 points at n = 24.
6. **Feature pruning.** Test whether the model holds up with only the bedtime and trouble-sleeping items, dropping the sparse major and timestamp-adjacent columns entirely.

## 11. References

- Stress and Sleep Patterns in a University at South of India — survey of 116 students on sleep, bedtime, stress and mental health; file `data_Dataset.xlsx`. (Data provenance; the file is not shipped in this repository.)
- Scikit-learn — OrdinalEncoder, StandardScaler, Pipeline, LogisticRegression, RandomForestClassifier, GaussianNB, StratifiedKFold cross-validation, classification metrics.
- NumPy / pandas / Matplotlib / openpyxl — numerical work, data handling, figures and Excel reading.

## 12. Reproducibility

- **Notebook:** `47-sleep-pattern-nb-96-github.ipynb` — 34 code cells, all executed with stored outputs (execution counts 1–34, 0 errors). Run top to bottom; it regenerates `results_summary.csv` from the data file.
- **File needed in the same folder:** `data_Dataset.xlsx` (116 rows, 25 columns). The notebook loads this local file only — no download step and no external data path. The file is not shipped in the repository.
- **Environment:** Python 3.12; NumPy, pandas, Matplotlib, scikit-learn, openpyxl. Random seeds are fixed (`random_state=42`) for the split, the models and the cross-validation folds, so a rerun gives the same numbers.
- **Split rule (exact):** drop `sleep_hours` and `timestamp` from the features (23 features); 80/20 stratified split (seed 42) → train 92, test 24; ordinal encoding with an unseen-code-to-mode guard.
- **Expected outputs:** Logistic Regression and Random Forest test accuracy 0.6667 with CV 0.6412; GaussianNB 0.6250; majority baseline 0.625; final demo 3/3 CORRECT.
- **Figures:** all figures in `figures/` are the notebook's own stored plot outputs, extracted unchanged.
