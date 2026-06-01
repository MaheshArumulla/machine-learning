# machine-learning
# Student Study Hours Prediction

## 📌 Project Overview
This project uses **Simple Linear Regression** to predict student exam scores based on the number of hours they study. The goal is to understand the relationship between study time and academic performance using Machine Learning.

## 🚀 Features
- Data loading and preprocessing using Pandas
- Train-test data splitting
- Data visualization with Matplotlib
- Simple Linear Regression model training
- Prediction of student scores
- Model evaluation using:
  - R² Score
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
- Visualization of regression line and training data

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 📂 Dataset
The dataset contains:
- **Hours** → Number of study hours
- **Scores** → Student exam scores

Example:

| Hours | Scores |
|--------|---------|
| 2.5 | 21 |
| 5.1 | 47 |
| 3.2 | 27 |
| 8.5 | 75 |

## 📊 Project Workflow

1. Load the dataset
2. Select input (Hours) and target (Scores)
3. Split data into training and testing sets
4. Train a Linear Regression model
5. Predict scores
6. Evaluate model performance
7. Visualize results

## 📈 Model Training

```python
from sklearn.linear_model import LinearRegression

reg = LinearRegression()
reg.fit(X_train, y_train)
