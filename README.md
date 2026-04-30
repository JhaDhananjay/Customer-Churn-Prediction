# Customer Churn Prediction
 The objective of this project is to predict whether a customer will churn (leave a telecom service provider) using customer demographics, subscription details, and billing information.
## Problem Statement
	Predict customer churn for telecom company

## Dataset
 [Telco Customer Churn Dataset](https://www.kaggle.com/datasets/dhrubangtalukdar/telco-customer-churn-data)
 **Key Features** :
 - Tenure(Customer Duration)
 - Contract Type
 - Monthly Charges
 - Payment Method
 - Total Charges

## Exploratory Data Analysis (EDA)
 - **Key insights derived from the data**:
  - Customers with **short tenure (< 12 months)** have the highest churn rate (~66%)
  - **Month-to-month contracts** show significantly higher churn (~46%) compared to long-term contracts
  - Customers with **higher monthly charges** are more likely to churn
  - Payment method does not show a strong relationship with churn

## Models Used
 The following models were trained and evaluated: 
  - Logistic Regression (Baseline Model)
  - Decision Tree
  - Random Forest

## Model Performance

| Model               | Accuracy | Precision (Churn) | Recall (Churn) | F1   | ROC-AUC  |
| ------------------- | -------- | ----------------- | -------------- | ---- | -------- |
| Logistic Regression | 0.71     |     0.55          | **0.68**       | 0.61 | 0.78     |
| Decision Tree       | 0.76     |     0.67          | 0.56           | 0.61 | 0.80     |
| Random Forest       | 0.76     |     0.67          | 0.56           | 0.61 | **0.81** |


## Key Observations
 - Logistic Regression achieved the **highest recall**, making it best for identifying churn customers
 - Tree-based models achieved higher accuracy but **missed more churners**
 - Random Forest achieved the highest ROC-AUC, indicating strong class separability
	
## Final Model Selection
 **Logistic Regression** was selected as the final model.
 **Reason**
  In churn prediction, **recall is more important than accuracy**, because:
   - Missing a churner leads to direct revenue loss
   - False positives only incur a smaller cost (e.g., retention offers)

## Business Impact
 - The model identifies approximately **68% of customers likely to churn**
 - Enables **proactive retention strategies**
 - Helps reduce **customer acquisition costs**
 - Supports data-driven decision making

## How to Run
 - Download the data from the above link
 - install requirements.txt( pip install -r requirements.txt) using bash
 - run notebooks : 
  - notebooks/01_eda.ipynb
  - notebooks/02_modeling.ipynb