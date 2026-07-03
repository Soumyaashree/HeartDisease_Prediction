 Heart Disease Prediction using Machine Learning

📌 Project Overview

Heart Disease Prediction is a Machine Learning project developed to predict whether a patient is likely to have heart disease based on clinical and medical attributes.

This project uses multiple machine learning algorithms and compares their performance to identify the most accurate predictive model.

The goal is to assist in early diagnosis and improve healthcare decision-making through data-driven predictions.

---

🎯 Objective

To build an intelligent predictive model that can analyze patient health parameters and determine the probability of heart disease.

---

❓ Problem Statement

Heart disease is one of the leading causes of death worldwide. Early detection can significantly improve treatment outcomes and reduce mortality.

Using patient medical records such as cholesterol levels, blood pressure, age, and heart rate, machine learning models can help predict the presence of heart disease.

---

📂 Dataset

This project uses the UCI Heart Disease Dataset.

The dataset contains patient medical information such as:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate Achieved
- Exercise Induced Angina
- ST Depression
- Slope of Peak Exercise ST Segment
- Number of Major Vessels
- Thalassemia
- Target (Heart Disease Presence)

Target Variable

- 0 → No Heart Disease
- 1 → Heart Disease Present

---

🛠 Technologies Used

Programming Language

- Python

Libraries

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- TensorFlow / Keras

---

📊 Project Workflow

1. Data Collection

Collected heart disease dataset containing patient clinical records.

2. Data Preprocessing

Performed:

- Missing value checking
- Feature scaling
- Data cleaning
- Train-test splitting

3. Exploratory Data Analysis (EDA)

Visualized:

- Feature distributions
- Target class balance
- Correlation between variables

4. Model Building

Trained multiple machine learning models.

5. Model Evaluation

Compared models using performance metrics.

---

🤖 Machine Learning Models Used

Logistic Regression

Used as a baseline classification model.

Random Forest Classifier

Used for robust ensemble-based prediction.

K-Nearest Neighbors (KNN)

Distance-based classification algorithm.

XGBoost

Gradient boosting model for high accuracy.

Deep Neural Network (DNN)

Neural network-based predictive model.

---

📈 Evaluation Metrics

The following metrics were used:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report
- Cross Validation Score

---

📉 Visualizations Included

This project contains various plots such as:

- Target Distribution Graph
- Correlation Heatmap
- Confusion Matrix
- Feature Importance Plot
- Model Comparison Graph

---

🚀 How to Run the Project

Step 1: Clone Repository

git clone <your-github-repository-link>

Step 2: Move into Project Folder

cd heart-disease-prediction

Step 3: Install Dependencies

pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow jupyter

Step 4: Launch Jupyter Notebook

jupyter notebook

Step 5: Open Notebook

Open:

Heart Disease Prediction-1.ipynb

Run all cells sequentially.

---

## 📁 Project Structure

```bash
Heart-Disease-Prediction/
│
├── Heart Disease Prediction-1.ipynb   # Main ML notebook
├── README.md                          # Project documentation          
├── heart.csv                          # Dataset        
└── requirements.txt                   # Dependencies
```
---

## ⭐ Key Features

- ✅ Predicts heart disease risk
- ✅ Performs complete data analysis
- ✅ Uses multiple ML algorithms
- ✅ Compares model performance
- ✅ Provides visual representation of results

---

🔮 Future Improvements

- Deploy as web application using Flask / Streamlit
- Improve accuracy with hyperparameter tuning
- Add real-time patient input interface
- Use larger medical datasets

---

📜 License

This project is for educational and research purposes.
