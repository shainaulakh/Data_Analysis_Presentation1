# Group 7 project plan

**Capital Bikeshare: Understanding and Estimating Daily Rental Demand**

Conestoga College · PROG8431 · Due December 17, 2026 at 10 PM Eastern

How can historical weather, calendar and time patterns help us understand, group and predict daily bicycle rental demand to support better operational planning?

Compare Winter and Summer mean rentals. Separately, test whether combined calendar and weather predictors lower held-out RMSE against temperature alone and rainfall alone. Limit random-split claims to historical days. Require chronological evidence for forecasting and avoid causal conclusions.

## Responsibilities

| Owner | Assigned work |
|---|---|
| Sukhchain Singh | Project integration, OOP foundation, shared data preparation, baseline integration and handover |
| Preethi Vasudevan Nair | Statistical testing corrections, regression corrections, dimensionality reduction and time series |
| Arya Vinodbhai Patel | Model review, probabilistic reasoning, final summary, integrated conclusions and final verification |

## Development and handover

1. **Foundation verified.** Audit, dedicated environment and Sections 1–4. Select Python (Group 7 Final Project) and run in order. The notebook passed from the repository root, src and src/Final_Project.
2. **Baseline integrated.** Sukhchain integrated EDA, seasonal tests, Workshop B clustering, the historical split and Workshop C regression in Sections 5–6 and 9–13. The executed models reproduced the published test errors. The training-only temperature correlation was 0.9965 versus 0.9917 across all days. Preserve original notebooks as read-only references.
3. **Classification baseline integrated.** Sukhchain reproduced Presentation 2 on the shared 511/220 split in Sections 14–16. See [Team handover](TEAM_HANDOVER.md) for tested versions and interfaces. Arya’s independent clustering and classifier review and additional probability reasoning remain pending.
4. **Preethi’s technical work verified.** Preethi Vasudevan Nair (student ID 9125985) completed Sections 6, 7, 8, 10, 11, 12 and 13. The cumulative run passed all 61 code cells. See [handover evidence](TEAM_HANDOVER.md) and [feedback corrections](FEEDBACK_CORRECTIONS.md). The working copy still awaits approval for staging and publication.
5. **Pending.** Integrate recommendations, limitations and the 500-word summary. Review both rubrics, verify clean execution, rehearse and compare the submission with the approved GitHub version.

Use the [team repository](https://github.com/shainaulakh/Data_Analysis_Presentation1) as the primary hub. Coordinate a single notebook editor per handover. Each contributor should record their own work and reviews. Check remote changes before editing. Keep both CSVs and earlier submissions unchanged.

## Shared data contract

BikeDataProcessor owns discovery, loading, validation and a one-to-one date join. Each build returns a new chronological master_df with 731 rows and 35 columns. Copy it before section-specific changes. Preserve raw units and verify the normalized temperature scale before conversion. Exclude cnt, casual, registered, IDs and target-derived clusters from predictive inputs. Fit predictive preprocessing on training data only.

## Notebook sequence

1. Project Information
2. Use Case, Research Question and Hypotheses
3. Environment Setup and Reproducibility
4. Shared Data Collection and Preparation
5. Exploratory Data Analysis
6. Statistical Hypothesis Testing
7. Time Series Analysis
8. Dimensionality Reduction and Feature Preparation
9. K-Means Clustering
10. Supervised Learning Preparation
11. Simple Linear Regression
12. Multiple Linear Regression
13. Regression Comparison and Diagnostics
14. Logistic Regression
15. Gaussian Naive Bayes
16. Classification Comparison and Probabilistic Reasoning
17. Integrated Findings and Business Recommendations
18. Limitations and Future Improvements
19. Final 500-Word Use Case Summary
20. References and Final Verification

## Presentation and submission

Plan a 15-minute team presentation with timed transitions, eye contact and individual Q&A preparation. Demonstrate the selected kernel, source units and merge checks. Submit the verified integrated notebook by the deadline after checking its hash against the approved GitHub artifact. Retain evidence of individual contributions and the final submission.

### Pending submission and presentation obligations

- [ ] Submit the final Jupyter notebook as an unzipped `.ipynb` file.
- [ ] Include the [GitHub repository link](https://github.com/shainaulakh/Data_Analysis_Presentation1) with the submission.
- [ ] Confirm the final feedback upload location with the instructor because the instructions refer to the old Workshop C folder.
- [ ] Each team member must complete their individual teammate feedback forms.
- [ ] Complete the required in-class presentation surveys.
- [ ] Present the exact notebook version submitted. Compare its SHA-256 hash with the submitted file before presenting.
