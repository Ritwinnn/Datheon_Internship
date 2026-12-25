
# Iris Flower Classification 🌸

## Project Overview
This project implements a supervised machine learning classification system using the Iris dataset. It trains and compares two machine learning algorithms: Logistic Regression and Decision Tree.

The goal is to predict the species of an Iris flower based on its sepal and petal measurements.

## Dataset
The Iris dataset contains the following features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

**Target Variable:** Species

The dataset contains three Iris species:
- Setosa
- Versicolor
- Virginica

## Algorithms Used

### 1. Logistic Regression
A supervised machine learning algorithm used for classification. It predicts the probability of an input belonging to a particular class.

### 2. Decision Tree Classifier
A tree-based classification algorithm that makes predictions using a series of decision rules based on input features.

## Project Workflow

1. Import the required Python libraries.
2. Load and explore the Iris dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Apply feature scaling using StandardScaler.
5. Split the dataset into 80% training data and 20% testing data.
6. Train Logistic Regression and Decision Tree models.
7. Evaluate model performance.
8. Generate confusion matrix heatmaps.
9. Visualize decision boundaries.

## Evaluation Metrics

Both models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

## Data Visualization

The project uses the following visualization techniques:

- Pairplot using Seaborn
- Confusion Matrix Heatmap
- Decision Boundary Visualization

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Installation

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to Run

1. Clone the repository.
2. Keep `iris.csv` and the Jupyter Notebook in the same folder.
3. Open the notebook in VS Code or Jupyter Notebook.
4. Select the Python kernel.
5. Run all cells.

## Project Structure

```text
Datheon_Internship/
│
├── iris.csv
├── iris_classification_using_uploaded_dataset.ipynb
└── README.md
```

## Results

The project compares Logistic Regression and Decision Tree based on their classification performance.

The notebook generates evaluation metrics, classification reports, confusion matrix heatmaps, and decision boundary visualizations.

## Author

Datheon Internship Project
