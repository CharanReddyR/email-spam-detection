# Spam Email Detection using Logistic Regression

## Project Overview
This project implements a machine learning–based spam email detection system using
Logistic Regression. The model classifies email/SMS messages as Spam or Not Spam (Ham)
based on textual content.

## Objective
To develop an automated and efficient spam detection system that improves user experience
by filtering unwanted messages.

## Dataset
SMS Spam Collection Dataset  
Source: UCI Machine Learning Repository / Kaggle  
Total messages: 5,572  
Classes: Ham (Not Spam), Spam

## Methodology
1. Data loading and inspection
2. Text preprocessing (lowercasing, punctuation removal, stopword removal, tokenization)
3. Feature extraction using TF-IDF
4. Train-test split (70% training, 30% testing)
5. Model training using Logistic Regression
6. Performance evaluation using standard metrics

## Model Evaluation
Accuracy   : 0.9503588516746412  
Precision  : 0.9657534246575342  
Recall     : 0.6438356164383562  
F1 Score   : 0.7726027397260274  

## Libraries Used
Python 3.x  
pandas, numpy  
scikit-learn  
nltk  
matplotlib, seaborn  
joblib

## How to Run
1. Clone the repository
2. Create and activate virtual environment
3. Install dependencies using pip install -r requirements.txt
4. Open Jupyter Notebook and run all cells

## Conclusion
Logistic Regression with TF-IDF features achieved high accuracy and precision in spam
detection, demonstrating effectiveness for real-world applications.
