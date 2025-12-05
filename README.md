# 🏦 Bank Deposit Classifier – Term Deposit Subscription Prediction (Binary Classification)

This project focuses on predicting whether a customer will subscribe to a **term deposit** based on demographic details and previous marketing interactions. The goal is to support banks in targeting potential customers efficiently and improving campaign success rates.

---

## 🎯 Objective

To build a predictive machine learning model that classifies customers into:
- **YES** – likely to subscribe to a term deposit
- **NO** – not likely to subscribe

This helps banks reduce campaign costs and focus efforts on high-conversion customers.

---

## 📂 Dataset Description

Source: Kaggle – *Banking Dataset Classification*  
Files used:
- `new_train.csv`
- `new_test.csv`

Dataset contains structured/tabular features such as:
- Age, Job, Marital Status, Education  
- Credit history, Balance, Loan Info  
- Contact type & communication method  
- Previous marketing campaign outcomes  
- Duration & frequency of marketing calls  

📌 **Target Variable:** Customer subscription decision (Binary: `yes` / `no`)


---

## 🛠 Tech Stack Used

- **Python**
- **Scikit-learn**
- **XGBoost**, **LightGBM**, **CatBoost**
- **Imbalanced-learn** (SMOTE / ADASYN)
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **SHAP** for explainable AI

---

## 🔍 Exploratory Data Analysis (EDA)

Key insights:
- Imbalanced dataset → fewer customers say "yes"
- Feature relationships analyzed using correlation charts
- Missing values and duplicates validated
- Visualizations such as bar charts, histograms, heatmaps

---

## ⚙️ Model Training

Machine learning models evaluated:
- Logistic Regression  
- Random Forest  
- Gradient Boosting / AdaBoost / Extra Trees  
- Support Vector Classifier  
- K-Nearest Neighbors  
- **XGBoost**
- **LightGBM**
- **CatBoost**

📌 Class imbalance handled using:
- SMOTE, ADASYN, and SMOTE-Tomek techniques

✔ Performance improved using:
- Hyperparameter tuning (GridSearchCV, RandomSearchCV)
- Stratified K-Fold Cross Validation

---

## 📈 Evaluation Metrics

Metrics used to avoid accuracy trap on imbalanced data:

- **ROC-AUC Score**
- **F1-Score**
- Precision, Recall
- Classification Report
- Confusion Matrix
- Precision-Recall Curve

---

## 🧠 Model Explainability

Used **SHAP** to:
- Identify most influential features
- Interpret positive and negative drivers
- Increase model transparency for business usage

---

## 🏆 Results

- Best performing model selected based on **highest ROC-AUC & F1-Score**
- Explainability insights assist in **targeted marketing strategy**
- Improved customer conversion potential for campaigns

> Final trained models and evaluation outputs are available in the `models/` and `results/` directories.

---

## 🔮 Future Enhancements

- Deploy model using FastAPI or Streamlit for real-time predictions
- Probability-based lead ranking for campaign prioritization
- AutoML for further performance improvement

---

## 📜 License

This project is open-source and free for educational and research purposes.

---

## 🙌 Acknowledgements

- Kaggle data contributors  
- Scikit-learn, XGBoost, LightGBM, CatBoost communities  


## 🧠 Project Workflow

