# Part 1 — Data Audit, EDA & Business Understanding
## D2C Personal-Care Brand · Customer Churn Intelligence

---

## Overview

This repository contains the complete Part 1 analysis for the D2C Customer Churn Capstone.
All findings are based on the **real dataset** (snapshot date: `2025-09-30`).

**Key finding:** Overall churn rate is **46.96%**. The two strongest churn predictors are
recency (days since last order) and app engagement (sessions in last 30 days) — together
they create a measurable early-warning window that current retention operations are not using.

---

## Repository Structure

```
part1/
├── README.md                   ← This file
├── eda_audit.ipynb             ← Full executed EDA notebook
├── data_quality_report.md      ← DQ findings & treatment recommendations
├── business_memo.md            ← Exec-facing memo with specific data references
├── requirements.txt            ← Python dependencies
│
├── data/                       ← Raw input files (from dataset package)
│   ├── customers.csv
│   ├── orders.csv
│   ├── support_tickets.csv
│   ├── web_events_snapshot.csv
│   ├── churn_labels.csv
│   ├── intervention_history.csv
│   └── rfm_modeling_snapshot.csv
│
└── outputs/                    ← All saved charts
    ├── chart1_missing_values.png
    ├── chart2_churn_distribution.png
    ├── chart3_recency_frequency.png
    ├── chart4_web_engagement.png
    ├── chart5_support_tickets.png
    ├── chart6_monetary_behaviour.png
    ├── chart7_campaign_analysis.png
    ├── chart8_tenure_cohort.png
    ├── chart9_data_quality.png
    └── chart10_rfm_heatmap.png
```

---

## Dataset Summary

| File | Rows | Key Findings |
|---|---|---|
| `customers.csv` | 2,400 | 57.75% missing `loyalty_tier`; 16.7% missing `skin_type` |
| `orders.csv` | 10,009 | **1,872 post-snapshot rows** (label-window only); 12 `_DUP` IDs; 7 outliers |
| `support_tickets.csv` | 1,921 | Average sentiment score: −0.44 (mostly negative); 340 reopened |
| `web_events_snapshot.csv` | 2,400 | 30-day pre-snapshot aggregates; clean |
| `churn_labels.csv` | 2,400 | Churn rate: 46.96%; split: train 1728 / val 336 / test 336 |
| `intervention_history.csv` | 2,400 | 507 customers received no campaign; campaign type ≈ no churn differentiation |
| `rfm_modeling_snapshot.csv` | 2,400 | Pre-built leakage-free feature table; 29 columns |

---

## Top 5 Churn-Risk Hypotheses

| # | Hypothesis | Evidence | Churn Rate Range |
|---|---|---|---|
| H1 | Dormant customers (90d+ no order) are the core churn mass | Chart 3 + Chart 10 | 11.7% → 91.4% gradient |
| H2 | App dormancy precedes order lapse by weeks (leading indicator) | Chart 4 | 16.1% (active) → 88.4% (dormant) |
| H3 | Non-loyalty-enrolled customers are structurally at higher risk | Chart 2 | 37.1% (Platinum) → 48.3% (Not Enrolled) |
| H4 | Paid channels (Google Search, Instagram) churn 10pp more than Organic | Chart 2 | 39.8% (Organic) → 50.4% (Google) |
| H5 | High-discount, low-frequency buyers are economically hazardous churners | Chart 6 | Highest churn in 50–70% discount bucket |

---

## Critical Data Quality Warnings

> ⚠️ **Read before modelling:**

1. **Post-snapshot orders:** `orders.csv` contains 1,872 rows with `order_date > 2025-09-30`. These rows exist **only** to construct the churn label. Using them as features = direct data leakage.
2. **`_DUP` order IDs:** 12 rows with `order_id` ending in `_DUP`. Must be deduplicated before computing frequency/monetary features.
3. **`loyalty_tier` nulls:** Fill with `'Not Enrolled'` — do NOT drop or impute with mode.
4. **`gross_amount` outliers:** 7 records up to ₹24,789. Winsorise at 99th percentile (≈ ₹3,200) before modelling.

---

## How to Run

### Install dependencies
```bash
pip install -r requirements.txt
```

### Run the notebook
```bash
jupyter notebook eda_audit.ipynb
```

Or execute headlessly:
```bash
jupyter nbconvert --to notebook --execute eda_audit.ipynb --output eda_audit.ipynb
```

All charts will be saved to `outputs/`.

---

## Chart Index

| # | File | What it shows |
|---|---|---|
| 1 | `chart1_missing_values.png` | Missing value % heatmap across all datasets |
| 2 | `chart2_churn_distribution.png` | Churn by acquisition channel & loyalty tier |
| 3 | `chart3_recency_frequency.png` | Churn rate gradient across recency and frequency buckets |
| 4 | `chart4_web_engagement.png` | Churn vs sessions (30d) and last visit days |
| 5 | `chart5_support_tickets.png` | Ticket volume, issue type split, sentiment distribution |
| 6 | `chart6_monetary_behaviour.png` | Spend distribution, discount bucket, return rate |
| 7 | `chart7_campaign_analysis.png` | Churn by campaign type & CRM priority bucket |
| 8 | `chart8_tenure_cohort.png` | Churn by tenure bucket and quarterly signup cohort |
| 9 | `chart9_data_quality.png` | Order value distribution, pre/post snapshot split, DUP flag |
| 10 | `chart10_rfm_heatmap.png` | RFM heatmap — recency × frequency → churn rate |
