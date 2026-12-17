# Previous feedback and corrections

The phrase All three refers to Sukhchain, Preethi and Arya. Verified entries refer to executed notebook evidence. The team tracker and supplied feedback guided this review. Original instructor materials and classroom demonstrations were unavailable, so exact demonstration formatting is unverified.

Preethi Vasudevan Nair (9125985) addressed Workshop C requests for training/testing comparison and correlation evidence for coefficient consistency. Sections 7 and 8 also address project rubric requirements. See [rubric checklist](RUBRIC_CHECKLIST.md).

| Source | Issue | Planned correction | Owner | Status | Evidence or remaining check |
|---|---|---|---|---|---|
| Presentation 1 | Single collaboration hub | Coordinate edits and reviews in the shared GitHub repository. | All three | In Progress | Linked handovers in one repository. |
| Presentation 1 | Genuine contribution history | Each member authors and reviews their own work. | All three | In Progress | Contribution history and peer review records. |
| Workshop A | Shapiro-Wilk purpose | Explain the normality null and sample-size sensitivity. | Preethi | Verified | Section 6 reports Winter W=0.9380 and Summer W=0.9632, both p<0.05; histograms and Q-Q plots show departures. |
| Workshop A | T-test purpose | Explain the mean comparison and justify Welch's test. | Preethi | Verified | Summer minus Winter was 3,040.17 rentals/day; conventional 95% CI [2,747.42, 3,332.92]. |
| Workshop A | Assumptions and interpretation | Discuss dependence, variance and practical significance. | Preethi | Verified | Median Levene p=0.1275, Cohen's d=2.125; lag-1 demand correlation 0.8486 cautions against day independence. |
| Workshop A | Timing | Time the statistics segment and transitions. | All three | Pending | Guide includes timed segments. Confirm actual pacing in a 15-minute rehearsal. |
| Workshop A | Audience engagement | Practice looking up from the notebook. | All three | Pending | Peer observation during rehearsal. |
| Workshop A | Question readiness | Rotate questions across sections. | All three | Pending | Each member explains another section. |
| Workshop B | Preserve full-mark clustering | Replicate scaling, initialization and K selection. | Sukhchain and Arya | Verified | Section 9 preserves features, seed and K-Means; sizes 169/205/179/178, WCSS 270.484, silhouettes 0.505/0.430; year distribution is descriptive. |
| Workshop B | Timing and readiness | Rehearse concise explanation of the K trade-off. | All three | Pending | Timed demo and backup visuals. |
| Workshop C | Training/testing similarity | Quantify differences alongside comparable plots. | Preethi | Verified | Section 10 reports working-day shares 64.97% train and 76.36% test. |
| Workshop C | Numerical KS tests | Report two-sample KS comparisons alongside ECDFs. | Preethi | Verified | Four of 25 predictor p-values below 0.05 unadjusted; ties limit interpretation. |
| Workshop C | Categorical Chi-Square tests | Compare split-by-category tables and expected counts. | Preethi | Verified | Eight tables; minimum expected count 6.32; individual differences are qualified for multiple comparisons. |
| Workshop C | Spearman evidence | Compute training rank correlations with demand. | Preethi | Verified | Section 11 reports both correlations for 18 predictors and a training-only rank matrix with rentals. |
| Workshop C | SLR and MLR coefficients | Explain units, reference levels and adjusted versus marginal relationships. | Preethi | Verified | Temperature change per +0.10 falls from +665 to +96 after adjustment; full-model interval includes zero. |
| Workshop C | Regression diagnostics | Inspect linearity, spread, normality, temporal dependence, influence and collinearity. | Preethi | Verified | Sections 12-13 report VIFs, residual plots, heteroskedasticity, serial pairs and influence checks. |
| Workshop C | Submission matches GitHub | Compare submitted bytes with approved version. | Arya | Pending | Matching hashes and commit identifier. |
| Presentation 2 | Preserve classification methods and results | Retain training-only threshold, encoding, scaling and both classifiers. | Sukhchain and Arya | Verified | Shared 511/220 split, threshold 4,586 and historical confusion matrices are asserted; separate Presentation 2 metadata edit is preserved. |
| Presentation 2 | Comparison quality and rationale | Evaluate both models on identical days and discuss error costs. | Sukhchain and Arya | Verified | Section 16 uses balanced accuracy as primary metric, reports error costs as hypothetical and compares probability scores. |
| Final project | Probability reasoning | Explain priors, conditionals, Bayes, fitted probabilities and probability metrics. | Arya | Verified | Section 16.3 reports empirical events and held-out model diagnostics without threshold tuning. |
| Final project | Hypothesis and executive summary | Evaluate both claims and complete the rubric summary. | Arya | Verified | Section 17 evaluates both claims; Section 19 is exactly 500 whitespace-separated words. |
| Final project | Instructor materials availability | Verify official PDF rubric and classroom feedback requirements. | Arya | Unavailable locally | Local trackers reviewed; original PDFs and demonstration notebooks were not found. |
