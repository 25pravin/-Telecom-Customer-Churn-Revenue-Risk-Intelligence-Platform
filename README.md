# 📉 Telecom Customer Churn & Revenue Risk Intelligence Platform

**An end-to-end churn analytics project that goes beyond prediction — it quantifies revenue at risk, segments customers by value and risk, and simulates the ROI of a retention campaign.**

[![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20NumPy-blue)]()
[![ML](https://img.shields.io/badge/Model-XGBoost-orange)]()
[![Explainability](https://img.shields.io/badge/Explainability-SHAP-green)]()
[![SQL](https://img.shields.io/badge/Analytics-SQLite-lightgrey)]()
[![Dashboard](https://img.shields.io/badge/Dashboard-HTML%2FCSS%2FJS-red)]()

> 📊 **[View the Executive Dashboard]( [View the Executive Dashboard](https://25pravin.github.io/-Telecom-Customer-Churn-Revenue-Risk-Intelligence-Platform/Telecom_Churn_Executive_Dashboard.html))** — a self-contained, decision-ready HTML report built for stakeholders (no SQL/Python needed to read it).
> 📓 **[View the Full Analysis Notebook]([View the Full Analysis Notebook]([View the Full Analysis Notebook](https://25pravin.github.io/-Telecom-Customer-Churn-Revenue-Risk-Intelligence-Platform/Telecom_Churn_Revenue_Intelligence%20(1).html)))** — the complete SQL → EDA → feature engineering → modeling → SHAP → segmentation → simulator pipeline.

---

## 🎯 Project Overview

Customer churn is one of the most costly problems in telecom — acquiring a new customer is more expensive than retaining an existing one. This project builds a **Telecom Customer Churn & Revenue Risk Intelligence Platform** that moves past a simple "will they churn?" prediction and answers the questions a business actually needs answered: *who* is leaving, *what it costs*, and *where a retention budget earns the most back*.

**Business objectives:**
- Identify customers likely to churn
- Understand the key drivers of churn
- Quantify revenue loss and revenue at risk
- Segment customers by value and churn risk
- Prioritize retention efforts for high-value customers
- Simulate the ROI of a retention campaign
- Deliver an executive-ready dashboard for non-technical stakeholders

---

## 🗂️ Dataset

| | |
|---|---|
| **Source** | Telco Customer Churn dataset |
| **Records** | 7,043 customers |
| **Features** | 33 variables (demographics, account/contract details, subscribed services, billing, and churn outcome) |
| **Scope** | California telecom subscriber base, United States |
| **Data quality** | 0 duplicate records; only `Churn Reason` had missing values (73.46%, expected — it's only populated for customers who churned) |

Key fields: `CustomerID`, `Tenure Months`, `Contract`, `Payment Method`, `Monthly Charges`, `Total Charges`, `CLTV`, `Churn Label`, `Churn Score`, `Churn Reason`.

---

## 🔁 Workflow

```
Data Quality Assessment → Data Cleaning → SQL Analytics (SQLite) → Exploratory Data Analysis
   → Feature Engineering → Customer Segmentation → Cohort Retention Analysis
   → Churn Prediction Modeling → SHAP Explainability → Revenue Risk Intelligence
   → Retention ROI Simulator → Executive Dashboard
```

---

## 📌 Headline Results

| Metric | Value |
|---|---|
| Total customers | 7,043 |
| Churned customers | 1,869 |
| **Churn rate** | **26.54%** |
| Total revenue (trailing book of business) | $16.06M |
| **Revenue lost to churn** | **$2.86M (17.8% of total revenue)** |
| Average customer CLTV | $4,400 |
| Average CLTV of churned customers | $4,149 |
| Average monthly charges | $64.76 |
| Average tenure | 32.4 months |

### Where churn concentrates

Contract type and payment method are the two biggest churn levers — customers with no lock-in and no autopay churn at roughly 15x the rate of committed, automated customers.

| Contract | Churn Rate | Customers |
|---|---|---|
| Month-to-month | **42.7%** | 3,875 |
| One year | 11.3% | 1,473 |
| Two year | **2.8%** | 1,695 |

| Payment Method | Churn Rate | Customers |
|---|---|---|
| Electronic check | **45.3%** | 2,365 |
| Mailed check | 19.1% | 1,612 |
| Bank transfer (automatic) | 16.7% | 1,544 |
| Credit card (automatic) | 15.2% | 1,522 |

**Revenue lost by segment:**

| Contract | Churned | Revenue Lost |
|---|---|---|
| Month-to-month | 1,655 | $1,927,182 |
| One year | 166 | $674,991 |
| Two year | 48 | $260,753 |

| Payment Method | Churned | Revenue Lost |
|---|---|---|
| Electronic check | 1,071 | $1,567,576 |
| Bank transfer (auto) | 258 | $585,612 |
| Credit card (auto) | 232 | $545,260 |
| Mailed check | 308 | $164,479 |

**Top churn reasons (self-reported, among churned customers):** attitude of support person (192), competitor offered higher download speeds (189), competitor offered more data (162), competitor made a better offer (140), attitude of service provider (135), competitor had better devices (130), network reliability (103), product dissatisfaction (102), price too high (98).

### Lifecycle & retention

Retention compounds heavily in the first year — churn rate drops from **47.7%** in the "New" cohort (0–12 months) down to **9.5%** for "Loyal" customers (49+ months).

| Tenure Cohort | Churn Rate | Customers |
|---|---|---|
| New (0–12mo) | 47.7% | 2,175 |
| Growing (13–24mo) | 28.7% | 1,024 |
| Established (25–48mo) | 20.4% | 1,594 |
| Loyal (49mo+) | 9.5% | 2,239 |

---

## 🧪 Feature Engineering

Business-driven features created to improve prediction and enable segmentation:

- **Tenure Group** — New / Growing / Established / Loyal (binned from tenure)
- **Monthly Charge Category** — Low / Medium / High (tertiles)
- **CLTV Segment** — Bronze / Silver / Gold / Platinum (quartiles)
- **Revenue Risk Score** — `Monthly Charges × Churn Score`
- **High Risk Flag** — Churn Score ≥ 75
- **Service Count** — number of subscribed add-on services (Phone, Online Security, Online Backup, Device Protection, Tech Support, Streaming TV, Streaming Movies)
- **AutoPay Flag** — whether payment method is an automatic bank transfer or credit card
- **Contract Commitment Score**

### Strategic customer segments

Built from CLTV tier × risk flag:

| Segment | Customers | Avg. CLTV | Logic |
|---|---|---|---|
| Standard Customers | 2,490 | $3,435 | Remaining customers |
| Champions | 1,352 | $5,834 | Platinum CLTV, low risk |
| Loyal Customers | 1,321 | $4,963 | Gold CLTV, low risk |
| Low Value Risk | 1,032 | $3,353 | Bronze/Silver CLTV, high risk |
| **At-Risk High Value** | **848** | **$5,347** | Platinum/Gold CLTV, high risk — **top retention priority** |

---

## 🤖 Churn Prediction Model

Three models were trained and compared on a stratified 80/20 train-test split (5,634 train / 1,409 test), using an encoded feature set with churn-leakage columns (`Churn Score`, `Churn Reason`, `Churn Label`) removed before modeling.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 90.2% | 76.3% | 91.6% | 0.833 | 0.971 |
| Random Forest | 89.3% | 86.3% | 71.0% | 0.779 | 0.947 |
| **XGBoost (selected)** | **91.8%** | **81.5%** | **89.4%** | **0.852** | **0.974** |

**Test-set classification report** (1,409 held-out customers):

| Outcome | Precision | Recall | F1 | Customers |
|---|---|---|---|---|
| Stayed | 96% | 91% | 0.94 | 1,035 |
| Churned | 79% | 89% | 0.84 | 374 |

In practice: of every 100 customers the model flags as high-risk, roughly **79 genuinely churn**, and it catches **89% of all actual churners**. Feature importance and individual risk scores were explained using **SHAP**.

---

## 💰 Retention ROI Simulator

The dashboard includes a live what-if simulator built on the model's risk scores: 376 high-risk customers currently represent **$26,019/month** in revenue exposure. Modeling a campaign cost at 25% of revenue saved:

| Target Retention Rate | Revenue Saved / mo | Campaign Cost / mo | Net Gain / mo | Annualized Net Gain |
|---|---|---|---|---|
| 30% | $7,806 | $1,951 | $5,854 | $70,251 |

*(~4x return on a modeled 30% save rate — the dashboard slider lets you re-run this at any target retention rate.)*

---

## ✅ Executive Takeaways

1. **Priority action:** Target month-to-month, electronic-check payers first — this overlapping group drives the majority of both churn volume and revenue loss, and is the easiest cohort to move onto autopay or a term contract.
2. **Highest-value risk:** "At-Risk High Value" customers (848 people) carry the 2nd-highest CLTV of any segment ($5,347) — losing them costs disproportionately more than their headcount suggests.
3. **Retention economics:** Even a 30% save rate on the top 376 flagged accounts nets ~$5,854/month after campaign cost — roughly a 4x return.

---

## 🛠️ Tech Stack

- **Data wrangling & analysis:** Python (pandas, NumPy)
- **SQL analytics layer:** SQLite
- **Visualization (EDA):** Matplotlib, Seaborn
- **Modeling:** scikit-learn (Logistic Regression, Random Forest), XGBoost
- **Explainability:** SHAP
- **Executive dashboard:** self-contained HTML/CSS/JS (no external dependencies — opens directly in any browser)

---

## 📁 Repository Structure

```
telecom-churn-revenue-intelligence/
│
├── README.md                                  ← you are here
├── data/
│   └── Telco_customer_churn.xlsx               ← source dataset (7,043 records, 33 features)
├── notebooks/
│   └── Telecom_Churn_Revenue_Intelligence.html ← full analysis: SQL, EDA, feature engineering,
│                                                   segmentation, modeling, SHAP, simulator
└── dashboard/
    └── Telecom_Churn_Executive_Dashboard.html   ← stakeholder-facing executive dashboard
```

## ▶️ How to View

- **Executive Dashboard:** download `dashboard/Telecom_Churn_Executive_Dashboard.html` and open it in any browser — or enable **GitHub Pages** on this repo and link it live.
- **Full Notebook:** open `notebooks/Telecom_Churn_Revenue_Intelligence.html` in a browser to see every step of the analysis, including code, charts, and commentary.
- **Raw Data:** `data/Telco_customer_churn.xlsx`.

---

## 👤 Author

*Pravin Kumar Namdev, inkedin.com/in/pravinnamdev, and github.com/25pravin.*
