# Sleep Pattern Prediction — Stress and Sleep Patterns Dataset
An ML notebook, with a full 30-cell EDA,
model training and validation.
Training and results are identical to the checked baseline (same Excel file,
same sleep-hours mapping to the binary target, same OrdinalEncoder on all
features, same 80/20 stratified split with seed 42, same CategoricalNB).
Only the variable names were renamed consistently throughout the notebook,
and 30 EDA cells (EDA 1–30) were added. No new models were added and nothing
in the training pipeline was changed.
- **Dataset:** Stress and Sleep Patterns in a University at South of India — 116 students, survey answers on sleep, bedtime, stress and mental health
- **Notebook:** `sleep-pattern-nb-96.ipynb` (40 code cells, 0 markdown cells, executed, no errors)
- **Full report:** `REPORT.md`
## Results (verified, test set n=24, seed 42)
The verified result matches the 96% figure (0.9583, 23 of 24 correct).
| Model | Accuracy | Balanced accuracy | F1 (macro) | ROC-AUC |
|---|---|---|---|---|
| Naive Bayes (CategoricalNB) | **0.9583** | 0.9667 | 0.9564 | 0.9926 |
Per class: under 7 hours (0): precision/recall/F1 0.90/1.00/0.95; 7+ hours (1): 1.00/0.93/0.97. Confusion matrix (test, n=24): [[9, 0], [1, 14]].
3-fold CV (training set): mean **0.9344**, std 0.0277; fold scores 0.9355, 0.9677, 0.9000. Majority-class baseline: 0.6250.
**Leakage caveat:** the target is derived from the sleep-hours survey question, and that same question stays in the feature set (EDA 15 shows perfect separation), so the 96% is inflated by design — see `REPORT.md` §5 and §8.
## Graphs
![Target balance](outputs/figures/eda05_target_balance.png)
![Sleep-hours question by target](outputs/figures/eda15_sleep_hours_by_target.png)
![Confusion matrix](outputs/figures/confusion_matrix.png)
![Feature influence](outputs/figures/feature_importance.png)
![ROC curve](outputs/figures/roc_curve.png)
![Learning curve](outputs/figures/learning_curve.png)
## What's inside
- `sleep-pattern-nb-96.ipynb` — clean notebook: 40 code cells only (0 markdown cells), 30 EDA code cells (EDA 1–EDA 30),
CategoricalNB training, validation (CV, confusion matrix, ROC, classification report, learning curve)
- `data/Stress and Sleep Patterns in a University at South of India/Dataset.xlsx` — dataset (116 rows)
- `outputs/figures/` — 28 PNG charts
- `outputs/tables/` — 33 CSV tables (model comparison, CV, classification report, dataset summary, …)
## How to run
```bash
cd 47-sleep-pattern-nb-96
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
sleep-pattern-nb-96.ipynb \
--output sleep-pattern-nb-96.ipynb \
--ExecutePreprocessor.timeout=1200
```
Runs in a few minutes and regenerates `outputs/figures/` and `outputs/tables/`.
