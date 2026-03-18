# 💳 Online Payment Fraud Detection using Machine Learning

## 📌 Project Overview

Online payments are increasing rapidly, but fraud is also rising.
This project uses Machine Learning to detect fraudulent transactions and improve payment security.

👉 The model predicts whether a transaction is **fraud (1)** or **normal (0)**.

---

## 🎯 Objective

* Detect fraudulent online transactions
* Improve financial security
* Build a reliable ML model

---

## 📊 Dataset Information

The dataset contains transaction details like:

* `step` → time unit
* `type` → transaction type
* `amount` → transaction amount
* `oldbalanceOrg`, `newbalanceOrg`
* `oldbalanceDest`, `newbalanceDest`
* `isFraud` → target variable

👉 Dataset helps identify patterns between normal and fraud transactions 

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib / Seaborn
* Scikit-learn
* XGBoost

---

## 🔍 Project Workflow

### 1️⃣ Data Loading

* Dataset loaded using pandas

### 2️⃣ Data Analysis (EDA)

* Checked missing values
* Analyzed fraud vs normal transactions
* Used visualization

### 3️⃣ Data Preprocessing

* Removed unnecessary columns
* One-hot encoding
* Feature engineering
* Train-test split

### 4️⃣ Model Building

* Used **XGBoost Classifier**
* Handles imbalanced data efficiently

### 5️⃣ Model Evaluation

* Accuracy: **99.96%** 

---

## 📈 Result

* Model successfully detects fraudulent transactions
* High accuracy achieved

---

## 🚀 Future Improvements

* Use SHAP for explainability
* Try Deep Learning (LSTM)
* Deploy as API
* Add more features (IP, location, device)

---

## 📂 Project Files

* 📓 Jupyter Notebook (model implementation)
* 📄 Project Report (PDF)
* 🚫 Dataset (excluded due to large size)

---

## ⚠️ Note

Dataset is not uploaded due to GitHub size limit (>100MB).
You can download or link dataset from external sources.

---

## 👩‍💻 Author

Dhanashree Kamble
