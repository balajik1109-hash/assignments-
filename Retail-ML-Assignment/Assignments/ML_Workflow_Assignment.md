# ML Workflow Assignment

## Task 1

**Label Column:**  
- repeat_purchase_flag  
- This is the label because it represents the outcome we are trying to predict — whether a customer makes a repeat purchase within 30 days (1 or 0).

**Data Leakage Column:**  
- discount_used_on_repeat_order  
- This introduces data leakage because it contains information about the repeat purchase itself, which would not be available at the time of prediction.

---
## Task 2

1. Exploratory Data Analysis (EDA):**  
- Before training a model, we should analyze the dataset to understand distributions, missing values, and relationships between variables.  
- This helps in identifying patterns, anomalies, and potential issues that could affect model performance.

**2. Data Preprocessing (Cleaning & Feature Engineering):**  
- This includes handling missing values, scaling features, and selecting relevant variables.  
- Proper preprocessing ensures the model learns meaningful patterns and avoids being misled by noisy or inconsistent data.