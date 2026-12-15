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

## Pending ownership

- **Preethi** — Section 6 assumptions, dependence, confidence intervals and effect sizes. Sections 7–8 time series and dimensionality reduction. Section 10 numerical KS and categorical Chi-Square checks. Sections 11–13 Spearman evidence, coefficient comparisons, multicollinearity and residual diagnostics.
- **Arya** — Independent review of clustering and both classifiers. Section 16 conditional probability, Bayes’ theorem and interpretation. Sections 17–20 integrated findings, limitations, final 500-word summary, references and final verification.
- **All three** — Review the two rubrics separately, rehearse for 15 minutes and complete the pending submission checklist in [PROJECT_PLAN.md](PROJECT_PLAN.md).
