🏠 Project Overview

This project predicts house prices using Machine Learning based on various housing features such as crime rate, number of rooms, property tax rate, accessibility to highways, and more.

The model is trained on the Boston Housing Dataset and uses the XGBoost Regressor, a powerful ensemble learning algorithm known for its high prediction accuracy.

🎯 Objective

To build a regression model that can accurately estimate house prices based on housing-related attributes.

📊 Dataset

The project uses the Boston Housing Dataset, which contains information about housing areas and their corresponding median house values.

Features Include:
CRIM – Per capita crime rate
ZN – Residential land zoned proportion
INDUS – Non-retail business acres proportion
CHAS – Charles River dummy variable
NOX – Nitric oxide concentration
RM – Average number of rooms per dwelling
AGE – Proportion of owner-occupied units built before 1940
DIS – Distance to employment centers
RAD – Accessibility to radial highways
TAX – Property tax rate
PTRATIO – Pupil-teacher ratio
B – Proportion of Black population (original dataset definition)
LSTAT – Percentage of lower-status population
MEDV – Median house value (Target Variable)
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
XGBoost
📈 Project Workflow
1. Data Loading

The dataset is loaded using Pandas.

2. Data Exploration
View dataset structure
Check missing values
Generate statistical summaries
3. Correlation Analysis

A heatmap is created to visualize relationships between features and identify important predictors.

4. Feature Selection
Input Features → All columns except MEDV
Target Variable → MEDV
5. Train-Test Split

Dataset is divided into:

80% Training Data
20% Testing Data
6. Model Training

An XGBoost Regressor is trained on the training dataset.

7. Model Evaluation

Performance is measured using:

R² Score
Mean Absolute Error (MAE)
🚀 Model Used
XGBoost Regressor

XGBoost (Extreme Gradient Boosting) is an optimized gradient boosting algorithm that:

Handles complex relationships effectively
Provides high prediction accuracy
Reduces overfitting through regularization
Works efficiently on structured/tabular data
📋 Evaluation Metrics
R² Score

Measures how well the model explains the variance in house prices.

Value close to 1 → Excellent fit
Value close to 0 → Poor fit
Mean Absolute Error (MAE)

Measures the average prediction error.

Lower MAE indicates better predictions.
📂 Project Structure
House-Price-Prediction/
│
├── HOUSE_PRICE_PRED.ipynb
├── boston_house_prices.csv
├── README.md
└── requirements.txt
▶️ How to Run
Clone the repository
git clone <repository-url>
Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
Run the Jupyter Notebook
jupyter notebook HOUSE_PRICE_PRED.ipynb
🔮 Future Improvements
Hyperparameter tuning
Feature engineering
Cross-validation
Deployment using Flask/FastAPI
Interactive web interface for predictions
