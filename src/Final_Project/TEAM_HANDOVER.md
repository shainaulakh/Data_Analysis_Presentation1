# Group 7 notebook handover

## Current environment and reproduction

The Windows verification used Conda `group7_final`, Python 3.13.18 and **Python (Group 7 Final Project)**. The commands below reproduce the direct Python dependencies. Use them only for a new environment. For an existing kernel, check its executable and Section 3 versions first.

```powershell
conda create -n group7_final python=3.13.18 pip
conda run -n group7_final python -m pip install pandas==3.0.6 numpy==2.5.3 scipy==1.18.1 matplotlib==3.11.2 seaborn==0.13.2 scikit-learn==1.9.1 statsmodels==0.15.0 matplotlib-venn==1.1.2 jinja2==3.1.6 ipython==9.17.1 ipykernel==7.3.0 jupyter==1.1.1 nbformat==5.11.1 nbconvert==7.17.1
conda run -n group7_final python -m pip check
conda run -n group7_final python -m ipykernel install --user --name group7_final --display-name "Python (Group 7 Final Project)"
```

Keep `data/day.csv` and `data/open_meteo_weather.csv` in the repository `data` folder. Select the named kernel, restart it and run all notebook cells from the repository root or notebook directory.

## Shared interfaces and invariants

| Sections | Reuse and checks |
|---|---|
| 4-6 | `master_df` has 731 chronological rows and 35 columns. Copy it before section-specific transformations. |
| 7–8 | Compare rolling forecasts only within `ts_scores`. Compare fixed-origin methods within `month_scores`. Keep `weekly_parts` and `audit_keep` separate from prediction. PCA uses all 22 weather inputs. |
| 9 | Preserve the existing standardized temperature/rental clustering, seed, four-cluster labels and centers. The year table is descriptive only. |
| 10-13 | Preserve the historical randomized 511/220 split and its order. Fit predictive transformations on training rows. The forecasting split in Section 7 is chronological and separate. |
| 14-16 | Keep threshold 4,586, the existing feature preparation and both classifier baselines. Balanced accuracy is the primary comparison metric. |
| 5 - 16 | `eda_events` describes counts at 5,000 rentals and normalized temperature 0.50; keep these separate from the classifier threshold. |

## Final verification record

- Two fresh kernel runs from the repository root and notebook directory passed. The notebook contains 203 cells (86 code and 117 Markdown), 33 saved figures and zero error outputs.
- Section 20 checks data integrity, split separation, historical benchmarks and classification metrics. The guide then uses the computed results without refitting.
- Reproduced values include Winter/Summer means 2,604.13/5,644.30 and difference 3,040.17; Welch t=20.4213 and interval 2,747.42-3,332.92; cluster sizes 169/205/179/178, WCSS 270.484 and silhouettes 0.505/0.430; regression test RMSEs 1,569.03, 1,891.61, 651.19 and 676.98; and both historical classifier confusion matrices.
- Classification probability metrics on the same 220 historical randomized test rows: Logistic Regression ROC-AUC/AP/Brier 0.9680/0.9592/0.0705; GaussianNB 0.8618/0.7960/0.2241. The reliability plot is a descriptive five-bin comparison, not a calibration guarantee.
- Section 19's executive-summary body has exactly 500 whitespace-separated words.
- Windows emitted a selector-loop advisory and Jupyter warned that local TCP kernel traffic was unencrypted; notebook code completed without errors.

## Presentation and review

Use the [Presentation Guide](Group_7_Bike_Sharing_Final_Project.ipynb#presentation-guide) after Section 20. The nine short code cells produce one compact validation output and eight charts. Sukhchain speaks 00:00–04:30, Preethi 04:30–09:00 and Arya 09:00–13:30. Reserve the final 90 seconds. Rehearse with saved outputs, then confirm that the file shown in class matches the submitted notebook.
