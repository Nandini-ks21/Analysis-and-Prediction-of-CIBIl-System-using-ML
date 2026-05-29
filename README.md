# Analysis-and-Prediction-of-CIBIl-System-using-ML
Python Programming Language , DJango Framework , SQL Database
Project Overview

The CIBIL Score Analysis and Prediction System is a machine learning-based web application developed using the Django framework. The project predicts whether a customer has a good or bad credit score based on financial and personal details.

This project demonstrates how machine learning algorithms can be integrated into a Django web application for real-time prediction and analysis.

The system can help banks, financial organizations, and fintech companies evaluate customer creditworthiness.

Objectives
Analyze customer financial data.
Predict CIBIL score category using machine learning.
Compare multiple ML algorithms.
Build a Django-based web interface.
Store and manage customer records.
Generate prediction reports.
Technologies Used
Frontend
HTML
CSS
Bootstrap
Backend
Python
Django Framework
Database
SQLite
Machine Learning Libraries
Scikit-learn
Pandas
NumPy
Matplotlib
Seaborn
Machine Learning Algorithms Used
1. Decision Tree

Decision Tree is a supervised learning algorithm used for classification and prediction.

Advantages
Easy to understand
Fast prediction
Good for structured datasets
Use in Project

Used to classify customer credit scores based on input attributes.

2. K-Nearest Neighbors (KNN)

KNN predicts output based on the nearest data points.

Advantages
Simple implementation
High accuracy for small datasets
Non-parametric algorithm
Use in Project

Used to compare prediction performance with other models.

3. Support Vector Machine (SVM)

SVM is used for classification problems and creates a decision boundary between classes.

Advantages
Effective in high-dimensional data
Good accuracy
Works well for binary classification
Use in Project

Used for predicting whether a user belongs to a good or bad credit category.

4. Convolutional Neural Network (CNN)

CNN is generally used for image-related tasks but can also be adapted for feature extraction and classification.

Advantages
Deep learning capability
Better feature extraction
High prediction power
Use in Project

Implemented for advanced prediction analysis and experimentation.

Dataset Description

The dataset contains customer financial information such as:

Age
Income
Employment status
Loan amount
Credit history
Number of credit cards
Existing debts
Payment history
Bank balance
Target Variable
Good CIBIL Score
Bad CIBIL Score
System Architecture
User enters customer details.
Django backend receives data.
Machine learning model processes input.
Prediction result is generated.
Output displayed on web page.
Data stored in database.
Modules of the Project
1. User Module
User registration
Login system
Enter customer details
View prediction result
2. Admin Module
Manage users
View dataset
Train models
Monitor predictions
3. Prediction Module
Data preprocessing
Model training
Prediction generation
Accuracy comparison
Data Preprocessing

The following preprocessing techniques are used:

Handling missing values
Label encoding
Feature scaling
Data normalization
Train-test split
