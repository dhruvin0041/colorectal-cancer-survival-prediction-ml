# 📌 Colorectal Cancer Survival Prediction using Machine Learning

An end-to-end Machine Learning project focused on predicting colorectal cancer survival using clinical and demographic patient data.

---

## 📖 Overview
Colorectal cancer is one of the leading causes of cancer-related deaths worldwide. Early prediction of patient survival can assist healthcare professionals in making better treatment decisions and improving patient outcomes.

This project leverages **Machine Learning (Logistic Regression)** to predict whether a patient is likely to survive based on demographic, clinical, and lifestyle factors.

The model is trained on a large healthcare dataset containing approximately **90,000 patient records** with multiple medical attributes.

---

## 🎯 Project Objective

The primary goals of this project are to:

✅ Analyze patient data  
✅ Identify factors influencing survival  
✅ Build a predictive ML model  
✅ Evaluate model performance  
✅ Extract meaningful insights from healthcare data  

---

## 📊 Dataset Information

The dataset includes important patient attributes such as:

- Age, Gender, Race  
- BMI and Physical Activity  
- Smoking and Alcohol Consumption  
- Cancer Stage at Diagnosis  
- Treatment Access  
- Surgery / Chemotherapy / Radiotherapy  
- Insurance Coverage  
- Recurrence Status  
- Follow-up Adherence  

**Target Variable:**  
👉 `Survival_Status` — Predicts whether the patient **Survived** or is **Deceased**.

---

## ⚙️ Tech Stack

**Programming Language:** Python  
**Environment:** Jupyter Notebook (Anaconda)

**Libraries Used:**
- Pandas  
- NumPy  
- Seaborn  
- Matplotlib  
- Scikit-learn  

---

## 🔬 Machine Learning Workflow

### ✔ Data Preprocessing
- Removed unnecessary identifiers  
- Handled missing values using:
  - Median (numerical features)  
  - Mode (categorical features)  
- Encoded categorical variables using **Label Encoding**  
- Standardized features with **StandardScaler**

---

### ✔ Exploratory Data Analysis
- Survival distribution visualization  
- Correlation heatmap  
- Statistical summaries  

**Key Observation:**  
The dataset shows a class imbalance with more survivors than deceased patients.

---

### ✔ Model Used
## 👉 Logistic Regression

Chosen because it is:

✅ Interpretable  
✅ Efficient  
✅ Strong baseline for classification problems  
✅ Widely used in healthcare predictions  

To address class imbalance: class_weight = 'balanced' was applied.

---

## 📈 Model Performance

**Baseline accuracy achieved using Logistic Regression.**

### Classification Insights:
- The model demonstrates stronger precision when predicting survivors.
- Results indicate opportunities for improvement through feature engineering and advanced algorithms.

👉 This project establishes a solid baseline for future enhancements.

---

## 🔎 Feature Importance Insights

Some of the most influential predictors included:

- Treatment Access  
- Surgery Received  
- Follow-up Adherence  
- Family History  
- Socioeconomic Status  
- BMI  

These factors closely align with real-world healthcare research.

---

## 🚀 Future Improvements

This project can be enhanced by:

✅ Trying advanced algorithms:
- Random Forest  
- XGBoost  
- Gradient Boosting  

✅ Performing hyperparameter tuning  

✅ Applying SMOTE for improved imbalance handling  

✅ Using feature selection techniques  

✅ Deploying the model as a web application  

---

## 📂 Project Structure

colorectal-cancer-survival-prediction-ml
│
├── Cancer_Prediction.ipynb
├── README.md 
└── colorectal_cancer_prediction.csv

---

## 💡 Key Learning Outcomes

✔ Built a complete end-to-end ML pipeline  
✔ Performed healthcare data analysis  
✔ Applied feature preprocessing techniques  
✔ Handled imbalanced datasets  
✔ Evaluated classification models  
✔ Generated actionable insights from data  

---

## 👨‍💻 Author

**Dhruvin Katrodiya**

If you found this project useful or interesting, feel free to ⭐ the repository!

---

## ⭐ Why This Project Stands Out

Unlike basic ML projects, this work emphasizes:

✅ Real-world healthcare application  
✅ Large dataset  
✅ Structured ML workflow  
✅ Insight-driven analysis  

Making it highly relevant for **Data Science and Machine Learning roles**.
