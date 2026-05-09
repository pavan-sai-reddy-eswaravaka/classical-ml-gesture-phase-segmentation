# Classical ML Model Comparison for Gesture Phase Segmentation

This project compares classical machine learning models for gesture phase segmentation using Python and scikit-learn.

## Project Overview

The aim of this project is to evaluate how different classical machine learning models perform on a multiclass gesture phase segmentation dataset. The workflow includes data loading, target encoding, train/test splitting, preprocessing pipelines, class imbalance handling, hyperparameter tuning, and model evaluation.

## Dataset

- Source: OpenML
- Dataset: Gesture Phase Segmentation Processed
- OpenML data ID: 4538
- Task: Multiclass classification

## Models Compared

- Linear Discriminant Analysis (LDA)
- Quadratic Discriminant Analysis (QDA)
- Decision Tree
- K-Nearest Neighbours (KNN)
- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- Gaussian Naive Bayes

## Evaluation Metrics

- Accuracy
- Balanced accuracy
- Classification report
- Confusion matrix
- ROC-AUC curves

## Tools and Libraries

- Python
- Jupyter Notebook
- NumPy
- pandas
- matplotlib
- scikit-learn
- imbalanced-learn

## Project Files

```text
.
├── gesture_phase_ml_model_comparison.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook gesture_phase_ml_model_comparison.ipynb
```

4. Run the notebook cells from top to bottom.

## Key Learning

This project demonstrates practical machine learning workflow skills, including preprocessing, pipeline design, model comparison, hyperparameter tuning, and evaluation of classification models using balanced metrics.
