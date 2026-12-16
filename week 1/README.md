# Week 1 – Sales Prediction using Simple Linear Regression

**Subject:** Machine Learning  
**Platform:** Jupyter Notebook | **Submission:** GitHub

## Objective
Implement basic (simple) Linear Regression models on a real-world retail dataset to predict `Sales` from a numerical input feature.

## Dataset
- **Name:** Superstore Dataset – Final
- **Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- **File:** `Sample - Superstore.csv` (9,994 rows × 21 columns)

## Implementation
1. Loaded the dataset with Pandas and explored it (`head()`, shape, columns, data types).
2. **Target (y):** `Sales`
3. Because this is *simple* linear regression (one input feature), two separate models were built:
   - **Model 1:** X = `Quantity`
   - **Model 2:** X = `Discount`
4. For each model: displayed X and y separately, split the data 80/20 with `train_test_split()` (`random_state=42`, train 7,995 / test 1,999 rows), trained with `LinearRegression()` and `fit()`, predicted with `predict()`, and evaluated with MAE and R².
5. Plotted the regression line for each model and compared the results.

## Results
| Input feature (X) | Slope | Intercept | MAE | R² Score |
|---|---|---|---|---|
| Quantity | 52.70 | 26.93 | 274.37 | 0.0387 |
| Discount | -126.75 | 245.51 | 286.23 | -0.0034 |

## Conclusion
Quantity has a positive relationship with sales and Discount a negative one, but both R² scores are very low, so a single feature explains little of the variation in sales. More features (e.g. Category, product price) would improve the model.

## Files
- `Week1_Sales_Prediction.ipynb` – notebook with code and outputs
- `README.md` – project description
- `Sample - Superstore.csv` – dataset

## Libraries
pandas, numpy, matplotlib, scikit-learn
