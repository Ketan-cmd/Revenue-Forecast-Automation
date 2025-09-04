Revenue Forecasting with Machine Learning — Walmart Store Sales Forecasting
Project Overview
Built a predictive machine learning model to forecast weekly sales for 45 Walmart stores across different regions and departments, using historical sales data from 2010 to 2012.

Addressed the challenge of modeling the impact of promotional markdowns and major holidays (Super Bowl, Labor Day, Thanksgiving, Christmas), with holiday weeks weighted 5× higher in evaluation.

Data Used
Combined multiple CSV files:

stores.csv: Store metadata (type, size)

train.csv: Weekly sales data by store-department-date

features.csv: External factors like temperature, fuel price, markdowns, CPI, unemployment, and holiday indicators

Key Steps
Data Preprocessing: Handled missing values in markdowns, aligned datasets by datetime, and created holiday flags.

Exploratory Data Analysis (EDA): Analyzed sales patterns by store type, department, and holiday influence. Explored correlations between sales and features like CPI, unemployment, and markdowns.

Feature Engineering: Created lagged sales variables, rolling averages, and included seasonality components to better capture trends.

Modeling:

Applied regression and tree-based models such as Random Forest, XGBoost, and SARIMAX time series models.

Tuned hyperparameters using grid search and cross-validation to optimize metrics including RMSE.

Evaluation: Focused on accurate predictions for holiday weeks due to their high business impact.

Tools & Technologies
Python (pandas, scikit-learn, xgboost, statsmodels)

Jupyter notebooks for analysis and modeling

Power BI for visualization and dashboarding

Outcomes & Business Impact
Delivered a reliable weekly sales forecasting system by store and department, incorporating important holiday and promotional impacts.

Enabled better inventory planning, markdown scheduling, and resource allocation, helping to reduce stockouts and overstock situations.

Built interactive Power BI dashboards for stakeholder access to forecast insights with filters for store, department, and week, supporting real-time decision-making.