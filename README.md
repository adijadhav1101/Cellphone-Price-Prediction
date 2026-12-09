# Cellphone Price Range Prediction

## Project Overview
This project predicts the price range of a mobile phone based on its hardware specifications and features using Machine Learning classification algorithms.

## Problem Statement
The objective is to classify mobile phones into four price categories:
- 0: Low Cost
- 1: Medium Cost
- 2: High Cost
- 3: Very High Cost

## Dataset
The dataset contains mobile phone specifications such as:
- Battery Power
- RAM
- Internal Memory
- Pixel Height and Width
- Mobile Weight
- Number of Cores
- Connectivity Features

## Machine Learning Models
The following models were evaluated:
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors
- Support Vector Machine

## Final Model
Tuned Logistic Regression using GridSearchCV.

## Model Performance
- Test Accuracy: 97.5%
- Precision: 97.52%
- Recall: 97.5%
- F1 Score: 97.5%
- Best Cross-Validation Accuracy: 96.31%

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib
- Streamlit

## Project Files
- PRCP-1009_Cellphone_Price_Prediction.ipynb
- datasets_11167_15520_train.csv
- final_cellphone_price_model.pkl
- requirements.txt
- README.md

## How to Run the Project

Install dependencies:

    pip install -r requirements.txt

Load the saved model using Joblib:

    import joblib
    model = joblib.load("final_cellphone_price_model.pkl")

## Conclusion
The tuned Logistic Regression model achieved 97.5% test accuracy and demonstrated strong performance in classifying cellphone price ranges.