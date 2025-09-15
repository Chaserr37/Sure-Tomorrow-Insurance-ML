# Sure-Tomorrow-Insurance-ML

## Project Description
The Sure Tomorrow insurance company wanted to explore how Machine Learning could assist with customer insights and insurance benefit predictions. The project includes four main tasks:  

1. Find similar customers for marketing purposes.  
2. Predict whether a new customer will receive insurance benefits.  
3. Predict the number of insurance benefits a customer is likely to receive.  
4. Protect client data using obfuscation without degrading model performance.

---

## Introduction
This project demonstrates the use of k-Nearest Neighbors (kNN) for customer similarity, Linear Regression for benefit prediction, and matrix-based data obfuscation for privacy preservation. The models allow Sure Tomorrow to gain actionable insights while ensuring customer information remains protected.

---

## Task 1: Finding Similar Customers (kNN)

- **Method:**  
  - Loaded and preprocessed customer data.  
  - Scaled features using `MaxAbsScaler`.  
  - Applied kNN with various distance metrics (Euclidean, Manhattan) and neighbor counts.  

- **Insights:**  
  - Scaling improves accuracy by preventing income from dominating distance calculations.  
  - kNN identifies truly similar customers across multiple features, aiding marketing targeting.  

---

## Task 2: Predicting Customer Benefits (Classification)

- **Method:**  
  - Explored class imbalance (89% without benefits, 11% with benefits).  
  - Created kNN classifiers with varying neighbors.  
  - Evaluated using F1 scores, confusion matrices, and random baseline models.  

- **Insights:**  
  - Scaling greatly improves F1 scores.  
  - Models can identify likely benefit recipients, supporting targeted business strategies.

---

## Task 3: Predicting Number of Benefits (Regression)

- **Method:**  
  - Implemented custom Linear Regression model (`MyLinearRegression`).  
  - Trained on original and scaled features.  
  - Evaluated with RMSE and R².  

- **Results:**  
  - RMSE: 0.34  
  - R²: 0.43  

- **Insights:**  
  - Model predicts benefits with average error of 0.34 units.  
  - Explains 43% of variation — additional features could improve prediction.  
  - Scaling had minimal impact on linear regression performance.

---

## Task 4: Data Obfuscation

- **Method:**  
  - Created random transformation matrix `P` to obfuscate features.  
  - Trained Linear Regression on obfuscated features.  

- **Results:**  
RMSE Original: 0.2688
RMSE Obfuscated: 0.2688


- **Insights:**  
- Obfuscation preserves model performance while protecting sensitive data.  
- Linear transformations maintain analytical relationships, ensuring privacy without sacrificing predictive accuracy.  

---

## Conclusions

- **kNN**: Identified similar customers for marketing strategy improvement.  
- **Linear Regression**: Predicted insurance benefit payouts with RMSE 0.34 and R² 0.43.  
- **Data Obfuscation**: Matrix transformations protect sensitive customer data while maintaining model accuracy (RMSE 0.2688).  
- The project demonstrates a **full end-to-end workflow** from data exploration to model evaluation and privacy protection, providing Sure Tomorrow with actionable analytics while ensuring data security.  

---

## Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn
