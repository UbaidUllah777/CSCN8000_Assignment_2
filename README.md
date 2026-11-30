# CSCN8000 Assignment 2 - Boston Housing

The assignment uses Multiple Linear Regression, XGBoost, Decision Tree, Random Forest, Logistic Regression, Lasso and Ridge to predict Boston Housing prices, evaluate the models, and analyze their predictions.

The notebook checks the dataset, fits a feature scaler using the 404 training rows, and compares all seven models on the same 102 test rows. It also demonstrates how to predict `MEDV` for one new sample and exports the test predictions.

## Dataset

Download the dataset archive, extract `housing.csv`, and place it beside the notebook. It contains 506 data rows and 14 whitespace-separated columns with no header. Of those columns, 13 are input features and `MEDV` is the median value of owner-occupied homes in thousands of dollars. [Assignment data reference](https://www.kaggle.com/code/prasadperera/the-boston-housing-dataset/input) and [Boston House Prices dataset download](https://www.kaggle.com/datasets/vikrishnan/boston-house-prices).

## Test results

XGBoost had the highest test R2 (**0.8931**) and the lowest MAE (**1.9618**) and RMSE (**2.8001**). MAE and RMSE are in thousands of dollars. R2 is unitless and determines the ranking.

| Model | Test score | Score type | MAE | R-Squared | RMSE |
|---|---:|---|---:|---:|---:|
| XGBoost | 0.8931 | R2 | 1.9618 | 0.8931 | 2.8001 |
| Random Forest | 0.8754 | R2 | 2.1114 | 0.8754 | 3.0227 |
| Decision Tree | 0.8679 | R2 | 2.3176 | 0.8679 | 3.1119 |
| Multiple Linear Regression | 0.6688 | R2 | 3.1891 | 0.6688 | 4.9286 |
| Ridge (L2) | 0.6685 | R2 | 3.1857 | 0.6685 | 4.9308 |
| Lasso (L1) | 0.6239 | R2 | 3.4738 | 0.6239 | 5.2514 |
| Logistic Regression | 0.0196 | Exact-match accuracy | 3.3814 | 0.5848 | 5.5179 |

Logistic Regression matched 2 of 102 test prices exactly. Its accuracy measures exact matches, while its R2 measures the numerical fit of the decoded prices.

## Setup on Windows

Use Python 3.13 and open the project folder in VS Code with the Python and Jupyter extensions.

In PowerShell, create `.venv` if needed and install the notebook dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Open [Ubaid_Ullah_Assignment_2.ipynb](Ubaid_Ullah_Assignment_2.ipynb), select the `.venv` Python kernel, choose **Run All**, and save the notebook with its outputs.

## Generated files

- [Ubaid_Ullah_Assignment_2_Predictions.csv](Ubaid_Ullah_Assignment_2_Predictions.csv) contains 102 test rows with their original zero-based row indices, actual `MEDV` values, and all seven model predictions. The notebook creates and verifies this file when it runs.
- [Ubaid_Ullah_Assignment_2.html](Ubaid_Ullah_Assignment_2.html) is the browser-readable report with all seven questions, code, tables, charts, and interpretations.

Run this command from the project folder to regenerate the HTML after saving the executed notebook.

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to html Ubaid_Ullah_Assignment_2.ipynb
```
