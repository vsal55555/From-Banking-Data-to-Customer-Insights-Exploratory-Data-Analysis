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

### Add your actual EDA screenshots

Upload chart images to `docs/eda/` in your GitHub repository, then uncomment the relevant lines below.

<!-- ![Customer segments](docs/eda/customer_segments.png) -->
<!-- ![Account balance distribution](docs/eda/account_balance_distribution.png) -->
<!-- ![Transaction types](docs/eda/transaction_types.png) -->
<!-- ![Product ownership](docs/eda/product_ownership.png) -->
<!-- ![Mobile Banking by segment](docs/eda/mobile_banking_by_segment.png) -->
<!-- ![Balance versus Mobile Banking](docs/eda/balance_vs_mobile_banking.png) -->
<!-- ![Transactions versus Mobile Banking](docs/eda/transactions_vs_mobile_banking.png) -->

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
