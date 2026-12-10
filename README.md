# Predicting Next Year's High-Spending Customers

From a customer's purchases between December 2009 and November 2010, predict whether they will be in the **top 25% of spenders** over the following year.

**Result:** a Random Forest reaches an **average precision of 0.70** on 848 unseen customers (0.25 would be random). A simple rule based on last year's spend reaches **0.68**, so the model adds only a little.

| Test set | Average precision | ROC AUC | F1 | Precision | Recall |
|---|---|---|---|---|---|
| Random Forest | 0.701 | 0.851 | 0.604 | 0.698 | 0.533 |
| Simple rule | 0.680 | 0.849 | 0.632 | 0.658 | 0.608 |

## Data
[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), UCI Machine Learning Repository, by Daqing Chen, licensed CC BY 4.0. The data is not included. Put `online_retail_II.xlsx` in a `data/` folder.

## Method
- Cleaned about 1 million transaction lines (overlapping sheets, missing customer IDs, non-product codes, returns)
- Built one row per customer: recency, frequency, spend, basket and return features (4,239 customers)
- Inputs come from year 1 and the target from year 2, to avoid leakage
- Compared Logistic Regression and Random Forest, plain, with class weights and with SMOTE (inside the pipeline), using 5-fold cross-validation
- Explained the final model with SHAP

## Findings
- Class weights and SMOTE raised recall and lowered precision, without ranking customers better.
- Last year's spend is already a strong predictor.

## Limits
- At the default threshold the simple rule has a better F1 than the model.
- Cross-validation average precision (0.78) was higher than the test score (0.70).
- One shop, one pair of years; the model is not tested on a later year.

## How to run
```
pip install -r requirements.txt
```
Then open `retail_customers.ipynb` and run all cells (a few minutes).
