# 📊 End-to-End Telco Customer Churn EDA & Preprocessing

This project focuses on cleaning messy real-world data, handling missing values, performing Exploratory Data Analysis (EDA), engineering features, and resolving class imbalance using **SMOTE**. Finally, ML models were built to predict customer churn.

## 🛠️ Key Steps Completed:
- **Data Cleaning:** Handled missing values in `TotalCharges` and converted data types.
- **Categorical Encoding:** Applied One-Hot Encoding for multi-class features.
- **Feature Scaling:** Scaled numerical variables using `StandardScaler`.
- **Handling Class Imbalance:** Applied **SMOTE** on the training dataset to resolve 80:20 class imbalance.
- **Model Training:** Built and evaluated **Logistic Regression** and **Random Forest Classifier**.

## 🚀 How to Run locally:
1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open `eda_processing.ipynb` in VS Code and run all cells.