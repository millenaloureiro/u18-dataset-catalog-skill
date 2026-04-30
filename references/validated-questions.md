# Validated Questions — U18 Dataset Catalog

> **How this file works**:
> Each question here has been reviewed and approved by the user (Millena Loureiro, BA for the U18 segment).
> The skill's opening menu reads **this file** to display options by category.
> Do not add questions here without validation — use `faq.md` for questions tested via Databricks
> but not yet reviewed by the user.
>
> **Format of each entry**:
> - **Question**: exactly as the user might ask it
> - **Dataset(s)**: ETL table(s) to use
> - **Core logic**: the central field or filter of the answer
> - **Validated on**: approval date
> - **Notes**: precision alerts, edge cases, important definitions

---

## 👤 [1] U18 Customer Base

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V01 | How many active U18 customers does Nubank have today? | `underage_current_snapshot` | `COUNT(DISTINCT customer__id)` | 2026-04-23 | Result on 23/04/2026: **6,466,865**. Snapshot may not reflect releases/graduations from the current day. |
| V02 | How many customers graduated in a given month? | `monthly_underage_customers` | `COUNT(DISTINCT customer__id)` WHERE `graduation_month = LAST_DAY('<month>')` | 2026-04-23 | Ex: March/2026 = 108,511. `graduation_month` is a fixed customer attribute — always pass the last day of the month. |
| V03 | What is the distribution by age group (current)? | `underage_current_snapshot` | `GROUP BY customer_age_group` | 2026-04-23 | On 23/04/2026: 00-08 (1.9%), 09-12 (17.9%), 13-15 (41.3%), 16-17 (38.9%), 18+ (0.1% — processing window, disregard). |
| V04 | How many U18 customers had a release in the last month? | `underage_current_snapshot` | `release_month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))` | 2026-04-23 | Ex: March/2026 = 254,438. May undercount customers who joined and already graduated in the same month; for full accuracy use `monthly_underage_customers`. |
| V05 | How many U18 customers have a graduation scheduled in the next 3 months? | `underage_current_snapshot` | `graduation_month > CURRENT_DATE AND graduation_month <= LAST_DAY(ADD_MONTHS(CURRENT_DATE, 3))` | 2026-04-23 | On 23/04/2026: 359,400 total (Apr: 29,868, May: 113,876, Jun: 107,217, Jul: 108,439). Deterministic field. |

---

## 📉 [2] Churn (hard and soft)

> **Soft churn** = the event of completing 4 consecutive months of inactivity (for customers who were previously active).
> It is not a state — it is the month in which the customer "enters" churn. Always use the last closed month.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V06 | What is the U18 hard churn rate in the last closed month? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_hard_churn / total_underages`, month prior to current | 2026-04-23 | Mar/2026: 509 customers, 0.01%. April is open — do not use as reference. |
| V07 | What is the U18 soft churn rate in the last closed month? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_soft_churn / total_underages`, month prior to current | 2026-04-23 | Mar/2026: 17,994 customers, 0.29%. ~35x more than hard churn. April is open — do not use. |
| V08 | How has churn evolved over the last 6 months? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_hard_churn`, `underage_soft_churn`, ORDER BY `month` DESC LIMIT 7 (discard open month) | 2026-04-23 | Hard churn stable at 0.01%. Soft churn between 0.27%–0.29% (Oct/25–Mar/26). Base grew 13% in the period. |
| V09 | Which age group has the highest soft churn rate? | `2025_h2_okrs_kpis_baseline_dataset` + `monthly_underage_customers` | JOIN by `customer__id` and `month`, `SUM(soft_churn)/COUNT(DISTINCT customer__id)` by `customer_age_group` | 2026-04-23 | Mar/2026: 00-08 (0.63%), 16-17 (0.44%), 09-12 (0.37%), 13-15 (0.32%). Hard churn irrelevant for this analysis — minimal impact (0.01%). |

---

## ⭐ [3] NPS / Satisfaction

> **Encoding**: `nps` in `internal_nps_responses` is **-1** (detractor), **0** (neutral), **1** (promoter).
> For pre-calculated rNPS, use `grouped_dataset`. For granular analysis, use `internal_nps_responses`.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V10 | What is the current rNPS of active U18 customers? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_rnps`, month prior to current | 2026-04-23 | Mar/2026: 61.1. Above 50 = excellent. Calculated on relational NPS by sampling. |
| V11 | What is the current rNPS of Graduates? | `2025_h2_okrs_kpis_grouped_dataset` | `graduates_rnps`, month prior to current | 2026-04-23 | Mar/2026: 69.4 — 8 points above active U18. Stable (Apr/26 also 69.4). |
| V12 | How has the rNPS of U18 and Graduates evolved over the last 6 months? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_rnps`, `graduates_rnps`, ORDER BY `month` DESC LIMIT 7 (discard open month) | 2026-04-23 | U18: 61–63; Graduates: 66–69. Gap of ~6–8 pts stable. No deterioration in the period. |
| V13 | What is the distribution of promoters, neutrals, and detractors among U18? | `internal_nps_responses` + `monthly_underage_customers` | JOIN by `customer__id` and `month`, `nps_type = 'relationship'`, `nps_category = 'continuous_monitoring'`, `is__underage = TRUE` | 2026-04-23 | Mar/2026: promoters 74.1%, neutrals 12.8%, detractors 13.1% (61,980 respondents). Implicit rNPS 61.0 — consistent with V10. |

---

## 🏦 [4] Primary bank status (PBR / PBA)

> **PBR** = Principal Banking Relationship (Nubank as primary bank).
> **PBA** = Principal Banking Account (broader definition).
> When calculating PBR D+90 by cohort, use `DISTINCT customer__id` — `monthly_underage_customers` has 1 row/month, not 1/customer.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V14 | How has PBR and PBA for Graduates evolved over recent months? | `2025_h2_okrs_kpis_grouped_dataset` | `graduates_pbr * 100`, `graduates_pba * 100`, ORDER BY `month` DESC LIMIT 7 | 2026-04-23 | Mar/2026: PBR 46.6%, PBA 48.2%. Peak Dec/25 (48.8%). April NULL = expected. **When querying `customer_engagement_and_profitability` directly, use `pbr_most_recent` and not `pbr`.** |
| V15 | What is the PBR D+90 by graduation cohort? | `monthly_underage_customers` (DISTINCT) + `customer_engagement_and_profitability` | `DISTINCT customer__id` by cohort, JOIN on `month = LAST_DAY(ADD_MONTHS(graduation_month, 3))`, `pbr_most_recent = 1` | 2026-04-23 | Jul–Sep/25: ~38%; Oct–Dec/25: ~35–36%. `pbr_most_recent` is BIGINT (use `= 1`). Cohorts without a closed D+90 return zero. |

---

## 📦 [5] Products and Features

> **Note**: adoption fields in `grouped_dataset` (`underage_money_boxes_adoption`, `overall_cc_adoption`, etc.)
> are **ratios (0–1)**, not ready-made percentages. Multiply by 100 to get %.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V16 | What is the Savings Boxes (Caixinhas) adoption rate among U18? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_money_boxes_adoption * 100` | 2026-04-23 | Mar/2026: 39.8%. Stable between 38–40% over recent months. Column is a ratio — multiply by 100 for %. |
| V17 | What is the adoption rate of the credit card linked to the legal guardian among U18? | `2025_h2_okrs_kpis_grouped_dataset` | `overall_cc_adoption * 100` | 2026-04-23 | Mar/2026: 7.5%. Covers ABCard and additional credit card from the legal guardian issued to the underage customer. Underage customers cannot have their own CC. Gradual growth Jan–Mar/26. |
| V18 | How many U18 customers ported a PIX key to Nubank in the last month? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_pix_key_claimed * total_underages` for absolute volume | 2026-04-23 | Mar/2026: ~18,342 customers, rate 0.29%. Absolute number is estimated (ratio × total). For exact figures use `pix_alias_claims`. |
| V19 | What is the Caixinhas AUC, CC PV, and average spending ticket for U18? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_money_boxes_auc`, `monthly_cc_pv`, `avg_underage_total_spend` | 2026-04-23 | Mar/2026: AUC R$765.9MM, CC PV R$238.8MM, avg ticket R$575.72. AUC = total balance (not deposits). Ticket over active customers. |

---

## 💸 [6] Transfers and Receipts

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V20 | What is the volume of transfers sent and received by U18 in the month? | `2025_h2_okrs_kpis_baseline_dataset` | `SUM(transfer_out__amount)`, `SUM(transfer_in__amount)`, filter `is__underage = TRUE` and desired month | 2026-04-23 | Mar/2026: out R$3.1B (4.9M customers), in R$3.8B (5.1M customers). Use baseline — `transfer_outs_category` has no `month` column (derive from `transfer_out__post_date`). |

---

## 👨‍👩‍👧 [7] Legal Guardians / LG

> Use `underage_legal_guardians_historical_relationship` for longitudinal analyses.
> Use `underage_legal_guardians_relationship` for the current relationship snapshot.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V22 | How many unique legal guardians are registered? | `underage_legal_guardians_historical_relationship` | `COUNT(DISTINCT legal_guardian_customer__id)` WHERE `guardianship_status = 'active_group_lg_valid_underage_valid'` AND `is_canonical_guardianship = TRUE` | 2026-04-23 | 5,720,780 unique active LGs. Proportion ~1:1 with U18 base. Do not use `ended_at` — it does not exist in this table. |
| V23 | How many U18 customers have no active LG? | `underage_legal_guardians_historical_relationship` + `underage_legal_guardians_relationship` | 2-step logic (Spark) — categories: `legal_guardian_with_cancelled_account` (~1,300) and `legal_guardian_without_released_account` (~84). Ignore `no_or_invalid_consent`. | 2026-04-23 | Total ~1,384 U18 customers without an active LG. Not replicable in plain SQL — use the specific U18 notebook. Numbers validated by the team. |
| V24 | How many U18 customers have multiple legal guardians? | `underage_legal_guardians_relationship` | `GROUP BY customer__id HAVING COUNT(DISTINCT legal_guardian_customer__id) > 1` | 2026-04-23 | ~21–22k U18 customers (21,713 via filtered history; 22,364 via current snapshot). Typically children of separated couples. |

---

## 🚨 [8] Fraud

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V25 | What is the monthly fraud rate by U18 age group? | `usr.under18.fraud_rate_dataset` | `fraud_rate` by `customer_age_range` and `month` — **column already in %**, do not multiply | 2026-04-23 | Mar/2026: 0-12 (0.41%), 13-17 (1.42%), 0-17 (0.65%). `month` uses the first day of the month (not LAST_DAY). April is open month. |
| V26 | How many U18 customers were identified as mule accounts in the last month? | `mule_accounts_all_contestations` + `monthly_underage_customers` | JOIN by `LAST_DAY(CAST(fraudster_at AS DATE)) = month`, `is__underage = TRUE` | 2026-04-23 | Mar/2026: 817 customers (0.013% of the base). Table has no `month` column — derive from `fraudster_at`. May have lag between occurrence and identification. |

---

## 📈 [9] Aggregated OKRs and KPIs

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V27 | What is the total number of underages and Graduates with CC over recent months? | `2025_h2_okrs_kpis_grouped_dataset` | `total_underages`, `graduates_w_cc`, `month` | 2026-04-23 | Oct/25: 5.5M U18, 262k Graduates with CC; Mar/26: 6.3M U18, 668k Graduates with CC (+154% in `graduates_w_cc` over 6 months). |
| V28 | What are the main KPIs for the last closed month? | `2025_h2_okrs_kpis_grouped_dataset` | all fields, `month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))` | 2026-04-23 | Mar/2026: 6.3M U18, hard churn 0.008%, soft churn 0.29%, rNPS 61.1, Graduates PBR 46.6%, Caixinhas 39.8%, avg ticket R$575.72. PBR/PBA return NULL in open month. |

---

## 🧬 [10] Demographics

> Profile and distribution analyses of the U18 base across different dimensions.
> Pre-calculated source for tier, income, and age group: `overview_segments_grouped_dataset_overall` (filter by `type`).
> For geo: `customer_id_to_customer_billing_address_state` (state) or `customer_daily_snapshot` (state + city).
> For device: `customer_device_aggregation_monthly` (monthly) or `customer_id_to_nu_device_id_snapshot` (current snapshot).

### Tier

> **U18 Tier** = inherited from the LG via `underage_legal_guardians_relationship` → join with `customer_kpis`. Priority: ultravioleta > nubank-mais > roxinho. Exclude `under_18` and `PJ`.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V29 | What is the distribution of U18 customers by legal guardian tier? | `overview_segments_grouped_dataset_overall` | `type = 'tier'`, `GROUP BY agg_column`, `SUM(total_underages)`, month prior to current | 2026-04-30 | Values: [to be validated]. `agg_column` = tier name. Filter `agg_column IS NOT NULL`. |
| V30 | What are the KPIs by tier (rNPS, soft churn, Caixinhas, CC PV)? | `overview_segments_grouped_dataset_overall` | `type = 'tier'`, `AVG(rnps)`, `SUM(soft_churn)/SUM(total_underages)`, `AVG(money_boxes_adoption)`, `SUM(monthly_cc_pv)` | 2026-04-30 | Values: [to be validated]. `money_boxes_adoption` is a ratio — multiply by 100 for %. |

### Income Segment

> **U18 income segment** = `legal_guardian_income_segments` in `underage_legal_guardians_relationship`. Filter `guardianship_status IN ('active_group_lg_valid', 'inactive_group_graduation_lg_valid')`. Priority: high_income > super_core > mass_market.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V31 | What is the distribution of U18 customers by LG income segment? | `overview_segments_grouped_dataset_overall` | `type = 'income_segments_group'`, `GROUP BY agg_column`, `SUM(total_underages)`, month prior to current | 2026-04-30 | Values: [to be validated]. `agg_column` = income segment name. Filter `agg_column IS NOT NULL`. |
| V32 | What are the KPIs by income segment (rNPS, soft churn, Caixinhas, CC PV)? | `overview_segments_grouped_dataset_overall` | `type = 'income_segments_group'`, `AVG(rnps)`, `SUM(soft_churn)/SUM(total_underages)`, `AVG(money_boxes_adoption)`, `SUM(monthly_cc_pv)` | 2026-04-30 | Values: [to be validated]. Compare high_income vs mass_market for prioritization. |

### Age Group — Expanded KPIs

> Complements V03 (distribution) and V09 (soft churn by age group). More complete source: enables cross-dimensional age group × KPI in a single table.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V33 | What are the full KPIs by age group (rNPS, soft churn, Caixinhas)? | `overview_segments_grouped_dataset_overall` | `type = 'customer_age_group'`, `AVG(rnps)`, `SUM(soft_churn)/SUM(total_underages)`, `AVG(money_boxes_adoption)`, month prior to current | 2026-04-30 | Values: [to be validated]. Replaces V09 for full analyses (adds rNPS and Caixinhas by age group). |

### Geographic (State / Region)

> ⚠️ Exact column name for state in `customer_id_to_customer_billing_address_state` pending confirmation via SQL.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V38 | What is the distribution of active U18 customers by state? | `underage_current_snapshot` + `customer_id_to_customer_billing_address_state` | JOIN by `customer__id`, `GROUP BY` state, `COUNT(DISTINCT customer__id)` | 2026-04-30 | Values: [to be validated]. Use billing address as default. For a lightweight lookup without extra columns, prefer `customer_id_to_customer_billing_address_state` over `customer_daily_snapshot`. |
| V39 | What is the distribution of U18 customers by region of Brazil (North, Northeast, etc.)? | `underage_current_snapshot` + `customer_id_to_customer_billing_address_state` | JOIN by `customer__id`, `CASE WHEN` to map state → region, `GROUP BY` region | 2026-04-30 | Values: [to be validated]. No native region field — requires manual mapping in SQL. |
| V40 | Which state has the highest concentration of U18 customers relative to the overall Nubank base? | `underage_current_snapshot` + `customer_id_to_customer_billing_address_state` + `customer_daily_snapshot` | U18 by state / total customers by state × 100 | 2026-04-30 | Values: [to be validated]. Identifies states with the highest "U18 penetration" — useful for prioritizing regional features. |

### Device / Platform

> Source: Magnitude events — covers customers who opened the app during the period.
> ⚠️ Exact column names pending validation via SQL (`platform`, `device_manufacturer`, `device_model`, `os_version`).

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V41 | What is the distribution of U18 customers by platform (Android vs iOS)? | `monthly_underage_customers` + `customer_device_aggregation_monthly` | JOIN by `customer_id` and `month`, `GROUP BY platform`, `COUNT(DISTINCT customer_id)` | 2026-04-30 | Values: [to be validated]. For current snapshot: `customer_id_to_nu_device_id_snapshot` + `underage_current_snapshot`. |
| V42 | What is the distribution of U18 customers by device manufacturer (Samsung, Apple, Xiaomi, etc.)? | `monthly_underage_customers` + `customer_device_aggregation_monthly` | JOIN by `customer_id` and `month`, `GROUP BY device_manufacturer`, `COUNT(DISTINCT customer_id)` | 2026-04-30 | Values: [to be validated]. `device_manufacturer` has ~420 distinct values with capitalization variations — use `UPPER()` in the query. |
| V43 | What is the most common OS version among U18 customers (Android and iOS separately)? | `monthly_underage_customers` + `customer_device_aggregation_monthly` | JOIN by `customer_id` and `month`, `GROUP BY platform, os_version`, `COUNT(DISTINCT customer_id) DESC` | 2026-04-30 | Values: [to be validated]. Relevant for minimum app version decisions. |

---

## 🎓 [11] Graduates — Profile and Behavior

> Complements the NPS questions (V11, V12), primary bank status (V14, V15) and OKRs (V27).
> **Graduate** = `monthly_underage_customers` WHERE `is__underage = FALSE AND graduation_month IS NOT NULL`.
> For income segment: field `inferred_income_segments` in `underage_legal_guardians_relationship` (customer's own income, not the LG's).
> For primary bank status: use `pbr_most_recent` (not `pbr`) in `customer_engagement_and_profitability`.

| # | Question | Dataset(s) | Core logic | Validated on | Notes |
|---|---|---|---|---|---|
| V34 | How many unique Graduates does Nu have in the current month? | `monthly_underage_customers` | `is__underage = FALSE AND graduation_month IS NOT NULL`, `COUNT(DISTINCT customer__id)`, `month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))` | 2026-04-30 | Values: [to be validated]. Ref: V27 shows `graduates_w_cc` 262k (Oct/25) → 668k (Mar/26), but that field is only Graduates with CC — total volume is higher. |
| V35 | What is the activity rate of Graduates in the first months after graduation? | `monthly_underage_customers` + `customer_kpis` | JOIN by `customer__id` and `month = LAST_DAY(ADD_MONTHS(graduation_month, N))`, `active_nubank_customer_in_month = TRUE`, GROUP BY cohort | 2026-04-30 | Values: [to be validated]. Enables measuring retention at D+1, D+3, D+6 by cohort. |
| V36 | What is the income segment distribution of Graduates? | `underage_legal_guardians_relationship` | `inferred_income_segments`, join with `monthly_underage_customers WHERE is__underage = FALSE`, exclude NULL and `'under_18'` | 2026-04-30 | Values: [to be validated]. Graduates use `inferred_income_segments` (own income) — different from U18, which uses `legal_guardian_income_segments`. Compare with V31 to see segment migration. |
| V37 | How does PBR evolve for Graduates at D+30, D+60, D+90, and D+180 by cohort? | `monthly_underage_customers` (DISTINCT) + `customer_engagement_and_profitability` | For each D+N: `month = LAST_DAY(ADD_MONTHS(graduation_month, N))`, `pbr_most_recent = 1`, GROUP BY cohort | 2026-04-30 | Expansion of V15 (D+90 only). `pbr_most_recent` is BIGINT (`= 1`). Cohorts without a closed D+N return zero. |

---

## ✏️ How to add a validated question

```markdown
| V## | Exact question | `etl_dataset` | field or logic | YYYY-MM-DD | notes |
```

Rule: only add after explicit approval from the user.
