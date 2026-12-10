# Task 1 – Iris Flower Classification

## 1. Project Overview

This project focuses on developing a machine learning classification model to predict the species of Iris flowers based on their physical measurements.

The objective is to implement and compare two supervised machine learning algorithms and evaluate their classification performance.

The three Iris species are:
- Setosa
- Versicolor
- Virginica

## 2. Dataset

The Iris dataset contains 150 samples with four numerical features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

**Dataset Source:** [Iris Dataset](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv)

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 4. Machine Learning Algorithms

Two classification algorithms were implemented:

1. **Logistic Regression**
2. **Decision Tree Classifier**

## 5. Project Workflow

1. Data loading and exploration
2. Exploratory Data Analysis (EDA)
3. Feature and target separation
4. Train-test splitting
5. Feature scaling
6. Model training and prediction
7. Model evaluation and comparison
8. Decision boundary visualization
9. ROC-AUC analysis

## 6. Evaluation Techniques

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Decision Boundary Visualization
- ROC Curve and AUC Score

## 7. Key Observations

- Petal length and petal width showed better separation between Iris species.
- Decision Tree performed better in the overall classification metrics.
- Logistic Regression achieved higher ROC-AUC scores for Versicolor and Virginica.
- Both models achieved an AUC of 1.00 for Setosa.

## 8. Project File

`iris_Classification.ipynb` – Contains the complete implementation, visualizations, model evaluation, and observations.

## 9. How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the notebook using Jupyter Notebook or VS Code.
4. Run all cells to reproduce the analysis and results.
