# 📊 From Banking Data to Customer Insights | Exploratory Data Analysis

**Banking Product Propensity Prediction & Recommendation Engine**  
**Project:** Exploratory Data Analysis (EDA)  
**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn

---

## Introduction

Banking institutions generate large volumes of information through customer accounts, financial transactions, balances, and product usage. Turning those records into useful insights starts with understanding their quality, distributions, and relationships.

In this exploratory data analysis (EDA) project, I use **Python, Pandas, NumPy, Matplotlib, and Seaborn** to investigate a **synthetic banking dataset** representing approximately 10,000 customers. I explore customer segments, account balances, transaction behavior, and product ownership, asking which patterns might help inform more relevant banking product recommendations.

The goal is not just to produce charts. It is to turn raw records into clear business questions, identify potential data-quality issues, and select meaningful features for subsequent predictive modeling. This EDA phase forms an early foundation of my larger **Banking Product Propensity Prediction & Recommendation Engine**, which experiments with recommendations across six banking products.

All data is simulated for learning and portfolio demonstration. Any patterns reflect this synthetic dataset and must not be interpreted as findings about real bank customers.

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python 3.12 | Primary programming language for data analysis |
| Pandas | Data cleaning, manipulation, aggregation, and exploratory analysis |
| NumPy | Numerical computations and statistical operations |
| Matplotlib | Data visualization and statistical charts |
| Seaborn | Statistical visualization and distribution analysis |
| CSV | Storage of synthetic banking datasets |
| Visual Studio Code | Development environment |
| Git | Version control |
| GitHub | Source code management and project documentation |

### 🔍 Key Technical Skills Demonstrated

- **Data Cleaning:** Handling missing values, duplicates, and data inconsistencies.
- **Data Manipulation:** Filtering, grouping, joining, and aggregating banking datasets using Pandas.
- **Exploratory Data Analysis:** Investigating customer demographics, account balances, transaction patterns, and product adoption.
- **Statistical Analysis:** Descriptive statistics, percentiles, distributions, and outlier identification.
- **Data Visualization:** Creating charts to communicate customer behavior and banking trends.
- **Feature Exploration:** Identifying potential predictors for banking product propensity models.
- **Business Analytics:** Translating banking data into meaningful business questions and analytical insights.


## 🚀 Why I explored the data first

Before building a model to predict which banking products customers might adopt, I wanted to understand the customer portfolio, account balances, transaction patterns, and existing product relationships.

The business question was simple:

> **Which patterns in historical banking activity might help us identify opportunities for relevant product recommendations?**

EDA was the first step toward answering that question. It also helped me check the quality and limitations of the synthetic dataset before feature engineering and model training.

## 🏦 Dataset used

The initial synthetic banking dataset contained:

| Dataset                        | Records |
| ------------------------------ | ------: |
| Customers                      |  10,000 |
| Accounts                       |  10,000 |
| Transactions                   | 349,767 |
| Customer-product relationships |  24,738 |
| Product adoption events        |  24,738 |

**Data note:** These figures describe the initial Day 3 dataset used for the Day 5 EDA. The dataset was later regenerated with behavior-driven relationships, so subsequent ML dataset sizes differ. No actual bank customer data was used.

## 🔎 Analyses performed

### 1. Customer segmentation

Explored the distribution of **Retail, Salaried, and Business** customers to understand the composition of the simulated customer base.

### 2. Account balance distribution

Reviewed descriptive statistics, balance spread, and potential outliers. This became especially relevant later when an extreme balance influenced a Fixed Deposit propensity prediction.

### 3. Transaction behavior

Analyzed the distribution of deposits, withdrawals, transfers, remittances, and bill payments. These patterns informed the 90-day transaction features used in later models.

### 4. Banking product ownership

Compared existing ownership of Mobile Banking, Debit Cards, Credit Cards, Fixed Deposits, Savings Products, and Remittance Services.

### 5. Mobile Banking adoption patterns

Explored overall Mobile Banking ownership and its association with customer segments, balances, and transaction frequency.

**Important:** Current product ownership is not the same as future adoption. The eventual ML target was whether an eligible non-owner adopted Mobile Banking in the following 90 days.

### 6. Data quality

Checked missing values and duplicate rows before building historical features and ML pipelines.

## 📈 Visualizations generated

The EDA script produced these charts:

- Customer distribution by segment
- Account balance distribution
- Transaction type distribution
- Banking product ownership
- Mobile Banking ownership by segment
- Balance versus Mobile Banking ownership
- Transaction frequency versus Mobile Banking ownership

### EDA screenshots

## Customer segments
<img width="1029" height="519" alt="image" src="https://github.com/user-attachments/assets/10919764-6552-45e9-b3c1-9a1df3d258ec" />

## Account balance distribution
<img width="1010" height="509" alt="image" src="https://github.com/user-attachments/assets/286d9885-5f88-4382-82ac-c73b0f253674" />

## Transaction types
<img width="1035" height="523" alt="image" src="https://github.com/user-attachments/assets/dadf6336-9f71-4df7-897b-6b959be36093" />

## Product ownership
<img width="1032" height="508" alt="image" src="https://github.com/user-attachments/assets/63979512-b377-4bcf-8511-6dc75e6afedf" />

## Mobile Banking by segment
<img width="955" height="514" alt="image" src="https://github.com/user-attachments/assets/b6b4cde5-dcf9-43b1-b226-ddde4d5a8a28" />

## Balance versus Mobile Banking
<img width="881" height="511" alt="image" src="https://github.com/user-attachments/assets/ad119516-0e37-416a-a4c6-a885e7137ea9" />

## Transactions versus Mobile Banking
<img width="839" height="512" alt="image" src="https://github.com/user-attachments/assets/f14783ce-a1e8-41d7-93a3-105e30f55413" />

## 💡 What I learned

✅ EDA helps translate a banking business question into measurable variables.  
✅ Customer segment, balances, transaction frequency, and product ownership are useful candidates for further investigation.  
✅ An observed relationship is **not** proof of causation.  
✅ Synthetic data can reproduce patterns introduced by its generator, so results must not be presented as real customer insights.  
✅ Historical feature windows and future adoption labels must be separated to avoid data leakage.  
✅ Data quality checks are essential before model training.

## 🔄 How EDA connected to the next stages

The exploratory analysis informed historical features such as:

- `TransactionCount90Days`
- `TransactionAmount90Days`
- `AverageTransactionAmount90Days`
- `RemittanceCount90Days`
- `AccountTenureMonths`
- Historical `AverageBalance`
- Existing product indicators

These features supported the later Logistic Regression, Random Forest, and Gradient Boosting experiments and the unified recommendation engine.

## 🛠 Reproduce this phase

From the project root, after generating the initial raw CSV files and installing dependencies:

```powershell
python src/eda.py
```

Charts are saved under `reports/figures/` in the Day 5 workflow.

## ⚠️ Responsible interpretation

This is a **synthetic-data portfolio exercise**. The analysis does not establish actual adoption trends at any Nepalese bank, and the visualizations should not be used to make customer-level marketing, eligibility, or credit decisions.

---

**Part of:** Banking Product Propensity Prediction & Recommendation Engine  
**Author:** Bishal Shrestha  
**Focus:** Banking Analytics · Data Engineering · Python · EDA · Machine Learning

#DataEngineering #BankingAnalytics #Python #Pandas #EDA #DataScience #MachineLearning #FinTech
