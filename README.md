#  Telco Customer Churn Prediction

##  Project Objective
The objective of this project is to develop a predictive model to identify customers at high risk of churning. The pipeline is optimized for **Recall** to ensure the business identifies the maximum number of potential churners for proactive retention actions.

---

##  Feature Engineering
The following features were engineered to enhance the model's predictive signals:

*   **TotalServices:** Aggregate count of all active services.
*   **isFiberOptic:** Binary indicator for high-risk internet technology segments.
*   **isAutomaticPayment:** Grouping of automated billing methods.
*   **AverageHistoricalCharge:** The calculated historical mean spend per customer.
*   **ChargeDiff:** Variance between the current monthly bill and the historical average.

---

##  Performance Metrics
**CatBoost** was selected as the final model due to its high performance and stable generalization between training and testing datasets:

*   **Test Recall:** 0.831
*   **Train Recall:** 0.821
*   **ROC-AUC Score:** 0.856
*   **PR-AUC Score:** 0.674

---

##  Comparative Analysis
*Recall scores for other evaluated models:*


| Model | Recall Score |
| :--- | :--- |
| **Bagging Classifier** | 0.796 |
| **SVC** | 0.788 |
| **Logistic Regression** | 0.766 |
| **AdaBoost** | 0.487 |
| **XGBoost** | 0.52 |
| **Voting** | 0.41 |

---

##  Model Interpretability
**SHAP (Shapley Additive explanations)** values were used to decode model decisions. The top three drivers of customer churn identified are:

1.  **Tenure:** New customers exhibit a significantly higher probability of churn.
2.  **Internet Service Type:** Fiber Optic users represent a high-risk demographic.
3.  **Charge Difference:** Customers experiencing recent increases in billing are more likely to exit.
