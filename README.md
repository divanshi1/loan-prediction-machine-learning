# Loan Approval Prediction Using Machine Learning

This project explores a loan application dataset and builds classification models to predict whether an application will be approved.

## Project Overview

The analysis covers:

- Exploratory data analysis
- Missing-value treatment
- Categorical feature encoding
- Numerical feature scaling
- Model training and comparison
- ROC-AUC and confusion-matrix evaluation
- Hyperparameter tuning
- Cross-validation
- Fairness analysis by gender and education
- Ethical considerations and model limitations

## Dataset

The project uses the Loan Prediction Problem Dataset. The main training dataset contains 614 records and 13 columns.

The target variable is `Loan_Status`:

- `Y`: loan approved
- `N`: loan rejected

## Models Evaluated

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine
- K-Nearest Neighbours
- XGBoost
- Voting Classifier

In the saved notebook results, Logistic Regression and SVM achieved the highest validation accuracy of approximately 83.7%.

## Repository Contents

| File | Description |
| --- | --- |
| `24281267_LoanPrediction.ipynb` | Main Jupyter Notebook containing the full analysis |
| `24281267_LoanPrediction.html` | HTML export of the completed notebook |
| `train_u6lujuX_CVtuZ9i.csv` | Original loan prediction dataset |
| `train.csv` | Training split |
| `valid.csv` | Validation split |
| `test.csv` | Test split |
| `loan_data_cleaned.csv` | Cleaned dataset |
| `requirements.txt` | Required Python packages |

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/loan-prediction-machine-learning.git
cd loan-prediction-machine-learning
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
24281267_LoanPrediction.ipynb
```

All CSV files should remain in the same folder as the notebook because the notebook reads them using relative file paths.

## Key Findings

- The dataset contains more approved than rejected loan applications.
- Credit history is strongly associated with loan approval.
- Logistic Regression and SVM produced the strongest saved validation accuracy.
- Some complex models showed signs of overfitting.
- Accuracy alone is not sufficient for evaluating a loan decision system; class-level performance and fairness should also be reviewed.

## Responsible Use

This project is educational. A real lending system would require stronger bias testing, explainability, data governance, regulatory review, and human oversight before deployment.
