
  Customer Behavior Analytics & Churn Prediction Dashboard
  Task ID : DA-INT-1
  Domain  : Data Analytics
  Program : TEYZIX CORE Internship – June Batch 2026

DESCRIPTION

End-to-end churn prediction pipeline built on the IBM Telco
Customer Churn dataset (7,043 records, 21 features).
Covers EDA, feature engineering, customer segmentation,
3 ML models, risk prediction, and a business insights report.

FILES IN THIS SUBMISSION

telco_churn_analysis.py          → Main Python script (run this)
WA_Fn-UseC_-Telco-Customer-Churn.csv → Dataset (place in same folder)
business_insights_report.txt     → Business insights report
README.txt                       → This file

outputs/figures/
  fig1_churn_distribution.png    → Pie chart + churn by contract
  fig2_revenue_trends.png        → Revenue trends by tenure & churn
  fig3_customer_segmentation.png → Segment counts + churn rates
  fig4_correlation_heatmap.png   → Feature correlation heatmap
  fig5_category_comparisons.png  → Category-wise churn comparisons
  fig6_roc_confusion.png         → ROC curves + confusion matrix
  fig7_feature_importance.png    → XGBoost top 15 features

outputs/reports/
  model_results.csv              → Accuracy, Precision, Recall, F1, AUC

HOW TO RUN

Step 1 – Install dependencies (run once in terminal):
  pip install pandas numpy matplotlib seaborn scikit-learn xgboost

Step 2 – Place these two files in the SAME folder:
  - telco_churn_analysis.py
  - WA_Fn-UseC_-Telco-Customer-Churn.csv

Step 3 – Run the script:
  python telco_churn_analysis.py

Step 4 – Outputs will be auto-created in:
  outputs/figures/   (7 PNG charts)
  outputs/reports/   (model_results.csv + business_insights_report.txt)

KEY RESULTS
-----------
Best Model  : XGBoost
Accuracy    : ~0.807
F1 Score    : ~0.638
ROC-AUC     : ~0.856

Churn Rate  : 26.5%
Annual Revenue Loss (estimated) : ~$2,862,000

Top Churn Drivers:
  1. Month-to-month contract
  2. Fiber optic internet service
  3. Electronic check payment method
  4. No Online Security add-on
  5. Tenure less than 12 months

MODELS TRAINED
--------------
  1. Logistic Regression
  2. Random Forest (200 estimators)
  3. XGBoost (200 estimators, depth=5)

FEATURES ENGINEERED
-------------------
  ActiveServices    – Count of active add-on services
  TenureGroup       – Tenure bucketed into 4 bands
  AutoPay           – 1 if automatic payment, else 0
  SpendTier         – Monthly charges bucketed (Low/Medium/High/Premium)
  AvgMonthlySpend   – TotalCharges / tenure
  SupportScore      – 1 if TechSupport = Yes, else 0

CUSTOMER SEGMENTS
-----------------
  High Value    – Long tenure, high spend, multiple services, long contract
  Medium Value  – Moderate tenure/spend
  Low Value     – Short tenure, low spend, month-to-month


