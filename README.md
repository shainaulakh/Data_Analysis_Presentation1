
# Capital Bikeshare Demand Analysis and Prediction

## PROG8431 – Data Analysis, Mathematics, Modeling and Algorithms

**Conestoga College | Group 7**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
## Final notebook

[Open the integrated notebook](src/Final_Project/Group_7_Bike_Sharing_Final_Project.ipynb) · [Presentation Guide](src/Final_Project/Group_7_Bike_Sharing_Final_Project.ipynb#presentation-guide) · [Reproduction notes](src/Final_Project/TEAM_HANDOVER.md)

The notebook contains the full analysis in Sections 1–20 and a timed guide with saved charts immediately afterward. If the viewer ignores the fragment link, use the notebook contents or search for “Presentation Guide”. The guide reserves 4:30 per speaker and 1:30 for transitions and timing adjustments.

---

## Team Members

| Name | Student ID |
|---|---|
| Sukhchain Singh | 9111541 |
| Preethi Vasudevan Nair | 9125985 |
| Arya Vinodbhai Patel | 9084843 |

---

## Table of Contents

- [Final notebook](#final-notebook)
- [Project Overview](#project-overview)
- [Research Questions](#research-questions)
- [Datasets](#datasets)
- [Repository Structure](#repository-structure)
- [Technologies Used](#technologies-used)
- [Installation and Setup](#installation-and-setup)
- [Data Preparation](#data-preparation)
- [Part A – Statistical Analysis](#part-a--statistical-analysis)
- [Part B – K-Means Clustering](#part-b--k-means-clustering)
- [Part C – Regression Analysis](#part-c--regression-analysis)
- [Presentation 2 – Binary Classification](#presentation-2--binary-classification)
- [Practical Business Insights](#practical-business-insights)
- [Project Limitations](#project-limitations)
- [Future Improvements](#future-improvements)
- [Troubleshooting](#troubleshooting)
- [Final Conclusion](#final-conclusion)
- [References](#references)

---

## Project Overview

This project analyzes daily Capital Bikeshare rental demand in Washington, D.C., using statistical analysis, unsupervised learning and supervised machine learning techniques.

The main objective is to understand how temperature, season, weather conditions and calendar variables are associated with daily bike rental demand.

The final notebook integrates these four earlier assignments with chronological forecasting, weather feature screening, PCA, model diagnostics and probability analysis.

| Component | Methodology | Objective |
|---|---|---|
| Presentation 1 – Statistical Analysis | Descriptive and inferential statistics | Understand rental distributions and seasonal differences |
| Workshop B | K-Means Clustering | Identify groups of days with similar rental characteristics |
| Workshop C | Linear Regression | Predict the total number of daily rentals |
| Presentation 2 | Binary Classification | Classify daily rental demand as high or low |

The regression and classification components combine the original bike-sharing dataset with additional historical weather information from Open-Meteo.

Each record represents one day of bike-sharing activity rather than an individual bicycle or customer.

---

## Research Questions

### Overall Research Question

How can historical weather, calendar and time patterns help us understand, group and predict daily bicycle rental demand to support better operational planning?

### Statistical Analysis

How do Winter and Summer differ in their daily rental distributions, variability and average rental demand?

### K-Means Clustering

Can K-Means clustering identify meaningful groups of daily bike rental demand based on temperature and total rentals, and what can these groups tell us about seasonal rental patterns?

### Regression Analysis

How accurately can daily bike rentals be predicted using weather and calendar variables, and does combining multiple predictors improve performance compared with individual predictors?

### Binary Classification

How accurately can weather and calendar variables classify daily Capital Bikeshare rental demand as high or low, and which model performs better: Logistic Regression or Gaussian Naïve Bayes?

---

## Datasets

### 1. Capital Bikeshare Dataset

The original dataset is obtained from the UCI Machine Learning Repository.

- Dataset: Bike Sharing Dataset
- File: `day.csv`
- Total records: 731
- Original columns: 16
- Time period: January 2011 to December 2012
- Location: Washington, D.C., United States

Dataset source:

https://doi.org/10.24432/C5W894

### Important Dataset Variables

| Variable | Description |
|---|---|
| `instant` | Record identifier |
| `dteday` | Date |
| `season` | Season category |
| `yr` | Year indicator |
| `mnth` | Month |
| `holiday` | Holiday indicator |
| `weekday` | Day of the week |
| `workingday` | Working-day indicator |
| `weathersit` | Weather condition category |
| `temp` | Normalized temperature |
| `atemp` | Normalized apparent temperature |
| `hum` | Normalized humidity |
| `windspeed` | Normalized wind speed |
| `casual` | Number of casual users |
| `registered` | Number of registered users |
| `cnt` | Total daily bike rentals |

### 2. Open-Meteo Weather Dataset

Additional historical weather variables are obtained from Open-Meteo.

- File: `open_meteo_weather.csv`
- Total records: 731
- Original columns: 20
- Time period: 2011–2012

Weather source:

https://open-meteo.com/en/docs/historical-weather-api

Additional weather variables include:

- Rainfall
- Snowfall
- Precipitation hours
- Sunshine duration
- Daylight duration
- Solar radiation
- Wind gusts
- Atmospheric pressure
- Cloud cover
- Minimum and maximum temperature
- Relative humidity
- Dew point

### Dataset Integration

Both datasets are merged using their date columns.

| Description | Value |
|---|---:|
| Bike-sharing records | 731 |
| Weather records | 731 |
| Successfully matched records | 731 |
| Columns after integration | 35 |
| Missing values | 0 |
| Duplicate records | 0 |
| Duplicate dates | 0 |

All original daily rental records are retained after integration.

---

## Repository Structure

```text
Data_Analysis_Presentation1/
│
├── data/
│   ├── day.csv
│   └── open_meteo_weather.csv
│
├── src/
│   ├── Final_Project/
│   │   └── Group_7_Bike_Sharing_Final_Project.ipynb
│   ├── Group_7_Bike_Sharing_Presentation.ipynb
│   │
│   ├── Workshop_B_KMeans/
│   │   └── Group_7_Workshop_B_KMeans.ipynb
│   │
│   ├── Workshop_C/
│   │   └── Group_7_Bike_Sharing_Workshop_C.ipynb
│   │
│   └── Presentation2/
│       └── Group_7_Bike_Sharing_Classification.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

### Notebook Links

| Notebook | Description |
|---|---|
| [Final notebook](src/Final_Project/Group_7_Bike_Sharing_Final_Project.ipynb) | Full analysis and presentation guide |
| [Presentation 1](src/Group_7_Bike_Sharing_Presentation.ipynb) | Statistical analysis and seasonal comparison |
| [Workshop B](src/Workshop_B_KMeans/Group_7_Workshop_B_KMeans.ipynb) | K-Means clustering |
| [Workshop C](src/Workshop_C/Group_7_Bike_Sharing_Workshop_C.ipynb) | Simple and multiple linear regression |
| [Presentation 2](src/Presentation2/Group_7_Bike_Sharing_Classification.ipynb) | Logistic Regression and Gaussian Naïve Bayes |

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Code execution, documentation and analysis |
| Visual Studio Code | Development environment |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical and mathematical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Matplotlib-Venn | Venn diagrams |
| SciPy | Statistical hypothesis testing |
| Scikit-learn | Machine learning and preprocessing |
| Statsmodels | Regression and statistical modeling |
| IPython | Interactive notebook execution |
| Git | Version control |
| GitHub | Repository hosting and collaboration |

---

## Installation and Setup

### Prerequisites

Ensure the following software is installed:

- Conda with Python 3.13 available
- Git
- Visual Studio Code
- Python extension for Visual Studio Code
- Jupyter extension for Visual Studio Code

Alternatively, Jupyter Notebook or JupyterLab can be used.

### Step 1 – Clone the Repository

```bash
git clone https://github.com/shainaulakh/Data_Analysis_Presentation1.git
```

### Step 2 – Navigate to the Project Directory

```bash
cd Data_Analysis_Presentation1
```

### Step 3 – Open the Project in VS Code

```bash
code .
```

### Step 4 – Select the project environment

Use the [tested Conda setup](src/Final_Project/TEAM_HANDOVER.md#current-environment-and-reproduction) to create `group7_final` if needed. The final verification used Python 3.13.18. The root requirements file records a broader historical environment.

### Step 5 – Run or present

Open the [final notebook](src/Final_Project/Group_7_Bike_Sharing_Final_Project.ipynb) and select **Python (Group 7 Final Project)**. Restart and run all cells from the repository root or notebook directory to reproduce the analysis. For class, navigate directly to the saved guide after Section 20. The four earlier notebooks remain independent references.

---

## Data Preparation

Before implementing statistical and machine learning techniques, data quality and consistency are verified.

The main preparation activities include:

- Loading CSV datasets.
- Checking missing values.
- Checking duplicate records and dates.
- Verifying numerical ranges.
- Verifying valid season categories.
- Checking relationships between total, casual and registered rentals.
- Converting date columns to datetime format.
- Creating readable season labels where appropriate.
- Integrating additional weather information.
- Selecting relevant predictors.
- Removing variables that may cause data leakage.
- Encoding categorical features.
- Scaling numerical features.

All 731 daily records are retained.

The integrated notebook keeps normalized temperature and fractional humidity. The earlier Celsius conversion is unverified for daily averages.

The clustering notebook retains temperature on its original normalized scale before standardization.

A normalized temperature value such as 0.685 is not a temperature measurement in Celsius.

---

## Part A – Statistical Analysis

Statistical analysis is performed to understand rental distributions, seasonal differences, variability and relationships between temperature and daily bike rentals.

### A.1 Descriptive Statistics

The following statistical measures are calculated:

- Mean
- Median
- Mode
- Sample variance
- Sample standard deviation
- Minimum
- Maximum
- Quartiles

Overall rental statistics:

| Statistic | Value |
|---|---:|
| Total records | 731 |
| Mean daily rentals | 4,504.35 |
| Median daily rentals | 4,548 |
| Sample standard deviation | 1,937.21 |
| Minimum daily rentals | 22 |
| Maximum daily rentals | 8,714 |

The descriptive analysis provides an initial understanding of rental demand and variability.

### A.2 Normality Analysis

The distribution of daily bike rental counts is examined using:

- Histograms
- QQ-plots
- Shapiro-Wilk test

The Shapiro-Wilk test is used to assess whether the data follows a normal distribution.

The overall p-value is below 0.05, providing evidence that daily rental counts depart from normality.

Winter and Summer rental distributions also show evidence of non-normality.

### A.3 F-Test

The traditional F-test is used to compare the variance of daily rental demand during Winter and Summer.

| Measure | Result |
|---|---:|
| F-statistic | Approximately 1.09 |
| P-value | Approximately 0.572 |

The p-value is greater than 0.05.

Therefore, there is insufficient evidence to conclude that Winter and Summer rental variances are different.

However, failing to reject the null hypothesis does not prove that the population variances are equal.

The result should also be interpreted cautiously because the normality assumption is not fully satisfied.

### A.4 Levene's Test

Levene's test is used as an additional method for comparing variances because it is less sensitive to departures from normality.

| Measure | Result |
|---|---:|
| Test statistic | 2.3327 |
| P-value | 0.127543 |

The result does not provide sufficient evidence that Winter and Summer have different population variances.

### A.5 Welch's T-Test

Welch's t-test is used to compare average bike rental demand between Winter and Summer without requiring equal population variances.

| Measure | Result |
|---|---:|
| Winter mean rentals | Approximately 2,604 |
| Summer mean rentals | Approximately 5,644 |
| Observed mean difference | Approximately 3,040 |
| T-statistic | Approximately 20.42 |
| P-value | Approximately 1.828 × 10⁻⁶² |

The p-value is considerably below 0.05.

The results provide evidence of a difference between Winter and Summer average rental demand under the test assumptions.

Summer records show substantially higher observed rental demand.

Daily observations may have temporal dependencies, which can affect statistical inference.

### A.6 Z-Score Analysis

Z-scores identify observations that are unusually far from the overall mean.

Formula:

```text
Z-score = (Observed Value - Mean) / Sample Standard Deviation
```

Results:

| Description | Value |
|---|---:|
| Days with absolute Z-score greater than 2 | 10 |
| Unusually low rental days | 7 |
| Unusually high rental days | 3 |

These observations are retained because an unusual value does not necessarily represent a data quality issue.

### A.7 Statistical Visualizations

The following visualizations are included:

- Temperature versus rental demand scatterplot.
- Distribution of daily rental counts.
- Seasonal rental demand boxplots.
- Average rental demand by season.
- Winter and Summer histograms.
- QQ-plot.
- The final Venn diagram uses normalized temperature above 0.50 and more than 5,000 rentals. Of 364 days above the temperature cutoff, 208 exceeded 5,000 rentals.

### Statistical Analysis Conclusion

The statistical results demonstrate an association between seasonal conditions and bicycle rental demand.

Summer has substantially higher observed average daily rentals than Winter.

However, demand is influenced by multiple factors, and these statistical relationships do not establish causation.

---

## Part B – K-Means Clustering

K-Means clustering is implemented to identify groups of daily observations with similar temperature and rental demand characteristics.

K-Means is an unsupervised machine learning algorithm that groups observations based on their similarity without requiring predefined class labels.

### B.1 Selected Features

The following numerical features are used for clustering:

1. Normalized temperature (`temp`)
2. Total daily rental count (`cnt`)

Other variables, including season, humidity and working-day status, are used after clustering to interpret the identified groups.

### B.2 Outlier Analysis

Outlier analysis is performed using:

- Boxplots
- Interquartile Range (IQR)
- Lower and upper outlier boundaries

Formula:

```text
IQR = Q3 - Q1

Lower Boundary = Q1 - 1.5 × IQR

Upper Boundary = Q3 + 1.5 × IQR
```

No observations are flagged by the IQR rule for the two selected clustering features.

Therefore, all 731 observations are retained.

This does not prove that unusual observations are absent.

### B.3 Feature Scaling

Two scaling techniques are examined:

- Min-Max Normalization
- Z-Score Standardization

Min-Max formula:

```text
Scaled Value = (Value - Minimum) / (Maximum - Minimum)
```

Z-Score formula:

```text
Z-score = (Value - Feature Mean) / Feature Standard Deviation
```

Z-Score Standardization is selected for the final clustering model.

Rental counts are measured in thousands, while normalized temperature values are below one.

Standardization reduces the effect of different measurement scales on distance calculations.

### B.4 K-Means Implementation

K-Means models with different numbers of clusters are evaluated.

The model configuration is:

```python
KMeans(
    n_clusters=k,
    max_iter=10,
    n_init=10,
    random_state=123
)
```

Models are evaluated for K values from 1 to 7.

### B.5 Selecting the Number of Clusters

The following methods are used:

- Within-Cluster Sum of Squares (WCSS)
- Elbow method
- Silhouette score
- Cluster visualization
- Cluster sizes
- Cluster centers
- Between-Cluster Sum of Squares (BCSS)
- Total Sum of Squares (TSS)

Selected silhouette results:

| Number of Clusters | Silhouette Score |
|---|---:|
| K = 2 | 0.5048 |
| K = 4 | 0.4297 |

Although K = 2 has the highest tested silhouette score, K = 4 is selected because it provides more detailed and meaningful groups for interpreting rental demand.

This represents a trade-off between cluster separation and interpretability.

For the final four-cluster model:

| Metric | Result |
|---|---:|
| Selected K | 4 |
| WCSS | Approximately 270.484 |
| BCSS as a percentage of TSS | Approximately 81.47% |

The BCSS percentage represents variation in the standardized feature space and should not be interpreted as classification accuracy.

### B.6 Final Cluster Results

| Cluster | Descriptive Name | Days | Dataset Share | Mean Normalized Temperature | Mean Daily Rentals |
|---|---|---:|---:|---:|---:|
| 0 | Warm Days, Moderate Demand | 169 | 23.12% | 0.685 | 4,522 |
| 1 | Cool Days, Moderate Demand | 205 | 28.04% | 0.407 | 4,470 |
| 2 | Warm Days, High Demand | 179 | 24.49% | 0.634 | 7,040 |
| 3 | Cold Days, Low Demand | 178 | 24.35% | 0.279 | 1,978 |

Cluster numbers are identifiers rather than rankings.

The cluster centers are converted back to their original feature scales for interpretation.

Temperature values remain on their normalized scale.

### B.7 Humidity and Working-Day Comparison

| Cluster | Average Humidity | Working-Day Percentage |
|---|---:|---:|
| 0 | 67.3% | 71.6% |
| 1 | 62.1% | 70.7% |
| 2 | 61.3% | 69.3% |
| 3 | 60.8% | 61.8% |

The working-day percentage represents the proportion of working days within each cluster, not the proportion of customers who commute.

### B.8 Seasonal Composition

| Cluster | Winter | Spring | Summer | Fall |
|---|---:|---:|---:|---:|
| 0 | 0.00% | 31.36% | 60.36% | 8.28% |
| 1 | 22.44% | 24.39% | 1.95% | 51.22% |
| 2 | 3.35% | 32.40% | 45.81% | 18.44% |
| 3 | 72.47% | 12.92% | 0.00% | 14.61% |

Percentages represent seasonal composition within each cluster.

Cluster 3 mainly contains cold Winter days with low rental demand.

Cluster 2 contains warm days with the highest average rental demand.

### B.9 Clustering Insights

- Warm days generally show higher rental demand than cold days.
- The highest-demand cluster averages approximately 7,040 rentals per day.
- Cold days show considerably lower average rental demand.
- Temperature alone does not fully explain rental demand.
- Humidity, season and working-day characteristics provide additional information for interpreting the clusters.

### B.10 Clustering Limitations

- Only temperature and rental counts are used to create the clusters.
- Cluster results depend on scaling and initialization.
- K = 4 is selected partly for descriptive interpretability.
- Rental demand differences are partly expected because rental count is itself a clustering feature.
- The clustering model does not directly predict future rental demand.

### Clustering Conclusion

The K-Means model identifies four interpretable categories of rental days.

The clusters provide additional insights into the relationship between temperature, seasonal conditions and observed bike rental demand.

---

## Part C – Regression Analysis

Workshop C investigates how weather and calendar variables can predict the total number of daily bike rentals.

Both simple and multiple linear regression techniques are implemented.

### C.1 Dataset Integration

The original Capital Bikeshare dataset is merged with the Open-Meteo weather dataset by date.

All 731 daily records are successfully matched.

A total of 25 predictors are retained for the full regression model.

Rental count components, including casual and registered rentals, are excluded from the input features to prevent data leakage.

### C.2 Training and Testing Split

| Dataset | Number of Records |
|---|---:|
| Training | 511 |
| Testing | 220 |
| Total | 731 |

All regression models use the same data split.

### C.3 Simple Linear Regression

Two simple linear regression models are implemented.

#### Model 1 – Temperature

The first model uses temperature to predict total daily bike rentals.

#### Model 2 – Rainfall

The second model uses rainfall to predict total daily bike rentals.

These models establish individual predictor baselines for comparison with multiple linear regression.

### C.4 Multiple Linear Regression

Two multiple regression models are evaluated:

- Full model containing 25 predictors.
- Reduced model containing 10 predictors.

Backward elimination is performed using the training data to identify a smaller set of predictors.

### C.5 Regression Evaluation Metrics

The models are evaluated using:

- R-squared (R²)
- Adjusted R-squared
- Root Mean Squared Error (RMSE)
- Training and testing prediction errors

R-squared measures the proportion of variation explained by the regression model.

Adjusted R-squared accounts for the number of predictors.

RMSE measures prediction error in rentals per day.

Lower RMSE indicates better prediction performance.

### C.6 Regression Model Comparison

| Model | Training R² | Adjusted R² | Training RMSE | Testing RMSE |
|---|---:|---:|---:|---:|
| Temperature Only | 0.3980 | 0.3968 | 1,480.05 | 1,569.03 |
| Rainfall Only | 0.0487 | 0.0468 | 1,860.56 | 1,891.61 |
| Full Model – 25 Predictors | 0.8791 | 0.8662 | 663.40 | **651.19** |
| Reduced Model – 10 Predictors | 0.8735 | 0.8664 | 678.56 | 676.98 |

### C.7 Regression Findings

- Temperature alone provides better predictions than rainfall alone.
- Multiple regression substantially improves prediction performance.
- The full regression model achieves the lowest testing RMSE of 651.19 rentals.
- The full model reduces testing RMSE by approximately 58.5% compared with the temperature-only model.
- The reduced model achieves comparable performance using fewer predictors.
- Removing 15 predictors increases testing RMSE by only 25.79 rentals per day.

### Regression Conclusion

Combining weather and calendar variables provides better rental demand predictions than using individual predictors.

The full multiple regression model achieves the lowest testing prediction error.

The reduced model provides a useful alternative when model simplicity and interpretability are important.

---

## Presentation 2 – Binary Classification

[Open the completed classification notebook](src/Presentation2/Group_7_Bike_Sharing_Classification.ipynb)

Presentation 2 extends the previous regression analysis by converting daily rental demand into a binary classification problem.

Two supervised machine learning classifiers are implemented:

1. Logistic Regression
2. Gaussian Naïve Bayes

### D.1 Project Objective

The objective is to classify daily rental demand as high or low using weather and calendar variables.

Both classifiers are trained and evaluated using the same datasets to provide a fair comparison.

### D.2 Classification Dataset Summary

| Description | Value |
|---|---:|
| Total records | 731 |
| Merged dataset columns | 35 |
| Initial candidate predictors | 30 |
| Removed redundant predictors | 7 |
| Selected predictors | 23 |
| Final prepared features | 41 |
| Training records | 511 |
| Testing records | 220 |
| Training/testing ratio | 70:30 |
| Random state | 42 |
| Classification threshold | 4,586 rentals |

### D.3 Feature Selection

The following columns are excluded from the input features:

```python
excluded_columns = [
    "instant",
    "dteday",
    "casual",
    "registered",
    "cnt"
]
```

The record identifier and raw date are excluded because they are not used directly as classification predictors.

Casual, registered and total rental counts are excluded to prevent data leakage.

The total rental count is retained separately for creating the binary dependent variable.

### D.4 Binary Target Creation

The median rental count of the training dataset is used to create the binary target variable.

The classification threshold is 4,586 rentals.

| Class | Demand Category | Definition |
|---|---|---|
| 0 | Low Demand | Below 4,586 rentals |
| 1 | High Demand | At least 4,586 rentals |

The binary target is created using:

```python
y_train = (cnt_train >= demand_threshold).astype(int)
y_test = (cnt_test >= demand_threshold).astype(int)
```

The threshold is calculated using the training data only to prevent information leakage from the testing dataset.

### D.5 Class Distribution

| Demand Category | Training Count | Training Share | Testing Count | Testing Share |
|---|---:|---:|---:|---:|
| Low Demand (0) | 255 | 49.90% | 120 | 54.55% |
| High Demand (1) | 256 | 50.10% | 100 | 45.45% |
| Total | 511 | 100% | 220 | 100% |

The datasets have reasonably balanced class distributions.

No oversampling or undersampling technique is applied.

### D.6 Training and Testing Dataset Comparison

Training and testing datasets are compared using:

- Class proportions
- Mean
- Median
- Standard deviation
- Numerical feature distributions
- Categorical feature distributions
- Standardized Mean Difference (SMD)

All numerical features have SMD values below 0.2.

The results suggest relatively small differences in numerical feature means between the training and testing datasets.

### D.7 Correlation Analysis

Correlation analysis is performed using training data to identify highly correlated numerical predictors.

The following redundant features are removed:

- `atemp`
- `temperature_2m_max`
- `temperature_2m_min`
- `dew_point_2m_mean`
- `pressure_msl_max`
- `pressure_msl_min`
- `wind_speed_10m_max`

After feature selection, 23 predictors remain.

Removing redundant features helps reduce multicollinearity and improves model interpretability.

### D.8 Categorical Encoding

One-Hot Encoding is applied to:

- Season
- Month
- Weekday
- Weather condition

Existing binary variables are retained without additional encoding.

The encoder is fitted using training data and then applied to the testing dataset.

The number of features increases from 23 to 41 after encoding.

### D.9 Feature Scaling

StandardScaler is applied to numerical predictors.

Formula:

```text
Standardized Value = (Value - Training Mean) / Training Standard Deviation
```

The scaler is fitted using the training dataset.

The same scaler is applied to the testing dataset.

Both classifiers use the same 41 prepared features.

---

### D.10 Model 1 – Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for binary classification.

It estimates the probability that an observation belongs to a particular class.

The model configuration is:

```python
logistic_model = LogisticRegression(
    max_iter=1000,
    random_state=42
)
```

The model uses default L2 regularization to help control large coefficient values and reduce the risk of overfitting.

The following activities are performed:

- Model training.
- Training and testing predictions.
- Confusion matrix generation.
- Accuracy calculation.
- Balanced Accuracy calculation.
- F1-score calculation.
- Performance visualization.
- Regression coefficient analysis.
- Assumptions and limitations analysis.

#### Logistic Regression Coefficient Analysis

The model coefficients are examined to understand associations between the input predictors and the predicted probability of high rental demand.

Important predictors include:

| Feature | Coefficient |
|---|---:|
| Year (`yr`) | 3.9476 |
| Season 4 | 2.6958 |
| Month 9 | 1.5317 |
| Daylight Duration | 1.2516 |
| Temperature | 1.2479 |
| Month 7 | -1.0498 |
| Maximum Wind Gusts | -1.0139 |
| Month 10 | 0.9647 |
| Month 12 | 0.9536 |
| Rainfall | -0.6874 |

Positive coefficients are associated with higher predicted log-odds of high demand, while negative coefficients are associated with lower predicted log-odds, holding other predictors constant.

Coefficient values depend on feature scaling and categorical encoding.

These associations do not establish causal relationships.

---

### D.11 Model 2 – Gaussian Naïve Bayes

Gaussian Naïve Bayes is a probabilistic classification algorithm based on Bayes' theorem.

It assumes that numerical features approximately follow Gaussian distributions within each class and that features are conditionally independent given the target class.

The model configuration is:

```python
nb_model = GaussianNB()
```

The following activities are performed:

- Verification of input features.
- Class-conditional feature distribution analysis.
- Skewness and variance analysis.
- Conditional independence analysis.
- Binary feature analysis.
- Model training.
- Class prior probability analysis.
- Training and testing predictions.
- Confusion matrix generation.
- Evaluation metric calculation.
- Performance and limitations analysis.

#### Class Prior Probabilities

| Demand Category | Training Records | Learned Prior Probability |
|---|---:|---:|
| Low Demand (0) | 255 | 0.499 |
| High Demand (1) | 256 | 0.501 |

Both classes have approximately equal prior probabilities.

#### Gaussian Naïve Bayes Assumptions

Some predictors do not fully satisfy Gaussian and conditional independence assumptions.

For example:

- Rainfall and snowfall distributions can be skewed.
- One-hot encoded features contain binary values.
- Weather variables may remain correlated.
- Related calendar indicators may not be conditionally independent.

The model is retained to provide a consistent comparison with Logistic Regression.

Its predicted probabilities are not independently verified for calibration.

---

### D.12 Classification Evaluation Metrics

Both classifiers are evaluated using the following metrics.

| Metric | Description |
|---|---|
| Accuracy | Percentage of all predictions classified correctly |
| Balanced Accuracy | Average recall of the two demand classes |
| F1-score | Harmonic mean of precision and recall |
| Precision | Percentage of predicted high-demand days that are actually high demand |
| Recall | Percentage of actual high-demand days correctly identified |
| Specificity | Percentage of actual low-demand days correctly identified |

High demand, class 1, is treated as the positive class.

Evaluation formulas:

```text
Accuracy = (TP + TN) / (TP + TN + FP + FN)

Precision = TP / (TP + FP)

Recall = TP / (TP + FN)

Specificity = TN / (TN + FP)

Balanced Accuracy = (Recall + Specificity) / 2

F1-score = 2 × Precision × Recall / (Precision + Recall)
```

### D.13 Training Performance Comparison

| Evaluation Metric | Logistic Regression | Gaussian Naïve Bayes |
|---|---:|---:|
| Accuracy | **91.00%** | 72.60% |
| Balanced Accuracy | **90.99%** | 72.57% |
| F1-score | **91.29%** | 76.74% |
| Correct Predictions | **465** | 371 |
| Total Errors | **46** | 140 |

Logistic Regression achieves higher performance across all three main training evaluation metrics.

### D.14 Testing Performance Comparison

| Evaluation Metric | Logistic Regression | Gaussian Naïve Bayes |
|---|---:|---:|
| Accuracy | **89.55%** | 74.09% |
| Balanced Accuracy | **89.58%** | 75.58% |
| F1-score | **88.67%** | 76.35% |
| Precision | **87.38%** | 65.25% |
| Recall | 90.00% | **92.00%** |
| Specificity | **89.17%** | 59.17% |
| Correct Predictions | **197** | 163 |
| Total Errors | **23** | 57 |
| Error Rate | **10.45%** | 25.91% |

Logistic Regression achieves better overall testing performance.

Gaussian Naïve Bayes achieves slightly higher recall for actual high-demand days.

### D.15 Confusion Matrix Comparison

A confusion matrix compares actual demand categories with predicted demand categories.

The class order is 0 followed by 1.

| Classifier | Dataset | TN | FP | FN | TP |
|---|---|---:|---:|---:|---:|
| Logistic Regression | Training | 224 | 31 | 15 | 241 |
| Logistic Regression | Testing | 107 | 13 | 10 | 90 |
| Gaussian Naïve Bayes | Training | 140 | 115 | 25 | 231 |
| Gaussian Naïve Bayes | Testing | 71 | 49 | 8 | 92 |

Where:

- TN: True Negative – Low demand correctly predicted as low.
- FP: False Positive – Low demand incorrectly predicted as high.
- FN: False Negative – High demand incorrectly predicted as low.
- TP: True Positive – High demand correctly predicted as high.

### D.16 Classification Error Analysis

Logistic Regression produces 23 testing errors, while Gaussian Naïve Bayes produces 57 testing errors.

Logistic Regression makes 34 fewer incorrect predictions.

The possible operational consequences of classification errors include:

| Error Type | Possible Business Impact |
|---|---|
| False Positive | Unnecessary bicycle allocation during low-demand days |
| False Negative | Insufficient bicycles during high-demand days |

Gaussian Naïve Bayes produces fewer false negatives but substantially more false positives.

Logistic Regression provides a better balance between both types of classification errors.

### D.17 Model Generalization Analysis

| Classifier | Training Accuracy | Testing Accuracy | Training − Testing Gap |
|---|---:|---:|---:|
| Logistic Regression | 91.00% | 89.55% | 1.45 percentage points |
| Gaussian Naïve Bayes | 72.60% | 74.09% | -1.49 percentage points |

Both classifiers show relatively small differences between training and testing accuracy.

However, a small performance gap alone does not guarantee good generalization.

Logistic Regression achieves higher performance on both datasets.

Further validation is required to evaluate future rental demand.

### D.18 Best-Performing Classifier

**Logistic Regression is selected as the best-performing classifier for this project.**

The reasons include:

- Highest testing accuracy of 89.55%.
- Highest balanced accuracy of 89.58%.
- Highest F1-score of 88.67%.
- Correctly classifies 197 out of 220 testing records.
- Produces 34 fewer testing errors than Gaussian Naïve Bayes.
- Achieves better precision and specificity.
- Demonstrates consistent performance across training and testing data.

Logistic Regression does not require predictors to follow Gaussian distributions or be conditionally independent.

Some weather and calendar predictors in the dataset do not fully satisfy Gaussian Naïve Bayes assumptions.

### D.19 When Gaussian Naïve Bayes Would Be Preferred

Although Logistic Regression performs better overall, Gaussian Naïve Bayes may be useful in certain situations.

- When identifying as many high-demand days as possible is the main priority.
- When reducing false negatives is more important than reducing false positives.
- When the cost of missing a busy day exceeds 18 false alerts under the illustrative test-set cost comparison.

## Practical Business Insights

Plan seasonal maintenance around quieter periods. Use recent rentals for daily staffing, then check weather, service interruptions and local events before acting.

## Project Limitations

The records cover one city in 2011–2012. Calendar dependence limits inference. Random holdouts with observed weather measure historical prediction. The chronological rolling forecasts and the fixed 30-day experiment have different information and horizons.

## Future Improvements

Evaluate repeated forecast origins on recent data using weather forecasts available at the time. Check operating costs and station-level constraints.

## Troubleshooting

Check the kernel and package versions in Section 3. Keep both CSVs under the repository data directory. Use a local notebook viewer if GitHub cannot display a large notebook.

## Final Conclusion

Summer and winter demand differed in the observed period. Combining calendar and weather variables reduced historical rental prediction errors against both single-variable baselines. Section 19 summarizes the evidence and limits.

## References

- Hadi Fanaee-T, [Bike Sharing](https://doi.org/10.24432/C5W894), UCI Machine Learning Repository.
- [Open-Meteo historical weather data](https://open-meteo.com/en/docs/historical-weather-api).
- [Section 20 of the integrated notebook](src/Final_Project/Group_7_Bike_Sharing_Final_Project.ipynb#section-20) includes methods and software references.
