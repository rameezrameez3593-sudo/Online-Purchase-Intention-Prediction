# Online Purchase Intention Prediction

## End-to-End Machine Learning Workflow Using Orange Data Mining

**Project No.:** 30  
**Domain:** E-commerce  
**Task:** Classification  
**Course:** Data Mining and Intelligent Decision Making (QNT5124)  
**University:** Presidency University, Bengaluru

---

## 1. Project Overview

Online shopping websites receive thousands of visitors every day, but not every visitor makes a purchase.

This project uses machine learning classification techniques to predict whether a website visitor will make a purchase based on their browsing behaviour and website session information.

The main aim is to help online retailers identify potential buyers and improve their marketing strategies.

## 2. Project Objectives

- Predict online shoppers' purchasing intention.
- Identify important factors influencing purchase decisions.
- Compare different machine learning classification algorithms.
- Evaluate model performance using classification metrics.
- Provide useful business recommendations for e-commerce companies.

## 3. Dataset Description

**Dataset:** Online Shoppers Purchasing Intention Dataset

**Source:** UCI Machine Learning Repository

**Dataset link:** https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

- Total records: 12,330
- Total columns: 18
- Independent variables: 17
- Dependent variable: Revenue
- Target classes: TRUE and FALSE

The target variable `Revenue` indicates whether a website session resulted in a purchase.

## 4. Tools and Technologies

- Orange Data Mining – Data preparation, machine learning and evaluation.
- Python – Benchmark model implementation.
- GitHub – Project documentation and version control.

## 5. Data Preprocessing

The following data preparation activities are included in the project:

1. Dataset loading and inspection.
2. Identification and removal of duplicate records.
3. Checking missing values.
4. Conversion of selected variables into categorical types.
5. Missing-value imputation.
6. One-hot encoding of categorical variables.
7. Standardisation of numerical variables.
8. Feature selection and preparation for modelling.

After removing 125 duplicate records, 12,205 records were retained.

## 6. Machine Learning Algorithms

The project report compares eight classification models:

1. Logistic Regression
2. Balanced Logistic Regression
3. Decision Tree
4. Tuned Decision Tree
5. Random Forest
6. Tuned Random Forest
7. Naive Bayes
8. Gradient Boosting

## 7. Model Evaluation

The models are evaluated using stratified 10-fold cross-validation.

Evaluation metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- AUC (Area Under the ROC Curve)
- Confusion Matrix
- ROC Curve
- Lift Curve

## 8. Key Results

According to the project evaluation:

| Model | AUC | Accuracy |
|---|---:|---:|
| Gradient Boosting | 0.932 | 0.902 |
| Tuned Random Forest | 0.929 | — |

The tuned Random Forest achieved an F1-score of 0.683 and recall of 0.768 for the purchase class.

The Python benchmark Random Forest achieved an AUC of 0.
