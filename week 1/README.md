# Week 1 – Sales Prediction using Simple Linear Regression

**Subject:** Machine Learning  
**Platform:** Jupyter Notebook | **Submission:** GitHub

## Objective
Implement a basic Linear Regression model on a real-world retail dataset to predict `Sales` from numerical input features.

## Dataset
- **Name:** Superstore Dataset – Final
- **Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- **File:** `Sample - Superstore.csv` (9,994 rows × 21 columns)

## Implementation
1. Loaded the dataset with Pandas and explored it (`head()`, shape, columns, data types).
2. **Input features (X):** `Quantity`, `Discount`
3. **Target (y):** `Sales`
4. Split into training (80%) and testing (20%) sets with `train_test_split()` (`random_state=42`) → train 7,995 rows, test 1,999 rows.
5. Built and trained the model using `LinearRegression()` and `fit()`.
6. Predicted sales on the test set with `predict()`.
7. Evaluated using MAE and R² Score.

## Results
| Metric | Value |
|---|---|
| Mean Absolute Error (MAE) | 274.98 |
| R² Score | 0.036 |

Model: `Sales = 46.95 + 52.74 × Quantity − 128.73 × Discount`

## Conclusion
Quantity increases predicted sales and Discount decreases it, but the very low R² shows that these two features alone explain little of the variation in sales. Adding features such as Category, Sub-Category or product price would improve the model.

## Files
- `Week1_Sales_Prediction.ipynb` – notebook with code and outputs
- `README.md` – project description
- `Sample - Superstore.csv` – dataset

## Libraries
pandas, numpy, matplotlib, scikit-learn
