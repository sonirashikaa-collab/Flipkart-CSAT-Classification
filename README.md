# Flipkart Customer Service Satisfaction Classification

## Project Overview
This project predicts customer satisfaction (**CSAT Score: 1–5**) for Flipkart customer support interactions using Machine Learning classification models. It analyzes operational factors such as support channel, issue category, response time, agent shift, and tenure bucket to identify key drivers of customer satisfaction.

## Dataset Summary
- **Total Records:** 85,907
- **Total Attributes:** 20
- **Duplicate Rows:** 0
- **Target Variable:** `CSAT Score` (1 to 5, with strong class imbalance dominated by Score 5)

## Key Steps Performed
1. **Data Wrangling & Cleaning:**
   - Parsed date/time columns and engineered **`response_time_mins`** (time between issue reported and agent response).
   - Handled missing values cleanly (`Customer Remarks` → `"No Remark"`, `Order_id` → `"Missing_Order"`, `Customer_City` & `Product_category` → `"Unknown"`, `Item_price` → median imputation).
   - Dropped `connected_handling_time` (99.72% missing values).
2. **Exploratory Data Analysis (EDA):**
   - Created 15+ visualizations covering Univariate, Bivariate, and Multivariate analysis (CSAT distribution, Support Channel, Issue Category, Response Time, Agent Shift, Tenure Bucket, Product Category, Top Sub-categories, Top Cities, Daily Trend, Manager performance, Correlation Heatmap, and Pair Plot).
3. **Hypothesis Testing:**
   - Conducted statistical tests (e.g., Chi-Square Test of Independence) to validate relationships between operational variables (like `channel_name`, `Tenure Bucket`) and `CSAT Score`.
4. **Modeling & Evaluation:**
   - Evaluated classification models with imbalance-aware metrics (**Weighted F1**, **Macro F1**, and **low-CSAT recall**) rather than raw accuracy alone.

## Business Impact
- Helps support teams detect at-risk tickets early and prevent customer churn.
- Guides faster response-time SLAs and better staffing across peak shifts.
- Highlights high-friction categories/sub-categories and onboarding needs for newer agents.

## Repository Contents
- `Copy_of_Flipkart_CSAT_Classification.ipynb` — Complete Jupyter/Colab notebook with EDA, hypothesis testing, and modeling.

## Author
- **Rashikaa Soni**
