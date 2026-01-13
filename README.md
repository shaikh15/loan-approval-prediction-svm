# Loan Approval Prediction using Support Vector Machine

This project implements a loan approval prediction system using a Support Vector Machine (SVM) classifier. The work was developed in Google Colaboratory and demonstrates a complete end to end machine learning workflow for a binary classification problem.

## Project Overview
Loan approval is modeled as a supervised learning task where the objective is to predict whether a loan application will be approved or rejected based on applicant demographic information, income details, and loan attributes.

The target variable is `Loan_Status`, which is encoded as a binary outcome.

## Technologies Used
Python  
NumPy  
Pandas  
Seaborn  
scikit-learn  

## Methodology
1. Load the loan dataset into a Pandas DataFrame  
2. Perform basic exploratory analysis and check for missing values  
3. Remove rows containing missing data  
4. Encode categorical variables into numerical form  
5. Split the dataset into training and testing sets  
6. Train a Support Vector Machine classifier using a linear kernel  
7. Evaluate model performance using accuracy on training and testing data  
8. Test the trained model on a sample input to generate a prediction  

## Dataset
The dataset file is not included in this repository.

Example dataset used in the notebook:  
`train_u6lujuX_CVtuZ9i (1).csv`

To run the notebook, place the dataset file in the same directory as the notebook or update the file path accordingly.

## Results
The model outputs accuracy scores for both training and testing datasets. Based on the trained classifier, the system predicts whether a loan application is approved or not.

## Notes
This repository reflects the original Colab implementation without additional optimization or refactoring. The purpose of the project is to demonstrate understanding of data preprocessing, model training, and evaluation using scikit-learn.

## Author
Faisal Shaikh
