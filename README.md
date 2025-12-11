# Customer Churn Prediction Project

## Project Overview
Customer churn is a critical issue for telecom companies, as retaining existing customers is often more cost-effective than acquiring new ones. This project aims to analyze customer behavior, identify key factors influencing churn, and predict potential churners using machine learning models. By leveraging data-driven insights, the project provides actionable recommendations to reduce churn and improve customer retention.

## Objectives
1. **Understand Customer Behavior:** Analyze customer data to uncover patterns and trends.
2. **Identify Churn Drivers:** Determine the key factors contributing to customer churn.
3. **Segment Customers:** Identify high-risk customers and potential loyal customers.
4. **Predict Churn:** Build robust machine learning models to predict churn with high accuracy.

---

## Workflow

### 1. Exploratory Data Analysis (EDA) and Insights
- **Purpose:**
  - Understand the dataset structure, distribution, and relationships between variables.
  - Identify missing values, outliers, and anomalies.
- **Key Insights:**
  - Customers with higher monthly charges and those using Fiber Optic internet are more likely to churn.
  - Long-term contracts, higher tenure, and bundled services significantly reduce churn risk.
  - Payment methods like bank withdrawal and paperless billing are associated with higher churn rates.
- **Visualizations:**
  - Correlation heatmaps to identify relationships between features.
  - Distribution plots for churned vs. non-churned customers.
  - Bar charts for categorical variables like contract type and payment method.

### 2. Feature Engineering and Selection
- **Feature Engineering:**
  - One-Hot Encoding for categorical variables like `Internet Type`.
  - Label Encoding for ordinal variables like `Tenure Group`.
  - Imputation of missing values using median for numerical columns.
  - Creation of new features such as `Total Revenue` and `num_services`.
- **Feature Selection:**
  - Correlation analysis to retain features with strong relationships to churn.
  - Removal of redundant or weakly correlated features (e.g., `Gender`, `Phone Service`).
  - Dimensionality reduction by dropping highly collinear features.

### 3. Machine Learning Modeling
- **Models Used:**
  - **CatBoost Classifier:** Achieved the highest overall performance with an accuracy of 87.17% and ROC-AUC of 0.9325.
  - **LightGBM Classifier:** Balanced recall and precision, making it suitable for churn detection.
  - **Decision Tree Classifier:** Provided interpretable results but lower overall performance.
  - **Logistic Regression:** Baseline model with limited predictive power.
- **Evaluation Metrics:**
  - Accuracy, Precision, Recall, F1-Score, and ROC-AUC.
  - Cross-validation to ensure model stability and generalization.
- **Key Results:**
  - CatBoost and LightGBM outperformed other models, with CatBoost being the most stable and accurate.

### 4. Recommendations
- **Retention Strategies:**
  - Focus on customers with high monthly charges and those using Fiber Optic internet.
  - Promote long-term contracts and bundled services to reduce churn risk.
  - Address pain points in payment methods to improve customer satisfaction.
- **Model Deployment:**
  - Deploy the CatBoost model for real-time churn prediction.
  - Continuously monitor model performance and retrain with new data.

---

## Repository Structure
```
customer-churn-project/
├── data/
│   ├── raw/                     # Raw data files
│   ├── processed/               # Processed data files
├── notebooks/
│   ├── EDA_and_Insights.ipynb   # Exploratory Data Analysis
│   ├── Feature_Engineering.ipynb# Feature Engineering and Selection
│   ├── Modeling_and_Evaluation.ipynb # Machine Learning Models
├── models/                      # Trained models
├── reports/
│   ├── figures/                 # Visualizations and plots
├── README.md                    # Project documentation
```

---

## Tools and Libraries
- **Python Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn, imbalanced-learn, catboost, lightgbm.
- **Visualization Tools:** Matplotlib, Seaborn.
- **Machine Learning Frameworks:** scikit-learn, CatBoost, LightGBM.

---

## Conclusion
This project demonstrates the power of data analytics and machine learning in addressing customer churn. By identifying key churn drivers and leveraging predictive models, telecom companies can implement targeted strategies to retain customers and enhance their overall experience. The CatBoost model, with its high accuracy and stability, is recommended for deployment in real-world scenarios.
