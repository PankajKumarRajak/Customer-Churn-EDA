## Dataset Files

- telco_churn_raw.csv → Original dataset  
- cleaned_telco_churn.csv → Cleaned dataset after preprocessing


# Customer Churn Analysis and Prediction using Python 
📓 Notebook: [Customer Churn Analysis](Customer_Churn_Analysis.ipynb)


This project focuses on analyzing customer churn in the telecom industry using Python.  
The goal is to understand why customers leave and identify high-risk customer segments using data analysis.

Machine learning modeling will be added in the next phase of this project.

---

## Introduction

Customer churn refers to customers who stop using a company’s service.  
In the telecom industry, customers can easily switch providers, making churn a major business problem.

By analyzing customer data, companies can identify customers who are likely to leave and take early actions to improve retention.

---

## Dataset

The dataset contains 7,043 customer records with 21 features including:

- Customer demographics
- Service usage details
- Contract and payment information
- Monthly and total charges
- Churn status

---

## Exploratory Data Analysis (EDA)

EDA was performed to understand customer behavior and identify churn drivers.

### Key Findings

- Month-to-month contract customers have the highest churn.
- Customers with high monthly charges churn more.
- Short tenure customers are more likely to churn.
- Tech support reduces churn significantly.
- Electronic check users have the highest churn.
- Gender does not significantly affect churn.
- Senior citizens show slightly higher churn.

---

## High Risk Customer Segment

High-risk customers are those with:
- Month-to-month contracts  
- High monthly charges  
- No tech support  
- Low tenure  

This group shows the highest churn tendency.

---

## EDA Conclusion

EDA helped identify the main factors influencing churn and high-risk customer segments.  
These insights provide a strong foundation for building a churn prediction model.

---

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn

---

## Next Step

Machine learning models will be built to predict customer churn and evaluate model performance.

---

## Author

Pankaj Kumar Rajak



