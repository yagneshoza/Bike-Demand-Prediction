Bike Demand Prediction

A machine learning project that predicts hourly bike rental demand using feature engineering, exploratory data analysis (EDA), autocorrelation handling, and regression modeling.

🚴‍♂️ Project Overview

This project uses the Bike Sharing Dataset to analyze demand patterns and build a predictive model.
Key steps include:

1) Comprehensive EDA on numerical and categorical features
2) Correlation analysis & feature selection
3) Outlier detection
4) Addressing autocorrelation using Durbin–Watson test and lag features
5) Log transformation for normalizing the target
6) One-hot encoding for categorical variables
7) Training a Linear Regression model
8) Evaluating with R², RMSE, and RMSLE

📂 Project Structure
Bike Demand Prediction/
│
├── README.md
│
├── data/
│   ├── bikeDemand.csv
│   └── bikeDemandFinal.csv
│
├── image/
│   ├── autocorrelation.png
│   ├── categorical_variables_vs_target_variable.png
│   ├── correlation_matrix_cont_variables.png
│   ├── correlation_matrix_numeric_features.png
│   ├── possible_categorical_variables_vs_target_variable.png
│   ├── possible_continuous_variables_vs_target_variable.png
│   └── visualise_histogram.png
│
├── notebooks/
│   ├── data_explore.ipynb
│   └── model.ipynb
│
└── requirements.txt

🔍 Exploratory Data Analysis (EDA)
1. Data Inspection

-Checked dataset shape, datatypes, and summary statistics.
-Visualized distributions for all features.
-Observed that demand is right-skewed → log transformation applied.

2. Correlation Analysis
Generated correlation heatmaps:

📌 Key Decisions Based on Correlation

Dropped:
-index, date
-casual, registered
-atemp, windspeed
-weekday, year, workingday

These showed either redundancy or low predictive power.

3. Feature vs Target Visualization

-Continuous features: temp, atemp, humidity, windspeed
-Categorical features: season, year, month, hour, holiday, weekday, workingday, weather
-Visualized using scatter plots, bar graphs, and histograms.

4. Outlier Detection

Examined quartiles and distribution for demand.

5. Autocorrelation Handling

Visualized autocorrelation plot → strong positive autocorrelation.
Used Durbin–Watson test:
Durbin–Watson = 0.3386  → High positive autocorrelation

Solution: Added lag features

t_1, t_2, t_3

6. Feature Engineering

Performed:

-Log transformation of target (demand)
-Lag features
-One-hot encoding for categorical variables:
-season, month, hour, holiday, weather
-Saved final dataset → bikeDemandFinal.csv

🤖 Modeling
Model Used:

✔️ Linear Regression

Train/Test Split:
-70% training
-30% testing

Performance Metrics
Metric	Value
R² (Train) =  0.9195240591465778
R² (Test)  =  0.9287151360253385
RMSE       =  0.38098800498170454
RMSLE      =  0.3560941706980211


📈 Key Visualizations

All plots are available in the image/ folder:

-Correlation Matrix
-Histogram of Demand
-Continuous Features vs Demand
-Categorical Features vs Demand
-Autocorrelation Plot

🛠️ Technologies Used

-Python
-Pandas
-NumPy
-Matplotlib
-Seaborn
-Scikit-learn
-Statsmodels

📦 Installation
pip install -r requirements.txt

▶️ Run the Project

==>Open the notebooks in notebooks/
==>data_explore.ipynb → Full EDA + Feature Engineering
==>model.ipynb → Model training & evaluation

⭐ Conclusion

This project demonstrates how demand prediction can be improved through:
-->Strong EDA
-->Effective feature engineering
-->Autocorrelation handling
-->Appropriate model evaluation
-->The methodology can be extended to more advanced models like Random Forest, XGBoost, or LSTMs for further accuracy.