# Group 7 notebook handover

**Baseline integrated by Sukhchain.** The fresh run passed all 32 code cells and produced 11 figures. Independent review and final submission are pending.

## Editing and reproduction

Use one notebook editor at a time. Agree on the editor in the team hub, check for local edits and pull the latest main with a fast-forward before editing. After a clean run, share the actual commit and remaining tasks before the next editor starts. Keep original submissions and datasets unchanged.

Tested on Windows with Conda `group7_final`, Python 3.13.18 and kernel **Python (Group 7 Final Project)**. On a new machine with Conda, run these commands once. If the environment already exists, check its versions first.

```powershell
conda create -n group7_final python=3.13.18 pip
conda run -n group7_final python -m pip install pandas==3.0.6 numpy==2.5.3 scipy==1.18.1 matplotlib==3.11.2 seaborn==0.13.2 scikit-learn==1.9.1 statsmodels==0.15.0 matplotlib-venn==1.1.2 Jinja2==3.1.6 IPython==9.17.1 ipykernel==7.3.0 jupyter==1.1.1 nbformat==5.11.1 nbconvert==7.17.1
conda run -n group7_final python -m pip check
conda run -n group7_final python -m ipykernel install --user --name group7_final --display-name "Python (Group 7 Final Project)"
```

Select this kernel in the final notebook, restart and run all cells from the repository or notebook directory.

## Interfaces

| Sections | Reuse and checks |
|---|---|
| 4–6 | Start from `master_df.copy()` (731 × 35, sorted by `date`). Keep `cnt` as the outcome. Reuse `eda_iqr`, `winter`, `summer` and `season_checks`. |
| 9 | Inspect `cluster_scores`, `cluster_centers` and `cluster_counts`. Never use `cluster_df` labels for supervised prediction. |
| 10–13 | Preserve `train_idx` and `test_idx` order (511/220, seed 42). Use `reg_train`, `reg_test`, `reg_models`, `reg_kept` and `reg_scores`. Fit preprocessing on training rows only. Use a separate chronological evaluation for forecasting. |
| 14–16 | `classification_view` excludes identifiers, date and rental fields. Training correlations reduce 30 inputs to 23. `X_train_scaled` and `X_test_scaled` have 41 columns. `y_train` and `y_test` use `cnt >= rental_count_threshold` (training median 4,586). Inspect `nb_priors`, `class_scores`, `class_matrices` and `break_even_ratio`. |
| 5 → 16 | `eda_events` counts A (`cnt > 5000`) 286, B (`temp > 0.50`) 364, Both 208 and Neither 289. Use these normalized-temperature events instead of the older Celsius counts. Keep them separate from classifier labels. |

## Preethi’s verified contribution

**Preethi Vasudevan Nair · student ID 9125985 · Group 7**
The local review copy builds on Sukhchain’s baseline `b28d253aaf93fe758f72201aa965f9283bfd0957`. It awaits approval for staging, commit and push. Its notebook SHA-256 is `76d635e24799ba46be20de0a60323e40d968ac404c89f7b446a6dcfcbfd1219d`. Git filtering may normalize CRLF to LF. Verify the staged notebook bytes after approval, then recalculate after further edits and compare the approved submission separately.

| Section | Result and limitation | Preserve |
|---|---|---|
| 6 | Summer averaged 3,040.17 more rentals/day. Welch 95% CI 2,747.42–3,332.92 and Cohen’s d 2.125. Dependence may narrow the conventional interval. | `season_welch`, `season_ci`, `season_cohens_d` |
| 7 | Trends and autocorrelation plus three rolling one-day baselines. Yesterday had lowest MAE 829.94 and the seven-day mean lowest RMSE 1,213.88. One historical period with daily updates. | `ts_train`, `ts_test`, `ts_scores` use chronological dates, separate from Section 10. |
| 8 | Standardized training weather data reduced from 22 columns to 10. The 96.21% retained variance concerns weather, not demand accuracy. | `pca_train_idx`, `pca_test_idx` match Section 10 in order. Keep PCA separate from fitted models. |
| 10 | KS and Chi-Square comparisons show differences in four numerical and two categorical predictors at unadjusted 5%. Ties, multiple tests and temporal dependence limit interpretation. | `split_df`, `classification_view`, `reg_terms`, ordered indices and training-only transformations. |
| 11 | Pearson and Spearman signs agree with both simple slopes. Training r² matches R². Association alone cannot establish stability. | `slr_corr`, `slr_models`, `reg_temp`, `reg_rain` |
| 12 | Compared marginal and adjusted slopes, intervals and VIFs. Dew point and temperature correlate at 0.9276. Both matrices have full rank. Selection adds uncertainty. | `reg_full`, `reg_reduced`, `reg_removed`, `mlr_fits`, `mlr_designs`, `mlr_vif` |
| 13 | Full and reduced test RMSE 651.19 and 676.98 beat both simple models. Uneven spread, tail departures, influential days and residual lag-1 correlations near 0.44 across 369 pairs limit conventional inference. | `reg_scores`, `diag_stats`, `diag_summary`. Keep historical RMSE separate from forecasting. |

### Cumulative verification

- Fresh `group7_final` kernel using the project `.venv` on Python 3.13.15. All 61 code cells passed with no notebook warnings or errors. Windows selector and unencrypted local kernel transport warnings appeared at startup. All 20 embedded figures matched the fresh run byte for byte.
- Saved notebook reopened and validated. Protected baseline sections 1–5, 9 and 14–20 retain their original outputs and execution counts, including the Section 3 Python 3.13.18 record. Counts reflect separate runs. Fresh output differences were version, timestamps and signed zero. No verification cells were saved.
- Rebuilt master table 731 × 35. Training and testing membership and order matched the original 511/220 split and PCA indices. Coefficients and predictions for all four regressions matched exactly within the kernel. Maximum difference from separate execution was 6.90 × 10⁻⁹, within tolerance. Regression and classification metrics matched, including 23 and 57 classifier test errors. Original CSVs and previous notebooks are unchanged.

## Remaining ownership

- **Arya** — After the editor handover, update the stale Section 1 progress sentence about Sections 7 and 8. Refresh execution counts and environment output during final integration. Preserve the shared interfaces listed above.
- **Arya** — Independent review of clustering and both classifiers. Section 16 conditional probability, Bayes’ theorem and interpretation. Sections 17–20 integrated findings, limitations, final 500-word summary, references and final verification.
- **All three** — Review the two rubrics separately, rehearse for 15 minutes and complete the pending submission checklist in [PROJECT_PLAN.md](PROJECT_PLAN.md).
