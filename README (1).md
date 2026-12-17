# WeIntern Week 2 - Data Science Project

## Project Overview
This project focuses on retail sales data cleaning, exploratory data analysis (EDA), and machine learning-based sales prediction using Python.

## Tasks Completed

### Task 1: Data Cleaning
- Inspected the raw retail sales dataset.
- Handled missing values and duplicate records.
- Corrected data types and invalid values.
- Identified and analysed outliers.
- Applied categorical encoding.
- Prepared and saved the cleaned dataset.
- Generated cleaning summary reports in TXT and PDF formats.

### Task 2: Exploratory Data Analysis (EDA)
- Calculated descriptive statistics and business KPIs.
- Analysed numerical distributions using histograms and KDE plots.
- Created correlation matrices and heatmaps.
- Performed product-wise, region-wise and sales-channel analysis.
- Analysed monthly sales trends and customer purchasing behaviour.
- Calculated revenue, cost, profit and profit margin.
- Created visualizations and KPI summary tables.
- Identified actionable business insights.
- Generated HTML and PDF EDA reports.

### Task 3: Sales Prediction Using Machine Learning
- Prepared features from the cleaned retail sales dataset.
- Created date-based features.
- Applied numerical and categorical preprocessing.
- Split the dataset into training and testing sets (80:20).
- Trained Linear Regression and Random Forest models.
- Evaluated models using MAE, RMSE and R-squared.
- Performed Random Forest hyperparameter tuning using GridSearchCV.
- Created a model comparison table.
- Visualized feature importance and actual versus predicted sales.
- Saved the best trained model using joblib.
- Documented model performance and limitations.

Note: The model estimates individual transaction sales amounts. It is not a future demand forecasting model.

## Project Structure

- Data/raw: Original retail sales dataset
- Data/cleaned: Cleaned retail sales dataset
- Notebooks/Task1_data_cleaning.ipynb: Task 1 and Task 2 notebook
- Notebooks/Task3_sales_prediction.ipynb: Task 3 machine learning notebook
- outputs/charts: EDA and machine learning charts
- outputs/tables: KPI summaries and model evaluation tables
- outputs/dashboard: Dashboard outputs
- outputs/models: Saved machine learning model
- reports: Task 1, Task 2 and Task 3 reports
- screenshots: Project screenshots

## Tools and Libraries
Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and Joblib.

## Author
Chetana Bramhekar
