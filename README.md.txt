1. Project Title
	Customer Churn Prediction
	
2. Problem Statement
	Predict customer churn for telecom company

3. Dataset
	Telco Customer Churn Data
	https://www.kaggle.com/datasets/dhrubangtalukdar/telco-customer-churn-data
	Features: tenure, contract, charges, etc.

4. Key Insights
	Short tenure → high churn
	Month-to-month → high churn

5. Models Used
	Logistic Regression
	Decision Tree
	Random Forest

6. Results

| Model               | Accuracy | Precision (Churn) | Recall (Churn) | F1   | ROC-AUC  |
| ------------------- | -------- | ----------------- | -------------- | ---- | -------- |
| Logistic Regression | 0.71     |     0.55          | 0.68           | 0.61 | 0.78     |
| Decision Tree       | 0.76     |     0.67          | 0.56           | 0.61 | 0.80     |
| Random Forest       | 0.76     |     0.67          | 0.56           | 0.61 | 0.81     |

7. Final Conclusion
	Logistic Regression selected due to higher recall

8. Business Impact
	Helps identify at-risk customers early