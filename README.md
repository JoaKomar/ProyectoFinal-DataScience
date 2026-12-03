# Customer Churn Prediction

A Machine Learning project developed with Python to analyze and predict customer churn in a telecommunications company.

This project was developed as a **final course project for Coderhouse**. The original notebook, explanations, and analysis are written in Spanish, as they were part of the course requirements.

## Project Overview

The goal of this project is to identify patterns in customer data and predict whether a customer is likely to leave the company.

The dataset contains 1,000 customer records with information about service usage, monthly billing, customer support interactions, and contract status.

## Technologies Used

- **Python**
- **Pandas:** Data manipulation and analysis.
- **Matplotlib & Seaborn:** Data visualization.
- **Scikit-learn:** Feature selection, model training, and evaluation.
- **Random Forest:** Classification algorithm.

## Dataset Features

| Feature | Description |
|---|---|
| `antiguedad_meses` | Customer tenure in months. |
| `factura_mensual` | Monthly bill amount. |
| `uso_datos_gb` | Data usage in GB. |
| `llamadas_soporte` | Number of customer support calls. |
| `tiene_contrato` | Indicates whether the customer has a contract. |
| `abandono` | Target variable indicating customer churn. |

## Workflow

1. **Data Exploration:** Loaded and explored the dataset.
2. **Data Preparation:** Separated input features from the target variable.
3. **Train-Test Split:** Divided the dataset into 70% training data and 30% testing data.
4. **Feature Selection:** Used `SelectKBest` with `f_classif` to select the three most relevant features.
5. **Model Training:** Trained a `RandomForestClassifier` with 100 estimators.
6. **Model Evaluation:** Evaluated performance using accuracy, confusion matrix, and classification report.

## Results

The model achieved the following results on the test dataset:

| Metric | Result |
|---|---:|
| Accuracy | 77.33% |
| Precision (Churn) | 0.32 |
| Recall (Churn) | 0.35 |
| F1-score (Churn) | 0.33 |

The three selected features were:

- `factura_mensual`
- `llamadas_soporte`
- `tiene_contrato`

## Conclusions

Although the model achieved 77.33% accuracy, this result needs to be interpreted carefully due to class imbalance.

Only 49 out of 300 records in the test set correspond to customers who left the company.

The model performs better at identifying customers who stay than customers who actually leave. This highlights an important limitation of the current model.

## Possible Improvements

- Apply class balancing techniques, such as `class_weight='balanced'`.
- Compare Random Forest with other classification algorithms, such as Logistic Regression.
- Investigate outliers and unusual values in the dataset.
- Improve the model's ability to detect customers who are likely to leave.

## About the Project

This project was completed as the final assignment for a Coderhouse course.

**Note:** The original notebook, comments, and analysis are in Spanish.
