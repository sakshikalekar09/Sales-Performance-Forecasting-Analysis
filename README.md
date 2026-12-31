 # Sales Performance Forecasting & Analysis | Python & Machine Learning

## Project Overview

The Sales Performance Forecasting & Analysis project is designed to analyze past sales data and predict future monthly sales using Machine Learning.

This project includes data cleaning, data analysis, sales trends, and monthly sales prediction. It helps understand sales performance and compare actual sales with predicted sales.

## Tools & Technologies

The project was developed using the following tools and technologies:

-  Python – Used for data analysis and machine learning.
-  Pandas – Used for data cleaning and data manipulation.
-  NumPy – Used for numerical calculations.
-  Matplotlib – Used to create charts and graphs.
-  Seaborn – Used for data visualization.
-  Scikit-learn – Used to build and evaluate the Machine Learning model.
-  Jupyter Notebook – Used to write and execute Python code.

## Data Source

The project uses a Superstore sales dataset containing 9,800 records and 18 columns.

The dataset includes order details, customer information, product names, categories, regions, order dates, shipping dates, and sales amounts.

This data helps analyze sales performance and understand monthly sales trends.

## Features & Highlights

1. Business Problem

Businesses have large amounts of sales data. It can be difficult to understand sales trends, compare monthly performance, and predict future sales by analyzing data manually.

2. Goal of the Project

To develop a sales analysis and prediction project that:

- Cleans and prepares the sales dataset.
- Handles missing and duplicate values.
- Analyzes monthly sales trends.
- Studies sales by category and region.
- Creates new features from date columns.
- Predicts monthly sales using Linear Regression.
- Compares actual sales with predicted sales.
- Evaluates model performance using different metrics.

3. Walkthrough of Key Analysis

- Data Cleaning: Handles missing values and checks duplicate records.
- Missing Value Handling: Fills 11 missing Postal Code values using the median.
- Duplicate Check: Checks duplicate records; no duplicate rows were found.
- Date Conversion: Converts Order Date and Ship Date into datetime format.
- Feature Engineering: Creates Shipping Days, Year, Month Number, and Month columns.
- Monthly Sales Analysis: Analyzes monthly sales trends using charts.
- Category-wise Sales Analysis: Compares sales across different product categories.
- Region-wise Sales Analysis: Analyzes sales performance across different regions.
- Sales Distribution: Studies how sales values are distributed.
- Linear Regression Model: Uses a Machine Learning model to predict monthly sales.
- Actual vs Predicted Sales: Compares actual sales with predicted sales.

4. Model Performance & Insights

The Linear Regression model was trained using 38 months of data and tested using 10 months of data.

Model Evaluation:

- R² Score (0.637): Shows how well the model explains sales variations. The model explains approximately 63.7% of the variation in sales.
- RMSE (14,478.82): Measures prediction errors and gives more importance to larger errors.
- MAE (10,520.28): Shows the average difference between actual and predicted sales.

Key Insights:

- The sales dataset was successfully cleaned.
- Missing values were handled using median imputation.
- No duplicate records were found.
- Monthly sales trends were analyzed.
- Linear Regression was used for sales prediction.
- The model achieved an R² score of 0.637.

The project includes data analysis, sales trend visualizations, category-wise and region-wise analysis, and actual vs predicted monthly sales graphs using Python and Machine Learning.

## Project Structure

- README.md
- requirements.txt
- sales_forecasting.ipynb
- train.csv



Sakshi KalekThis project demonstrates practical knowledge of Python, Data Analysis, Data Visualization, Feature Engineering, and Machine Learning.

