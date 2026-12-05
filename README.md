# Sleep Pattern Prediction — Stress and Sleep Survey

Predict whether a student sleeps 7 or more hours a night from bedtime, trouble-sleeping and stress survey answers — with the target leakage removed.

## Results

| Model | Test accuracy | Balanced accuracy | Precision (macro) | Recall (macro) | F1 (macro) | ROC-AUC | CV accuracy (3-fold) |
|---|---|---|---|---|---|---|---|
| **LogisticRegression** | **0.6667** | 0.6000 | 0.6421 | 0.6000 | 0.5966 | 0.6519 | — |
| **RandomForest** | **0.6667** | 0.6000 | 0.6421 | 0.6000 | 0.5966 | 0.7222 | **0.6412** |
| GaussianNB | 0.6250 | 0.5889 | 0.5938 | 0.5889 | 0.5901 | 0.6074 | — |

- Test set: **24 held-out students** (9 under 7 hours, 15 at 7+ hours), 16 correct for the best models.
- Majority-class baseline: **0.625** — the models beat it by about 4 points; one student changing sides moves accuracy by ~4 points.
- The earlier 96% figure does **not** verify: it came from target leakage — the sleep-hours question that defines the target stayed in the features. With that column dropped, the honest ceiling is **0.6667**.
- Under-7-hour recall is only **0.3333** (3 of 9 short sleepers found) — the model leans towards the majority class.
- Final live demo in the notebook: **3/3 CORRECT** on three sampled test students (all 7+ hour sleepers).
- Honest ceiling: 116 self-reported survey rows from one university; stress answers barely move the 7+ hour rate. Full discussion in `REPORT.md`.

## Data

116 students at a university in South India, 25 survey columns, in `data_Dataset.xlsx`. Target: 72 students (62.07%) sleep 7+ hours, 44 (37.93%) sleep under 7. Features: 23 survey answers (gender, age, major, diagnosis/treatment, bedtime, fall-asleep time, wake-up time, 8 trouble-sleeping items, 7 stress items) — the sleep-hours question and the timestamp are dropped, because the first defines the target and the second is unique per row. 0 missing values, 0 duplicate rows. Split is 80/20, stratified, seed 42 (train 92 / test 24). **The data file is not shipped in the repository** — place `data_Dataset.xlsx` in the same folder as the notebook to rerun it.

Bedtime matters a little (9pm–11pm bedtimes sleep 7+ hours 87.5% of the time vs 58.2% for 11pm–1am); waking in the middle of the night three or more times a week drops the 7+ hour rate to 38.9%. No single feature dominates (top importance 0.0783).

![Target balance (n=116)](figures/target-balance.png)

![ROC curves](figures/roc-curves.png)

![RandomForest top 12 feature importances](figures/feature-importance.png)

## Files

- `47-sleep-pattern-nb-96-github.ipynb` — the full analysis, 34 code cells, executed with stored outputs (0 errors). Loads the local `data_Dataset.xlsx`, drops the leaking columns, trains three models, validates and evaluates.
- `REPORT.md` — the complete report: gap, innovation, methodology, dataset, results, validation, prediction demo, future plan, references, and rerun notes.
- `figures/` — the notebook's own plot outputs: target balance, ROC curves, feature importance.

## Rerunning

Python 3.12 with NumPy, pandas, Matplotlib, scikit-learn and openpyxl. Place `data_Dataset.xlsx` in the same folder as the notebook and run it top to bottom — it regenerates `results_summary.csv`. All random seeds are fixed (`random_state=42`), so a rerun gives the same numbers.
