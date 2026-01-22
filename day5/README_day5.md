README – Task 5: Train-Test Split & Evaluation Metrics
Objective

The objective of this task is to understand how to split a dataset into training and testing sets, train a machine learning model, and evaluate its performance using standard evaluation metrics.

Tools Used

Python

Scikit-learn

Dataset

We used the Breast Cancer Dataset from Scikit-learn.
It is a binary classification dataset used to predict whether a tumor is malignant or benign.

Steps Performed
1. Load Dataset

The dataset is loaded using load_breast_cancer() from Scikit-learn.

2. Train-Test Split

The dataset is split into:

Training Set (80%) – used to train the model

Testing Set (20%) – used to evaluate model performance

This helps to test the model on unseen data.

3. Model Training

A Logistic Regression model is trained using the training data.

4. Prediction

The trained model is used to predict results on the test dataset.

5. Model Evaluation

The following metrics are calculated:

Accuracy – Overall correctness of the model

Precision – Correctness of positive predictions

Recall – Ability to find all positive samples

Confusion Matrix – Shows correct and incorrect predictions in detail