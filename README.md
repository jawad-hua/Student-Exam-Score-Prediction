🎓 Student Exam Score Prediction using Machine Learning

📌 Project Overview

This project focuses on predicting student exam performance using Machine Learning techniques. The objective is to analyze how academic habits, personal factors, and learning environment influence student performance.

The project follows a complete Machine Learning workflow including data preprocessing, feature engineering, model training, evaluation, and interpretation.

---

🎯 Problem Statement

Student academic performance depends on multiple factors such as study time, attendance, motivation, and previous academic history.

The main goal of this project is:

To build a machine learning model that can predict student exam scores based on academic and behavioral features.

---

📊 Dataset Description

The dataset contains various academic and lifestyle attributes of students.

Features include:

- Hours Studied
- Attendance
- Previous Scores
- Motivation Level
- Teacher Quality
- Family Income
- Internet Access
- Extracurricular Activities
- Sleep Hours
- School Type
- Physical Activity

Target Variable:

Exam_Score → Continuous numerical value (Regression Problem)

---

⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

🧠 Machine Learning Approach

The following steps were performed:

1 Data Preprocessing

- Dataset inspection
- Data type verification
- Categorical feature encoding
- Feature selection

2 Exploratory Data Analysis (EDA)

- Score distribution analysis
- Feature relationships
- Correlation understanding

3 Feature Engineering

- One Hot Encoding for categorical variables
- Feature separation (X and y)

4 Model Training

Random Forest Regressor was used because:

- Handles nonlinear relationships
- Robust to noise
- Works well with mixed data types
- Provides feature importance

5 Model Evaluation

Model performance was evaluated using:

R² Score → Measures prediction quality

MSE → Measures prediction error

---

📈 Model Performance

Metric| Value
R² Score| 0.66
Model Type| Random Forest Regressor
Problem Type| Regression

Interpretation:

The model explains approximately 66% of the variance in student exam scores, which indicates good predictive capability for this dataset.

---

📊 Key Insights

Important factors affecting exam performance:

- Previous academic performance
- Study hours
- Attendance consistency
- Motivation level

These features showed the highest importance in the Random Forest model.

---

📷 Visual Results

Actual vs Predicted Scores

![Prediction](images/actual%20vs%20predicted.png)
Feature Importance

![Prediction](images/features%20importances.png)

---

🔮 Future Improvements

Possible improvements include:

- Hyperparameter tuning
- Cross validation
- Trying Gradient Boosting models
- Feature scaling experiments
- Advanced feature engineering
- Model comparison

---

📁 Project Structure

student-exam-score-prediction-ml

dataset/ → dataset file
notebook/ → ML notebook
images/ → visual outputs
README.md → project documentation
requirements.txt → dependencies

---

🚀 How to Run This Project

1 Clone repository:

git clone (your repo link)

2 Install dependencies:

pip install -r requirements.txt

3 Run notebook:

Open notebook in Jupyter or Kaggle.

---

👨‍💻 Author

Jawad

Beginner Machine Learning Enthusiast
Learning Data Science and AI fundamentals.

---

⭐ Project Status

Completed (Beginner ML Project)

---

📜 License

This project is open-source and available for learning purposes.