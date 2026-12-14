# 📱 Phone Addiction Prediction System

### Machine Learning | Random Forest Regression | Streamlit

## Project Overview
This project predicts phone addiction levels (0–10) based on smartphone usage patterns and lifestyle habits using Machine Learning.

## Objectives
- Analyze smartphone usage patterns.
- Identify factors influencing phone addiction.
- Build and evaluate regression models.
- Predict addiction levels using the best-performing model.
- Deploy the model using Streamlit.

## Technologies Used
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Streamlit
- Joblib

## Project Workflow
1. Data Loading and Understanding
2. Data Cleaning and Exploratory Data Analysis
3. Data Preprocessing
4. Feature Engineering and Selection
5. Train-Test Split
6. Model Building and Comparison
7. Hyperparameter Tuning using GridSearchCV
8. Model Evaluation
9. Streamlit Deployment

## Models Implemented
- Linear Regression
- Decision Tree Regression
- Random Forest Regression
- Gradient Boosting Regression

# Best Model: Random Forest Regression

## Model Performance

| Metric | Score |
|---|---:|
| R² Score | 95.72% |
| MAE | 0.1885 |
| MSE | 0.1102 |
| RMSE | 0.3319 |

Key Insights
- Daily Usage Hours is the most important feature (41.34%).
- Social media and gaming usage also influence predictions.
- Random Forest achieved the best test performance among the compared models.
Deployment
The trained model was saved using Joblib and deployed through a Streamlit web application for interactive phone addiction predictions.

 # Project Structure
```text
Phone-Addiction-Prediction/
│
├── Machine_Learning_Final_Project.ipynb
├── app.py
├── phone_addiction_dataset.csv
├── model.pkl
├── requirements.txt
└── README.md
```
Note: Update the filenames above if your actual repository structure differs.*

# Conclusion
This project provided practical experience in the complete Machine Learning lifecycle, from data preprocessing and model development to evaluation and deployment. It aims to encourage awareness of smartphone usage and healthier digital habits.

---

# Developed as a Machine Learning Final Project.
