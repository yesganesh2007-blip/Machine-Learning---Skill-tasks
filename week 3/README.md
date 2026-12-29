# Week 3: Customer Segmentation Using K-Means Clustering

## Objective
Understand and implement K-Means clustering in Python to group customers by annual income and spending behaviour.

## Dataset
[Mall Customer Segmentation Data (Kaggle)](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentationtutorial-in-python), file `Mall_Customers.csv`: 200 records, 5 columns, no missing values or duplicates.

## Implementation
1. Loaded and explored the data (shape, info, missing values, duplicates, statistics).
2. Plotted histograms and box plots of income and spending score.
3. Selected `Annual Income (k$)` and `Spending Score (1-100)` and scaled them with StandardScaler.
4. Used the Elbow Method to choose k = 5.
5. Trained K-Means and plotted the clusters with centroids.
6. Evaluated with the Silhouette Score: **0.5547**.

## Customer Segments
| Segment | Customers | Avg income (k$) | Avg score | Suggested approach |
|---|---|---|---|---|
| Average income, average spending | 81 | 55.3 | 49.5 | Regular offers to keep them engaged |
| High income, high spending | 39 | 86.5 | 82.1 | Premium products and loyalty rewards |
| High income, low spending | 35 | 88.2 | 17.1 | Targeted campaigns to raise spending |
| Low income, low spending | 23 | 26.3 | 20.9 | Budget deals and discounts |
| Low income, high spending | 22 | 25.7 | 79.4 | Value offers and reward points |

## Tools
Python, pandas, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## How to Run
Keep `Mall_Customers.csv` next to `Week3_Customer_Segmentation.ipynb` and run all cells.
