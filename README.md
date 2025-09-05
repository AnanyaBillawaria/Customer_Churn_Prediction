# Customer Churn Prediction
This project analyzes bank customer data to predict churn using machine learning models. The goal is to identify customers who are likely to leave the bank so proactive retention strategies can be designed.

## Dataset
- Source: Churn_Modelling dataset
- 10,000 bank customers with features such as:
  - Age, Gender, Geography
  - Credit Score, Balance, Salary
  - Tenure, Products, Membership status

##  Models Used
- Logistic Regression (baseline)
- Random Forest (feature importance & interpretation)
- Gradient Boosting (best predictive performance)

## Key Results
- **Random Forest**: Used to identify feature importance (Age, Balance, Credit Score, Salary were most important).  
- **Gradient Boosting**: Best model with ~87% accuracy and strong precision.  
- Churners are harder to detect (recall ~49%), but financial features were more predictive than demographics.  

## Insights
- Older customers with higher balances and multiple products are more likely to churn.  
- Gradient Boosting outperformed other models, but further recall improvements are needed.
## Tools
- Python (pandas, scikit-learn, matplotlib, seaborn)  
- Jupyter Notebook  

##  Next Steps
- Hyperparameter tuning for Gradient Boosting.  
- SMOTE / class balancing to improve recall for churners.  
- Try advanced models (XGBoost, LightGBM).  


- Git/GitHub

