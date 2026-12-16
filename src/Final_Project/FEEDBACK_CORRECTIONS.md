# Previous feedback and corrections

All three refers to Sukhchain, Preethi and Arya. Verified entries refer to the executed notebook. The team tracker and supplied feedback guided this review. Original instructor materials and the classroom demonstration were unavailable, so exact demonstration formatting is unverified.

Preethi Vasudevan Nair (9125985) addressed the Workshop C requests for more training/testing comparison and correlation evidence for coefficient consistency. Sections 7 and 8 also address the project rubric. See [rubric checklist](RUBRIC_CHECKLIST.md).

| Source | Issue | Planned correction | Owner | Status | Evidence or remaining check |
|---|---|---|---|---|---|
|Presentation 1|Single collaboration hub|Coordinate edits and reviews in the shared GitHub repository|All three|In Progress|Linked handovers in one repository|
|Presentation 1|Genuine contribution history|Each member authors and reviews their own work|All three|In Progress|Commit history and peer review records|
|Workshop A|Shapiro-Wilk purpose|Explain the normality null and sensitivity to sample size|Preethi|Verified|§6 Winter W 0.9380 and Summer W 0.9632, both p < 0.05. Histograms and Q–Q plots help assess departures and sample-size sensitivity.|
|Workshop A|T-test purpose|Explain the mean comparison and justify Welch’s test|Preethi|Verified|§6 Two-sided Welch comparison, Summer minus Winter +3,040.17 rentals/day, 95% CI [2,747.42, 3,332.92] under independence.|
|Workshop A|Assumptions and interpretation|Discuss dependence, variance and practical significance|Preethi|Verified|§§6–7 Median Levene p = 0.1275, Cohen’s d = 2.125. Lag-1 demand correlation 0.8486 cautions against assuming independent days.|
|Workshop A|Timing|Time the statistics segment and transitions|All three|Pending|Rehearsal log within 15 minutes overall|
|Workshop A|Audience engagement|Practice looking up from the notebook|All three|Pending|Peer observation of eye contact|
|Workshop A|Question readiness|Rotate questions across sections|All three|Pending|Each member explains another section|
|Workshop B|Preserve full-mark clustering|Replicate scaling, initialization and K selection|Sukhchain and Arya|In Progress|Section 9 reproduced sizes and WCSS 270.484. Arya to check profiles and silhouette trade-off independently.|
|Workshop B|Timing and readiness|Rehearse a concise explanation of the K trade-off|All three|Pending|Timed demo and backup visuals|
|Workshop C|Training/testing similarity|Quantify differences alongside comparable plots|Preethi|Verified|§10 Working days 64.97% train and 76.36% test. Same dates and features retained.|
|Workshop C|Instructor-style numerical KS tests|Report two-sample KS comparisons alongside ECDFs|Preethi|Verified|§10 ECDF and KS table. Four of 25 predictor p-values below 0.05 unadjusted. Separate rental outcome p = 0.1844. Ties limit interpretation.|
|Workshop C|Instructor-style categorical Chi-Square tests|Compare split-by-category tables and check expected counts|Preethi|Verified|§10 Eight contingency tables, minimum expected 6.32. Weekday and working-day differences at individual 5% level. Multiple comparisons limit inference.|
|Workshop C|Spearman evidence|Compute training rank correlations with demand|Preethi|Verified|§11 Training-only Pearson and Spearman table for 18 predictors. Temperature and rain rank correlations +0.6118 and −0.1170.|
|Workshop C|SLR and MLR coefficients|Explain units, reference levels and adjusted versus marginal relationships|Preethi|Verified|§§11–12 Verified Pearson r² against SLR R². Temperature change per +0.10 falls from +665 to +96 after adjustment. Full-model CI includes zero.|
|Workshop C|Regression diagnostics|Inspect linearity, spread, normality, temporal dependence, influence and collinearity|Preethi|Verified|§§12–13 Full rank but 15 versus 1 VIFs ≥ 10. Residual plots, unequal variance, 369 consecutive pairs and influence checks qualify inference.|
|Workshop C|Submission matches GitHub|Compare submitted bytes with the final approved version|Arya|Pending|Matching hashes and commit identifier|
|Presentation 2|Preserve classification methods and results|Reproduce training-only threshold, encoding, scaling and both classifiers|Sukhchain and Arya|In Progress|Sections 14–16 reproduced both test matrices and metrics. Arya to review the split and inputs independently.|
|Presentation 2|Comparison quality and rationale|Evaluate both models on identical days and discuss error costs|Sukhchain and Arya|In Progress|Section 16 compares 23 versus 57 errors and an illustrative 18-to-1 break-even ratio. Arya to review the recommendation and limitations.|
