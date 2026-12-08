# Fraud Detection with MLflow

[Русская версия](README_RU.md) · [Russian notebook](fraud_detection_mlflow_RU.ipynb) · [English notebook](fraud_detection_mlflow_EN.ipynb)

## Business objective

The project classifies potentially fraudulent transactions and documents the experiments in MLflow. It compares XGBoost configurations, registers the selected version, and reloads it for verification. **F1** is the selection metric because it reflects the trade-off between catching suspicious transactions and generating false alerts.

## Machine learning task

This is binary transaction classification. Models are compared by F1 for the positive class. The registered version is reloaded and checked on the same test set.

## Data and evaluation design

The input has **100,000 transactions** and a positive-class share of about **47.5%**. EDA covers the distribution of transaction amount, field types, and missing values. The transaction timestamp is checked and converted during preparation. The class mix matters for interpretation because alert counts and precision can change substantially when fraud is rarer in live traffic.

## Experiments

1. **Feature preparation.** The workflow inspects distributions and missing values, prepares model inputs, and defines a common evaluation procedure.
2. **XGBoost comparisons.** Three hyperparameter configurations are evaluated. F1, ROC-AUC, accuracy, precision, and recall are logged in MLflow alongside corresponding run parameters and model artifacts.
3. **Registration and reload.** The selected model is registered and loaded for the final saved evaluation. A feature contribution analysis supports model interpretation.

## Result

The registered model is **xgboost_run_3**. The notebook records **F1 = 1.0000** and **ROC-AUC = 1.0000** for its final assessment. These scores describe the study dataset. They warrant a separate check of the split, labels, and feature construction before drawing operational conclusions.

| Artifact | What it supports |
| --- | --- |
| Three logged training runs | Comparing XGBoost configurations on a common protocol |
| Model Registry version | Tracing the selected model to its recorded run |
| Check after loading | Linking the registered version to the recorded final result |

The notebooks include original saved results. Selected outputs that expose individual records or private environment details are omitted.

![Saved model diagnostics from the experiment](results.png)

## Interpretation

The transferable deliverable is the experiment and registry workflow. Before applying the classifier to investigation decisions, further evaluation should check whether features were available at transaction time, whether entities cross split boundaries, and how the model performs in a later period. The alert threshold also needs evaluation at a realistic fraud prevalence. The source data and model files are excluded.

**Tools.** XGBoost, MLflow, pandas, scikit-learn, and SHAP.

## Project materials

- [English notebook](fraud_detection_mlflow_EN.ipynb)


Before running the MLflow notebook, supply `MLFLOW_TRACKING_URI`, `MLFLOW_TRACKING_USERNAME`, `MLFLOW_TRACKING_PASSWORD`, `MLFLOW_S3_ENDPOINT_URL`, `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY` through the environment. The published notebook uses no hard-coded connection values.
