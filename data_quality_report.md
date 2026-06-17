# Data Quality Report
## D2C Personal-Care Brand — Customer Churn Dataset Audit

**Snapshot date:** `2025-09-30`  
**Target window:** `2025-10-01` → `2025-11-29` (60 days)  
**Churn definition:** No purchase in the 60-day target window = churned (1)  
**Universe:** 2,400 customers  
**Audit date:** Post-snapshot, pre-modelling  

---

## 1. Dataset Summary

| File | Rows | Cols | Key Issues Found |
|---|---|---|---|
| `customers.csv` | 2,400 | 9 | Missing `loyalty_tier` (57.75%), missing `skin_type` (16.7%) |
| `orders.csv` | 10,009 | 10 | 1,872 post-snapshot rows (leakage), 12 `_DUP` IDs, 7 outliers |
| `support_tickets.csv` | 1,921 | 8 | None critical; all columns populated |
| `web_events_snapshot.csv` | 2,400 | 10 | Clean — 1 row per customer, no missings |
| `churn_labels.csv` | 2,400 | 4 | Clean — authoritative target source |
| `intervention_history.csv` | 2,400 | 5 | Clean — 1 row per customer |
| `rfm_modeling_snapshot.csv` | 2,400 | 29 | Missing `loyalty_tier` (same as customers.csv) |

---

## 2. Missing Values

### 2.1 `customers.csv` — `loyalty_tier`

| Statistic | Value |
|---|---|
| Missing count | 1,386 |
| Missing % | **57.75%** |
| Non-null values | Silver (590), Gold (319), Platinum (105) |
| Churn rate (missing) | 48.3% |
| Churn rate (Platinum) | 37.1% |

**Root cause:** Customers who are not enrolled in the loyalty programme have a null `loyalty_tier`. This is **not missing at random** — the null itself is a meaningful category ("Not Enrolled").

**Impact on modelling:** Dropping these rows would lose 57.75% of the training data. Imputing with a mode (e.g., "Silver") would introduce false signal by implying enrolment where none exists.

**Recommended treatment:**
```python
customers['loyalty_tier'] = customers['loyalty_tier'].fillna('Not Enrolled')
```
This preserves the signal that non-enrolled customers churn ~11 percentage points more than Platinum holders.

---

### 2.2 `customers.csv` — `skin_type`

| Statistic | Value |
|---|---|
| Missing count | 401 |
| Missing % | **16.7%** |
| Non-null distribution | Oily (420), Dry (405), Sensitive (395), Combination (390), Normal (389) |

**Root cause:** Self-reported field at signup; customers chose not to fill it in. Distribution of non-null values is roughly uniform across skin types, suggesting MCAR (missing completely at random).

**Impact on modelling:** Moderate. If used as a feature, 401 rows would need imputation or an indicator variable.

**Recommended treatment:** Create `skin_type_known` binary flag (1 if provided, 0 if null), then encode `skin_type` with a "Unknown" category.

---

### 2.3 `orders.csv` — `rating`

| Statistic | Value |
|---|---|
| Missing count | 80 |
| Missing % | **0.80%** |
| Non-null range | 1–5 (mean = 3.89) |

**Root cause:** Customer did not leave a rating after the order.

**Impact on modelling:** Low. Used in `avg_rating_180d` in the RFM snapshot; 80 nulls in 10,009 rows.

**Recommended treatment:** Impute with category-level median before aggregating to customer level. Alternatively, count of ratings can act as an implicit engagement signal.

---

## 3. Duplicate & Duplicate-Like Records

### 3.1 `orders.csv` — `_DUP` suffix order IDs

| Statistic | Value |
|---|---|
| Count | **12 rows** |
| Example IDs | `ORD003421_DUP`, `ORD007892_DUP`, etc. |
| Affected customers | 12 (1 per customer) |

**Root cause:** Intentional data quality challenge. These simulate ETL re-processing artefacts where the same order is ingested twice with a modified ID.

**Impact on modelling:**
- If included, they inflate frequency counts and monetary totals for affected customers
- Small volume (12 / 10,009 = 0.12%) but still corrupts feature integrity

**Recommended treatment:**
```python
# Strip suffix and deduplicate by base order ID
orders['order_id_clean'] = orders['order_id'].str.replace('_DUP', '', regex=False)
orders = orders.drop_duplicates(subset='order_id_clean', keep='first')
```

---

### 3.2 Other Tables

| Table | Key | Duplicates |
|---|---|---|
| `customers.csv` | `customer_id` | 0 ✅ |
| `support_tickets.csv` | `ticket_id` | 0 ✅ |
| `churn_labels.csv` | `customer_id` | 0 ✅ |
| `web_events_snapshot.csv` | `customer_id` | 0 ✅ |
| `intervention_history.csv` | `customer_id` | 0 ✅ |

---

## 4. Invalid / Unusual Values

### 4.1 Outlier `gross_amount` in `orders.csv`

| Statistic | Value |
|---|---|
| Count (> ₹5,000) | **7 rows** |
| Maximum value | **₹24,789.38** |
| 99th percentile | ~₹3,200 |
| Mean | ₹743.90 |
| Median | ₹597.06 |

**Root cause:** The data dictionary confirms "intentional outliers present for data-quality work." These may represent bulk/B2B orders, gifting purchases, or data entry errors.

**Impact on modelling:** If included without treatment, monetary features (`monetary_180d`) will be skewed and tree-model splits distorted.

**Recommended treatment:** Winsorise at the 99th percentile for all modelling:
```python
p99 = orders['gross_amount'].quantile(0.99)
orders['gross_amount_capped'] = orders['gross_amount'].clip(upper=p99)
```
Also investigate the 7 records manually to confirm they represent valid transactions.

---

### 4.2 Negative `gross_amount`

| Count | 0 ✅ |
|---|---|

No negative values found. All order amounts are positive.

---

## 5. Post-Snapshot Orders — Critical Leakage Risk

### 5.1 Volume

| Statistic | Value |
|---|---|
| Post-snapshot orders (`order_date > 2025-09-30`) | **1,872 rows** |
| As % of total orders | **18.70%** |
| Date range | `2025-10-01` → `2025-11-29` |

### 5.2 Why These Are Dangerous

These 1,872 rows **define the churn label**. `churn_next_60d = 0` (retained) if and only if the customer has at least one of these rows. Including them as model features would constitute direct label leakage — the model would learn to predict churn from information that becomes available only after the prediction point.

**Symptoms of this mistake:** Training ROC-AUC approaches 1.0; model fails on any real deployment where future data is unavailable.

### 5.3 Required Fix

```python
SNAPSHOT = pd.Timestamp('2025-09-30')
feature_orders = orders[orders['order_date'] <= SNAPSHOT].copy()
```
The `rfm_modeling_snapshot.csv` pre-built table already applies this filter correctly.

---

## 6. Join & Key Integrity

### 6.1 Cross-Table Coverage

All 2,400 customers in `churn_labels.csv` are fully covered:

| Dataset | Matching customers | Orphan IDs |
|---|---|---|
| `orders.csv` (pre-snap) | 2,400 / 2,400 ✅ | 0 |
| `support_tickets.csv` | 1,182 / 2,400 ✅ | 0 |
| `web_events_snapshot.csv` | 2,400 / 2,400 ✅ | 0 |
| `intervention_history.csv` | 2,400 / 2,400 ✅ | 0 |

Note: 1,218 customers have **zero support tickets**. This is expected — not all customers contact support. A `ticket_count = 0` feature is valid and informative.

### 6.2 Date Ordering

- Orders placed before `signup_date`: **0 violations** ✅
- Support tickets after snapshot date: **0** ✅
- All web events are 30-day pre-snapshot aggregates (by construction) ✅

---

## 7. Columns That May Cause Leakage

| Column | Table | Leakage Type | Treatment |
|---|---|---|---|
| `order_date > 2025-09-30` | `orders.csv` | **Direct future data** | Exclude all post-snapshot rows |
| `returned` (post-snapshot rows) | `orders.csv` | Future outcome | Excluded with post-snapshot rows |
| `churn_next_60d` | `churn_labels.csv`, `rfm_modeling_snapshot.csv` | **Target variable** | Never use as feature |
| `split` | `churn_labels.csv`, `rfm_modeling_snapshot.csv` | Assignment metadata | Not a feature |
| `snapshot_date` | Multiple | Constant (2025-09-30) | Zero variance — drop |
| `manual_priority_bucket` | `intervention_history.csv` | Human label correlated with target | Use with caution; may encode CRM churn predictions |

---

## 8. Recommended Preprocessing Checklist

Before building any model:

- [ ] Fill `loyalty_tier` nulls → `'Not Enrolled'`
- [ ] Fill `skin_type` nulls → `'Unknown'`
- [ ] Impute `rating` nulls with category-level median
- [ ] Strip `_DUP` from `order_id` and deduplicate
- [ ] Winsorise `gross_amount` at 99th percentile (≈ ₹3,200)
- [ ] Filter all feature engineering to `order_date ≤ 2025-09-30`
- [ ] Never include `churn_next_60d` as a feature
- [ ] Treat `manual_priority_bucket` as a baseline signal, not a model feature

The `rfm_modeling_snapshot.csv` file applies all of the above transformations and is the **recommended starting point** for modelling in Part 3.
