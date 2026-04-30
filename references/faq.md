# FAQ — Questions the skill already knows how to answer

> These questions have been validated with real output from Databricks.
> Use them as a starting point or adapt them to your context.

---

## 📊 U18 Customer Base

| # | Question | Dataset | Key field |
|---|---|---|---|
| 1 | How many active U18 customers does Nubank have today? | `underage_current_snapshot` | `customer__id` |
| 2 | How many customers graduated in a given month? | `monthly_underage_customers` | `graduation_month` |
| 3 | What is the distribution of U18 customers by age group? | `underage_current_snapshot` | `customer_age_group` |
| 4 | How many U18 customers had a release in the last month? | `underage_current_snapshot` | `release_month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))` |
| 5 | How many U18 customers have a scheduled graduation date in the next 3 months? | `underage_current_snapshot` | `graduation_month` |

---

## 📉 Churn

> **Definition**: soft churn is the event of completing 4 consecutive months of inactivity (for customers who were previously active). It is not a state — it is a one-time event. Always use the last closed month; open months inflate the numbers.

| # | Question | Dataset | Key field |
|---|---|---|---|
| 6 | What is the hard churn rate for U18 customers in the last month? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_hard_churn` / `total_underages` |
| 7 | What is the soft churn rate for U18 customers in the last month? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_soft_churn` / `total_underages` |
| 8 | How has churn evolved over the last 6 months? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_hard_churn`, `underage_soft_churn`, `month` |
| 9 | Which age group has the highest soft churn rate? | `2025_h2_okrs_kpis_baseline_dataset` + `monthly_underage_customers` | `soft_churn`, `customer_age_group` |

---

---

## 😊 NPS / Satisfaction

> **Note**: the `nps` column in `internal_nps_responses` is encoded as **-1** (detractor) / **0** (neutral) / **1** (promoter) — not the raw 0–10 score. For pre-calculated rNPS, use `grouped_dataset`.

| # | Question | Dataset | Key field |
|---|---|---|---|
| 10 | What is the current rNPS of active U18 customers? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_rnps` |
| 11 | What is the current rNPS of Graduates? | `2025_h2_okrs_kpis_grouped_dataset` | `graduates_rnps` |
| 12 | How has the rNPS of U18 and Graduates evolved over the last 6 months? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_rnps`, `graduates_rnps`, `month` |
| 13 | What is the distribution of promoters, neutrals, and detractors among U18? | `internal_nps_responses` + `monthly_underage_customers` | `nps` (-1/0/1), `nps_type = 'relationship'` |

---

---

## 🏦 Primary bank status (PBR / PBA)

> **PBR** = Principal Banking Relationship (Nubank is the primary bank). **PBA** = Principal Banking Account (broader definition). Monthly PBR = stock of Graduates who currently use Nubank as their primary bank. PBR D+90 = % of each graduation cohort that adopted PBR 3 months after becoming an adult.
> **Note**: when calculating PBR D+90 by cohort, always use `DISTINCT customer__id` in the cohort — `monthly_underage_customers` has 1 row per month, not per customer.

| # | Question | Dataset | Key field |
|---|---|---|---|
| 14 | How has PBR and PBA for Graduates evolved over recent months? | `2025_h2_okrs_kpis_grouped_dataset` | `graduates_pbr`, `graduates_pba` |
| 15 | What is the PBR D+90 by graduation cohort? | `monthly_underage_customers` (DISTINCT) + `customer_engagement_and_profitability` | `graduation_month`, `pbr`, `month = LAST_DAY(ADD_MONTHS(graduation_month, 3))` |

---

---

## 📦 Products and Features

> **Note**: adoption fields in `grouped_dataset` (`underage_money_boxes_adoption`, `overall_cc_adoption`, etc.) are **ratios (0–1)**, not counts or percentages. Multiply by 100 to get %.

| # | Question | Dataset | Key field |
|---|---|---|---|
| 16 | What is the Savings Boxes (Caixinhas) adoption rate among U18? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_money_boxes_adoption` (ratio) |
| 17 | What is the credit card adoption rate among U18? | `2025_h2_okrs_kpis_grouped_dataset` | `overall_cc_adoption` (ratio) |
| 18 | How many U18 customers ported a PIX key to Nubank in the last month? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_pix_key_claimed` (ratio) |
| 19 | What is the Caixinhas AUC, CC PV, and average spending ticket for U18? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_money_boxes_auc`, `monthly_cc_pv`, `avg_underage_total_spend` |

---

_More questions will be added as they are validated._
