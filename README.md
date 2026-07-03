# 🩺 Diabetes Prediction using Machine Learning

## 📌 Project Overview

This project predicts whether a person is diabetic or non-diabetic using Machine Learning. The model is trained on the Pima Indians Diabetes Dataset and uses health-related features such as glucose level, BMI, blood pressure, insulin level, age, and family history to make predictions.

The objective of this project is to understand the complete machine learning workflow, from data preprocessing to model training and prediction.

---

## 📂 Dataset

Dataset: Pima Indians Diabetes Dataset

### Features

- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age

### Target

- 0 → Non-Diabetic
- 1 → Diabetic

---

## 🛠 Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

---

## 📈 Project Workflow

### 1. Data Collection
Loaded the diabetes dataset into a Pandas DataFrame.

### 2. Data Exploration
Performed basic analysis using:

- Dataset shape
- Data types
- Statistical summary
- Class distribution
- Feature-wise mean values grouped by Outcome

### 3. Data Preprocessing

- Separated features (X) and target variable (Y)
- Standardized feature values using StandardScaler
- Split the dataset into training and testing sets

### 4. Model Building

Trained a Support Vector Machine (SVM) classifier with a linear kernel.

### 5. Model Evaluation

Evaluated model performance using accuracy score.

Training Accuracy: **78.66%**

Test Accuracy: **77.27%**

### 6. Prediction

Used the trained model to predict whether a new patient is diabetic or non-diabetic based on input health parameters.

---

## 📁 Project Structure

```
Diabetes-Prediction/
│
├── diabetes.csv
├── diabetes_prediction.ipynb
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run

1. Clone the repository
2. Install required libraries

```
pip install -r requirements.txt
```

3. Open the notebook

```
Kaggle notebook
```

4. Run all cells.

---

## 🎯 Learning Outcomes

- Data preprocessing using Pandas
- Feature scaling using StandardScaler
- Train-Test Split
- Building a classification model using Support Vector Machine
- Evaluating machine learning models
- Making predictions on new data

---

## 📌 Future Improvements

- Compare multiple classification algorithms
- Hyperparameter tuning
- Add confusion matrix and classification report
- Deploy the model using Streamlit
