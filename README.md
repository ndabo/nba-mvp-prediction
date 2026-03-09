# Predicting NBA MVP Voting Using Machine Learning

This project analyzes what determines NBA Most Valuable Player (MVP) voting using machine learning and historical NBA statistics from 1980–2022.

The goal is to understand which player and team performance metrics most strongly influence MVP vote share and how these criteria have evolved across different eras of basketball.

## Dataset

The dataset contains NBA player and team statistics including:

* Points (PTS)
* Assists (AST)
* Rebounds (TRB)
* Efficiency metrics (eFG%, FT%)
* Team success metrics (Wins, Win %, SRS)

The target variable is **MVP vote share**, defined as the fraction of total MVP voting points received by a player in a given season.

## Methodology

Three regression models were implemented:

1. **Ridge Regression**

   * Provides an interpretable linear baseline.

2. **Random Forest Regressor**

   * Captures nonlinear relationships and feature interactions.

3. **XGBoost Regressor**

   * Boosted trees that improve predictive performance.

Player statistics were normalized within each season using **z-score normalization** to ensure fair comparisons across NBA eras.

## Results

* Ridge Regression: **R² ≈ 0.31**
* Random Forest: **R² ≈ 0.78**
* XGBoost: **R² ≈ 0.79**

The large improvement in nonlinear models suggests that MVP voting depends on **interactions and thresholds**, such as scoring becoming more valuable when paired with strong team success.

## Key Findings

* **Scoring (PTS)** remains the strongest predictor of MVP voting.
* **Team success (W/L%, SRS)** is consistently critical.
* **Efficiency (eFG%)** has become more important in the modern NBA.

## Tools Used

* Python
* Pandas
* Scikit-learn
* XGBoost
* Matplotlib
* Seaborn

## Future Work

Possible improvements include:

* Incorporating advanced metrics (PER, BPM, RAPTOR)
* Adding playoff performance or media narrative proxies
* Using classification models to predict MVP winners directly

## Author

N'Famara Dabo
Brown University — Computer Science & Economics
Student Athlete | Data Science | Machine Learning
