# Phishing Website Detection using Machine Learning

## Overview
This project focuses on detecting phishing websites using machine learning techniques. The aim is to develop a realistic model by reducing feature complexity and introducing noise, rather than achieving artificially high accuracy.

## Objectives
- To build machine learning models for phishing detection
- To evaluate model performance using multiple metrics
- To improve realism by applying feature selection and noise injection
- To compare different models under controlled conditions

## Dataset
The dataset consists of features extracted from URLs and webpages, labelled as phishing or legitimate. A reduced feature set was used to ensure realistic model performance.

## Methodology
The following steps were performed:
- Data preprocessing and cleaning
- Feature selection
- Noise injection to simulate real-world data
- Model training and evaluation

## Models Used
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

## Evaluation Metrics
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC Curve and AUC
- Confusion Matrix

## Key Findings
- Random Forest achieved the most balanced performance
- Logistic Regression showed high precision but lower recall
- Decision Tree improved recall but increased false positives
- XGBoost performed well but was sensitive to parameter settings
- Realistic modelling reduced accuracy but improved generalisation

## Technologies Used
- Python
- Scikit-learn
- XGBoost
- Pandas and NumPy
- Matplotlib and Seaborn

## How to Run
1. Open the notebook file (.ipynb)
2. Run all cells sequentially
3. Ensure required libraries are installed

## Contribution
This project demonstrates that realistic model performance can be achieved by controlling feature selection and introducing noise, rather than focusing on maximum accuracy.

## Author
Habiba Riaz
