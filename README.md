End-to-end ML project predicting passenger transport outcomes using Python, EDA, feature engineering, and classification models.
# 🚀 Spaceship Titanic — Machine Learning Classification Project

## 📌 Project Overview

The **Spaceship Titanic** project is an end-to-end **machine learning classification** solution that predicts whether a passenger was **transported to another dimension** after the Spaceship Titanic anomaly.

This project demonstrates the complete data science lifecycle — from raw data cleaning to feature engineering, model training, evaluation, and final prediction generation.

> **Goal:** Predict the target variable `Transported` (True / False) using passenger demographic, travel, and spending behavior data.

---

## 🧠 Problem Statement

Given structured passenger data, build a robust ML model that accurately classifies whether a passenger was transported.

This is a **binary classification problem**, commonly seen in real-world analytics and ML-driven decision systems.

---

## 🗂 Dataset Information

The dataset consists of passenger-level information split into training and test sets.

### 🔑 Key Features

* **PassengerId** – Unique passenger identifier
* **HomePlanet** – Planet of origin
* **CryoSleep** – Whether the passenger was in suspended animation
* **Cabin** – Cabin number (Deck / Number / Side)
* **Destination** – Final destination
* **Age** – Passenger age
* **VIP** – VIP service status
* **RoomService, FoodCourt, ShoppingMall, Spa, VRDeck** – Onboard spending details
* **Name** – Passenger name

### 🎯 Target Variable

* **Transported** – `True` if the passenger was transported to another dimension, otherwise `False`

---

## 🛠 Tech Stack

* **Language:** Python 🐍
* **Libraries:**

  * NumPy
  * Pandas
  * Matplotlib
  * Seaborn
  * Scikit-learn
* **Environment:** Jupyter Notebook

---

## ⚙️ Project Workflow

1. **Data Loading & Inspection**
2. **Exploratory Data Analysis (EDA)**

   * Missing value analysis
   * Distribution & correlation analysis
3. **Data Cleaning & Preprocessing**

   * Handling missing values
   * Encoding categorical features
   * Feature transformation
4. **Feature Engineering**

   * Cabin feature splitting
   * Total spending calculation     
5. **Model Evaluation**

   * Accuracy
   * Confusion Matrix
   * Cross-validation
6. **Prediction & Submission File Generation**

---

## 📊 Model Performance

* Achieved strong classification accuracy on validation data
* Model generalizes well on unseen test data

> Exact performance metrics can be found inside the notebook.

---

## 📁 Project Structure

```bash
├── train.csv
├── test.csv
├── spaceship_titanic_submission.csv
├── Spaceship_Titanic.ipynb
└── README.md
```

---

## 🖼 Screenshots

* EDA visualizations
* Feature importance

  <img width="1426" height="742" alt="1" src="https://github.com/user-attachments/assets/20d7478d-2838-442e-a7d1-91866bc6f51b" />
  <img width="1050" height="770" alt="1 1" src="https://github.com/user-attachments/assets/fb3f9cc8-7097-45c4-825e-36d555f09bde" />
  <img width="916" height="768" alt="1 2" src="https://github.com/user-attachments/assets/6e117c4f-04b2-4165-9451-7fad848c17ac" />
  <img width="1460" height="408" alt="1 3" src="https://github.com/user-attachments/assets/eb3de091-3200-48af-be54-38b460f2c733" />
  <img width="929" height="320" alt="1 4" src="https://github.com/user-attachments/assets/0abe90d9-849d-417e-a218-37d91f25449e" />


---

## 🎯 Key Learnings

* End-to-end ML pipeline development
* Handling real-world missing and noisy data
* Feature engineering impact on model performance
* Practical classification modeling experience

---

## 📌 Future Improvements

* Try advanced ensemble models (XGBoost, LightGBM)
* Feature selection automation
* Model deployment using Flask / FastAPI

---

## 👤 Author

**Vipul Gupta**
Aspiring Data Analyst | Machine Learning Enthusiast

---

⭐ If you found this project helpful, feel free to give it a star!
