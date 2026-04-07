# customer-churn-prediction-ml
End-to-end ML pipeline for customer churn prediction using XGBoost, Random Forest, and SMOTE# Customer Churn Prediction

## 📌 Overview
Built an end-to-end machine learning pipeline to predict customer churn using classification models.

## 📊 Dataset
- 7,043 samples
- 21 features
- Includes categorical and numerical data

## ⚙️ Techniques Used
- Data Cleaning & Preprocessing
- Categorical Encoding
- SMOTE (handling class imbalance)
- Model Training (Decision Tree, Random Forest, XGBoost, ANN)
- 5-Fold Cross Validation

## 📈 Results

| Model          | Accuracy |
|---------------|--------|
| Decision Tree | 78%    |
| Random Forest | 84%    |
| XGBoost       | 83%    |
| ANN           | 77%    |

## 🧠 Key Insights
- Random Forest performed best with 84% accuracy
- SMOTE significantly improved recall for minority class

## 🚀 Tech Stack
Python, Pandas, Scikit-learn, XGBoost, TensorFlow/Keras

## 📂 Project Structure
- churn_prediction.ipynb
