# Healthcare Insurance Cost Prediction

Capstone project for the Post Graduate Program in Data Science & Business Analytics (UT Austin × Great Lakes).

**Tools:** Python, pandas, NumPy, scikit-learn, statsmodels, SciPy, Matplotlib, Seaborn

## Problem

Traditional health insurance pricing relies on historical claims and a few basic health indicators, so premiums often fail to reflect individual risk. This project predicts `insurance_cost` from health and lifestyle attributes, so that pricing can be risk-based, transparent and explainable.

## Data

- 25,000 applicant records, 24 variables (health indicators, lifestyle habits, location, existing coverage)
- Target: `insurance_cost` (continuous)
- Missing values were concentrated in three columns: `BMI`, `smoking_status` and `Yr_last_admitted`
- No duplicate records

## Approach

1. **EDA:** univariate, bivariate and multivariate analysis, with business insights drawn from each
2. **Cleaning and preprocessing:** missing value treatment, outlier treatment, scaling, transformation, encoding
3. **Clustering:** hierarchical and K-means (2 clusters, chosen by silhouette score) to identify lower- and higher-risk customer groups
4. **Feature reduction:** VIF analysis to remove multicollinear variables (24 to 18 features)
5. **Modelling:** Linear Regression (OLS), Ridge, Lasso, Decision Tree, Random Forest, Bagging, AdaBoost, Gradient Boosting and SVR
6. **Tuning and evaluation:** GridSearchCV with 5-fold cross-validation, 70/30 train-test split, compared on RMSE, MAE, R² and adjusted R²

## Results

| Model | Test R² | Test RMSE |
|---|---|---|
| Lasso (alpha = 18.73), **final model** | 0.94 | 3,374.72 |
| Ridge (alpha = 17.89) | 0.94 | 3,374.78 |
| Gradient Boosting (tuned) | 0.95 | 3,021.11 |
| Random Forest | 0.95 | 3,195.33 |
| SVR (tuned) | 0.94 | 3,400.34 |

**Why Lasso:** it scored within about 1 point of R² of the ensemble models (0.94 vs 0.95), but it is interpretable and performs feature selection. That matters in a regulated pricing setting, where every premium must be explainable.

## Key drivers of insurance cost

- **Weight:** by far the strongest driver
- **Covered by another insurer:** higher premiums
- **Regular annual checkup:** lower premiums
- **Location** (Delhi, Jaipur, Chennai, Bangalore): significant regional effect
- **Heart disease history**, **recent weight change** and **adventure sports:** increase cost

## Business recommendations

1. Identify high-risk profiles: higher weight, multiple policies, skipped checkups, specific locations, heart disease history
2. Introduce risk-based pricing tiers
3. Incentivise regular checkups and weight management
4. Account for regional risk differences in pricing

## Repository contents

- `Capstone_Project_R_Pavithra_DSBA.ipynb`: full analysis notebook

## How to run

1. Open the notebook in Google Colab or Jupyter
2. Update the data file path in the cell that calls `pd.read_csv(...)` to point to your copy of the dataset
3. Run all cells

## Author

R. Pavithra | [LinkedIn](https://www.linkedin.com/in/paviraghu) | [GitHub](https://github.com/PavithraThantry-1998)
