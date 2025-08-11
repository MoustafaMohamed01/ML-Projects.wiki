# Projects Documentation

This page contains detailed documentation for each machine learning project in the **ML-Projects** repository.

---

## 1. Sonar Object Classification
**Goal:** Classify sonar signals as **Rock** or **Mine**.  
**Type:** Binary Classification  
**Algorithms:** Logistic Regression, SVM, KNN, Decision Tree, Random Forest, Naive Bayes, Gradient Boosting  
**Dataset:** [UCI Sonar Dataset](https://archive.ics.uci.edu/ml/datasets/connectionist+bench/sonar)  
**Libraries:** `scikit-learn`, `pandas`, `numpy`, `matplotlib`, `seaborn`  
**Highlights:**
- Feature scaling using `StandardScaler`
- Principal Component Analysis (PCA) for visualization
- Comparison of 7 different classifiers
- Achieved **90.48% accuracy** with KNN
- Dark-themed plots for visual clarity  
**Notebook:** [View Notebook](../sonar-object-classification/sonar_object_classification.ipynb)

---

## 2. Car Price Prediction
**Goal:** Predict used car prices with **Linear Regression** and provide an interactive UI.  
**Type:** Regression  
**Algorithm:** Linear Regression  
**Libraries:** `scikit-learn`, `pandas`, `numpy`, `streamlit`, `pickle`  
**Highlights:**
- Comprehensive feature engineering and cleaning
- Interactive prediction with a **Streamlit** web app
- Modular code structure for maintainability  
**Notebook:** [View Notebook](../Car-Price-Prediction/model_1/Car_Price_Prediction.ipynb)  
**App:** [Streamlit App](../Car-Price-Prediction/model_1/app.py)

---

## 3. Diabetes Prediction
**Goal:** Predict diabetes risk from medical measurements.  
**Type:** Binary Classification  
**Algorithms:** SVM, Logistic Regression, Random Forest, Decision Tree  
**Dataset:** Pima Indians Diabetes Dataset  
**Highlights:**
- Dark-mode visualizations
- Model comparison with multiple classifiers
- User input prediction functionality  
**Notebook:** [View Notebook](../diabetes-prediction/diabetes_prediction.ipynb)

---

## 4. Credit Card Fraud Detection
**Goal:** Detect fraudulent transactions from credit card data.  
**Type:** Anomaly Detection / Binary Classification  
**Algorithms:** XGBoost, Logistic Regression, SVM, Random Forest, KNN  
**Libraries:** `scikit-learn`, `xgboost`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `DataCmp`  
**Highlights:**
- EDA with **DataCmp** (custom EDA library)
- Handling class imbalance
- XGBoost achieved **99.96% accuracy**
- Model exported for deployment  
**Notebook:** [View Notebook](../creditcard-fraud-detector/credit_fraud_detection.ipynb)

---

## 5. Laptop Price Prediction
**Goal:** Predict laptop prices based on hardware specs.  
**Type:** Regression  
**Algorithms:** Random Forest, XGBoost, Linear Regression, etc.  
**Libraries:** `scikit-learn`, `pandas`, `numpy`, `streamlit`  
**Highlights:**
- Rich exploratory data analysis and feature engineering
- Modular scripts for maintainability
- Deployment-ready **Streamlit** app  
**Notebook:** [View Notebook](../laptop-price-prediction/laptop_price_prediction.ipynb)  
**App:** [Streamlit App](../laptop-price-prediction/streamlit_app/app.py)

---

## 6. Stock Price Prediction
**Goal:** Predict next-day stock price movement (Up/Down).  
**Type:** Binary Classification  
**Algorithms:** SVM, Random Forest, KNN, XGBoost  
**Highlights:**
- Financial feature engineering
- Accuracy heatmap for algorithm comparison
- GridSearchCV for hyperparameter tuning  
**Notebook:** [View Notebook](../stock-price-prediction/stock_price_prediction.ipynb)

---

## 7. Loan Status Prediction
**Goal:** Predict whether a loan application will be approved.  
**Type:** Binary Classification  
**Algorithm:** Support Vector Machine (Linear Kernel)  
**Highlights:**
- Missing value handling and categorical encoding
- Clean data visualizations
- High accuracy on test data  
**Notebook:** [View Notebook](../loan-status-prediction/loan_status_model.ipynb)