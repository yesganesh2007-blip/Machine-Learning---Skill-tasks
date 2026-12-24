# Week 2 - Customer Churn Prediction Using Logistic Regression

## Objective
Predict whether a telecom customer will leave the company (Churn: Yes) or stay (Churn: No).

## Dataset
[Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) - 7,043 records, 21 columns.

## Features and Target
- Features: tenure, MonthlyCharges, TotalCharges, Contract, InternetService
- Target: Churn

## Steps
1. Load the dataset and display the first five records.
2. Convert TotalCharges to numeric (11 blank values) and fill missing values with the training median.
3. Split the data into 80% training and 20% testing (stratified, random_state=42).
4. Scale numeric features and one-hot encode categorical features.
5. Train a Logistic Regression model.
6. Predict churn and evaluate the model.

## Result
- Model accuracy: **77.57%**
- The model finds customers who stay better than customers who leave (recall 0.88 for No, 0.48 for Yes).

## How to Run
```
pip install pandas scikit-learn notebook
jupyter notebook Week2_Customer_Churn_Prediction.ipynb
```
Keep the CSV file in the same folder as the notebook.

## Tools
Python, Pandas, Scikit-learn, Jupyter Notebook
