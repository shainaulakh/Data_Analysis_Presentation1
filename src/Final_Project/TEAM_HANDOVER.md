# Group 7 notebook handover

## Current environment and reproduction

The final notebook was executed on Windows using the registered **Python (Group 7 Final Project)** kernel, which runs Python 3.12.10 from the repository-local `.venv`. The environment uses the versions pinned in [requirements.txt](../../requirements.txt). To recreate it from the repository root in PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m ipykernel install --user --name group7_final --display-name "Python (Group 7 Final Project)"
```

Keep `data/day.csv` and `data/open_meteo_weather.csv` in the repository `data` folder. Select the named kernel, restart it and run all notebook cells from the repository root or notebook directory.

## Shared interfaces and invariants

| Sections | Reuse and checks |
|---|---|
| 4-6 | `master_df` has 731 chronological rows and 35 columns. Copy it before section-specific transformations. |
| 9 | Preserve the existing standardized temperature/rental clustering, seed, four-cluster labels and centers. The year table is descriptive only. |
| 10-13 | Preserve the historical randomized 511/220 split and its order. Fit predictive transformations on training rows. The forecasting split in Section 7 is chronological and separate. |
| 14-16 | Keep threshold 4,586, the existing feature preparation and both classifier baselines. Balanced accuracy is the primary comparison metric. |
| 5 - 16 | `eda_events` describes counts at 5,000 rentals and normalized temperature 0.50; keep these separate from the classifier threshold. |

## Final verification record

- The final notebook contains 149 cells; all 67 code cells executed in a fresh kernel and saved their outputs. There were zero cell errors.
- The final historical-result cell printed `PASS: historical seasonal, clustering, regression, classification, PCA, and time-series results match.`
- Reproduced values include Winter/Summer means 2,604.13/5,644.30 and difference 3,040.17; Welch t=20.4213 and interval 2,747.42-3,332.92; cluster sizes 169/205/179/178, WCSS 270.484 and silhouettes 0.505/0.430; regression test RMSEs 1,569.03, 1,891.61, 651.19 and 676.98; and both historical classifier confusion matrices.
- Classification probability metrics on the same 220 historical randomized test rows: Logistic Regression ROC-AUC/AP/Brier 0.9680/0.9592/0.0705; GaussianNB 0.8618/0.7960/0.2241. The reliability plot is a descriptive five-bin comparison, not a calibration guarantee.
- Section 19's executive-summary body has exactly 500 whitespace-separated words.
- Windows emitted a selector-loop advisory and Jupyter warned that local TCP kernel traffic was unencrypted; notebook code completed without errors.

## Presentation and review

[ARYA_PRESENTATION_GUIDE.md](ARYA_PRESENTATION_GUIDE.md) provides the confirmed 15-minute flow, speaker notes and 24 professor questions with suggested answers. The unrelated Presentation 2 kernel metadata edit remains preserved. All changes are local for review; the notebook and documentation have not been staged, committed, pushed or submitted.
