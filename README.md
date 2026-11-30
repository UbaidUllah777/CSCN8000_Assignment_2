# CSCN8000 Assignment 2 - Boston Housing

The assignment uses Multiple Linear Regression, XGBoost, Decision Tree, Random Forest, Logistic Regression, Lasso and Ridge to predict Boston Housing prices, evaluate the models, and analyze their predictions.

Phase 1 covers exploratory data checks, an 80/20 training and testing split, and feature standardization. The dataset has 13 input features and one target, `MEDV`, the median value of owner-occupied homes in thousands of dollars.

## Setup on Windows

Use Python 3.13 and open the project folder in VS Code with the Python and Jupyter extensions. Place the original `housing.csv` beside the notebook. The source file is whitespace-separated and has no header row.

In PowerShell, create `.venv` if needed and install the notebook dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Open [Ubaid_Ullah_Assignment_2.ipynb](Ubaid_Ullah_Assignment_2.ipynb), select the `.venv` Python kernel, and choose **Run All**.
