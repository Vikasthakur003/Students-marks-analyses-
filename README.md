# Students-marks-analyses-
It is a project that predict marks based on "study hours" and "Attendance" 
# 📊 Student Score Prediction using Linear Regression

This project demonstrates a **simple Machine Learning model** that predicts a student's **score** based on:

* ⏱️ Study Hours
* 🏫 Attendance Percentage

The model is built using **Python** and **Scikit-learn** with a small sample dataset for learning and demonstration purposes.

---

## 🚀 Features

* Uses **Multiple Linear Regression**
* Accepts **user input** for prediction
* Evaluates model using:

  * Mean Absolute Error (MAE)
  * Mean Squared Error (MSE)
  * R² Score
* Beginner-friendly and well-structured

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Scikit-learn

---

## 📂 Dataset Description

| Hours | Attendance | Score |
| ----: | ---------: | ----: |
|     1 |         60 |    35 |
|     2 |         65 |    40 |
|     3 |         70 |    50 |
|     4 |         75 |    60 |
|     5 |         80 |    70 |
|     6 |         85 |    80 |
|     7 |         90 |    85 |

---

## ⚙️ How the Model Works

1. The dataset is split into **training (70%)** and **testing (30%)** data.
2. A **Linear Regression model** is trained on the training data.
3. The model predicts scores for test data.
4. Performance is evaluated using MAE, MSE, and R² score.
5. The user can input new values for **Hours** and **Attendance** to get a predicted score.

---

## ▶️ How to Run the Project

1. Clone the repository

   ```bash
   git clone https://github.com/your-username/student-score-prediction.git
   ```

2. Install required libraries

   ```bash
   pip install pandas numpy scikit-learn
   ```

3. Run the Python file

   ```bash
   python main.py
   ```

4. Enter inputs when prompted:

   ```
   Enter the hours you study : 5
   Enter the attendance : 80
   ```

---

## 📈 Sample Output

```
Prediction : 72.58
Mean Absolute Error : 2.31
Mean Squared Error  : 6.12
R2 Score            : 0.95
```

---

## 🧠 Machine Learning Concepts Used

* Supervised Learning
* Multiple Linear Regression
* Model Evaluation Metrics

---

## 🎯 Learning Outcome

This project is ideal for:

* BCA / MCA students
* Beginners in Machine Learning
* Understanding regression and evaluation metrics

---

## 📌 Future Improvements

* Use a larger real-world dataset
* Add data visualization (matplotlib)
* Build a web interface using Flask or Streamlit

---

## 👨‍💻 Author

**Vikas Thakur**
BCA / MCA | Machine Learning Enthusiast

---

⭐ If you like this project, don't forget to **star the repository**!
