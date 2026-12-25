
# Telecom Customer Churn Prediction 📊

## Project Overview

This project uses machine learning to predict customer churn based on telecom subscription records.

Customer churn refers to customers discontinuing their subscription or service. By analyzing customer information and service usage patterns, machine learning models can identify customers who are more likely to leave.

The project implements and compares two ensemble machine learning algorithms: Random Forest and XGBoost.

## Dataset

**Dataset:** Telco Customer Churn

The dataset contains customer information, including:

- Customer demographics
- Subscription details
- Internet and phone services
- Contract type
- Payment methods
- Monthly charges
- Total charges
- Customer tenure

**Target Variable:** Churn

- Yes – Customer discontinued the service.
- No – Customer continued the service.

## Project Objectives

- Predict whether a customer is likely to churn.
- Preprocess categorical and numerical features.
- Handle missing values in the dataset.
- Address class imbalance.
- Train and compare ensemble classification models.
- Evaluate model performance using ROC-AUC.
- Identify the most influential features affecting churn.

## Data Preprocessing

The following preprocessing techniques are implemented:

1. Convert `TotalCharges` into numeric format.
2. Handle missing values using SimpleImputer.
3. Remove unnecessary customer ID information.
4. Encode categorical features using OneHotEncoder.
5. Scale numerical features using StandardScaler.
6. Split the dataset into 80% training data and 20% testing data.

## Handling Class Imbalance

The dataset contains an imbalance between customers who churn and those who do not.

Class weighting is used to address this issue:

- Random Forest: `class_weight="balanced"`
- XGBoost: `scale_pos_weight`

This helps the models account for the minority churn class during training.

## Machine Learning Algorithms

### 1. Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction performance.

### 2. XGBoost Classifier

XGBoost is a gradient boosting algorithm that builds decision trees sequentially, improving predictions by learning from previous errors.

## Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Classification Report
- Confusion Matrix

Stratified 5-fold cross-validation is also used to evaluate model performance.

**Target:** ROC-AUC greater than 0.80.

The actual score is calculated when the notebook is executed.

## Visualizations

The project includes:

- Customer churn distribution
- Customer tenure analysis
- ROC-AUC curves
- Confusion matrix heatmaps
- Top 10 feature importance plots

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

## How to Run

1. Clone or download the repository.
2. Place `Telco-Customer-Churn.csv` in the same folder as the notebook.
3. Open the Jupyter Notebook in VS Code.
4. Select the appropriate Python kernel.
5. Install the required dependencies.
6. Run all notebook cells sequentially.
7. View the model evaluation results and visualizations.

## Project Structure

```text
Telecom_Churn/
│
├── Telco-Customer-Churn.csv
├── telecom_customer_churn_prediction.ipynb
└── README.md
```

## Expected Outcome

The project aims to develop a machine learning model capable of identifying customers who are likely to discontinue telecom services.

The performance of Random Forest and XGBoost is compared using ROC-AUC scores, while feature importance analysis helps identify the factors that contribute most to customer churn predictions.

## Author

Datheon Internship Project
