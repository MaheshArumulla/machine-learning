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
📉 Model Evaluation

Metrics used:

R² Score
Mean Squared Error (MSE)
Root Mean Squared Error (RMSE)
from sklearn.metrics import r2_score

r2_score(y_test, predictions)
📷 Visualization

The project includes:

Scatter plot of study hours vs scores
Regression line showing the relationship between input and output
▶️ How to Run
Clone the repository
git clone https://github.com/your-username/student-study-hours-prediction.git
Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn
Run the notebook
jupyter notebook Student_study_hours.ipynb
📁 Project Structure
Student-Study-Hours-Prediction/
│
├── Student_study_hours.ipynb
├── Student study hours.csv
├── README.md
└── requirements.txt
🎯 Learning Outcomes

Through this project, I learned:

Data preprocessing with Pandas
Train-test split methodology
Simple Linear Regression
Model evaluation techniques
Data visualization using Matplotlib
Machine Learning workflow using Scikit-learn
👨‍💻 Author

Mahesh Arumulla

B.Sc Data Science Graduate
Interested in Data Science, Machine Learning, and AI
⭐ Future Improvements
Add multiple features for prediction
Compare different regression algorithms
Deploy the model using Streamlit or Flask
Build an interactive web application

If you found this project useful, please consider giving it a ⭐ on GitHub.


For GitHub, I also recommend adding a `requirements.txt` file:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn

This will make your repository look more professional and easier for recruiters to review.
