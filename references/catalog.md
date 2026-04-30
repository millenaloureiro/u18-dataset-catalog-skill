# Dataset Catalog — Under 18 Segment

> **Central repository**: `nubank/itaipu`
> **Default branch**: `main`
> **Last updated**: 2026-04-23
> **Itaipu domain**: `under_eighteen`
> **Main ACG**: `acg.br.owner-squad.growth-brazil-under18`

---

## How to read this catalog

Each dataset has:
- **Itaipu path**: path in the itaipu repository (use via the `datasets()` function in the notebook)
- **ETL table**: table name in Databricks Unity Catalog
- **Description**: what it contains
- **When to use**: situations where this dataset is the right choice
- **Main fields**: most relevant columns for U18 analyses
- **Granularity**: what each row represents

---

## 📂 U18 Core Datasets (itaipu — `under_eighteen` domain)

Datasets owned by the U18 squad. Primary source for any analysis of the segment.

### `monthly-underage-customers`
- **Itaipu path**: `nu-br/dataset/monthly-underage-customers`
- **ETL table**: `br__dataset.monthly_underage_customers`
- **Description**: Monthly snapshot of U18 customers — includes active customers, Graduates, and underage status
- **When to use**: Base for any U18 analysis. Filter by `is__underage` for active vs. Graduates
- **Main fields**: `customer__id`, `month`, `is__underage`, `release_month`, `graduation_month`, `customer_age`, `customer_age_group`, `customer_age_range`
- **Granularity**: 1 row = 1 customer × 1 month

### `underage-current-snapshot`
- **Itaipu path**: `nu-br/dataset/underage-current-snapshot`
- **ETL table**: `br__dataset.underage_current_snapshot`
- **Description**: Current snapshot of actively U18 customers (1 row per customer_id)
- **When to use**: When you need the current, non-historical view of the U18 base
- **Main fields**: `customer__id`, `release_month`, `graduation_month`, `customer_age`, `customer_age_group`
- **Note**: does not have `customer_age_range`. The age group column in this table is `customer_age_group` (e.g. `00_08`, `09_12`, `13_15`, `16_17`, `18+`)
- **Granularity**: 1 row = 1 customer (current snapshot)

### `current-underage-customers-ids`
- **Itaipu path**: `nu-br/dataset/current-underage-customers-ids`
- **ETL table**: `br__dataset.current_underage_customers_ids`
- **Description**: List of IDs of currently underage customers
- **When to use**: Quick eligibility filters; joins to identify active U18 customers
- **Main fields**: `customer__id`
- **Granularity**: 1 row = 1 active U18 customer

### `underage-legal-guardians-relationship`
- **Itaipu path**: `nu-br/dataset/underage-legal-guardians-relationship`
- **ETL table**: `br__dataset.underage_legal_guardians_relationship`
- **Description**: Current relationship between U18 customers and their Legal Guardians / LG — includes demographic fields for both the LG and the underage customer
- **When to use**: Tier and income segment analyses for U18 (via LG); income segment for Graduates (via `inferred_income_segments`); LG counts; experiments with parental features
- **Main fields**: `customer__id`, `legal_guardian_customer__id`, `legal_guardian_income_segments`, `inferred_income_segments`, `guardianship_status`, `is__underage`, `customer_age_group`
- **Granularity**: 1 row = 1 U18 customer × legal guardian pair. The same `customer__id` may appear in more than 1 row if the customer has multiple Legal Guardians / LG.
- **Income segment logic**:
  - **Active U18**: use `legal_guardian_income_segments` — filter `guardianship_status IN ('active_group_lg_valid', 'inactive_group_graduation_lg_valid')` and `legal_guardian_income_segments != 'under_18'`. When there are multiple LGs, pick the highest priority: `high_income > super_core > mass_market`.
  - **Graduates**: use `inferred_income_segments` (income inferred from the customer themselves)
  - Exclude: `income_segments = 'under_18'` (no income defined)
- **Tier logic** (via join with `customer_kpis`):
  - **Active U18**: LG's tier, via join `legal_guardian_customer__id → customer_kpis.customer__id`. Priority: `ultravioleta > nubank-mais > roxinho`. Exclude `under_18` and `PJ`.
  - **Graduates**: customer's own tier directly via `customer_kpis`

### `underage-legal-guardians-historical-relationship`
- **Itaipu path**: `nu-br/dataset/underage-legal-guardians-historical-relationship`
- **ETL table**: `br__dataset.underage_legal_guardians_historical_relationship`
- **Description**: History of U18/legal guardian relationships (via Social Platform)
- **When to use**: Longitudinal analyses of family ties; detection of legal guardian changes
- **Main fields**: `customer__id`, `legal_guardian_customer__id`, `guardianship_status`, `guardianship_started_at`, `guardianship_ended_at`, `is_canonical_guardianship`, `is_current_or_latest_guardianship`, `lg_not_valid`, `underage_not_valid`
- **Granularity**: 1 row = 1 customer × legal guardian pair per period. The same `customer__id` may appear in more than 1 row if the customer has multiple Legal Guardians / LG.
- **Note**: does not have an `ended_at` column. To filter active relationships use `guardianship_status = 'active_group_lg_valid_underage_valid'` AND `is_canonical_guardianship = TRUE`.

### `underage-legal-guardians-customers`
- **Itaipu path**: `nu-br/dataset/underage-legal-guardians-customers`
- **ETL table**: `br__dataset.underage_legal_guardians_customers`
- **Description**: IDs of customers who are legal guardians of an underage customer
- **When to use**: Segmentation of legal guardians for communications, experiments targeting parents
- **Main fields**: `customer__id` (legal guardian)
- **Granularity**: 1 row = 1 legal guardian

### `underage-enablement`
- **Itaipu path**: `nu-br/dataset/underage-enablement`
- **ETL table**: `br__dataset.underage_enablement`
- **Description**: 1 row per U18 customer with boolean flags indicating which products are enabled
- **When to use**: Analysis of product adoption enabled for U18; segmentation by active product
- **Main fields**: `customer__id`, boolean flags per enabled product
- **Granularity**: 1 row = 1 U18 customer

### `underages-released-plus-60d-to-graduate`
- **Itaipu path**: `nu-br/dataset/underages-released-plus-60d-to-graduate`
- **ETL table**: `br__dataset.underages_released_plus_60d_to_graduate`
- **Description**: Customers who entered the U18 segment with more than 60 days until graduation
- **When to use**: Cohort analyses of customers with a longer lifetime in the segment
- **Main fields**: `customer__id`, `release_month`, `graduation_month`
- **Granularity**: 1 row = 1 customer

### `creche-underage-customers`
- **Itaipu path**: `nu-br/dataset/creche-underage-customers`
- **ETL table**: `br__dataset.creche_underage_customers`
- **Description**: IDs classified as underage customers via the Creche system
- **When to use**: U18 eligibility validation; cross-reference with other age classification systems
- **Main fields**: `customer__id`
- **Granularity**: 1 row = 1 customer

### `underage-eligible-list`
- **Itaipu path**: `nu-br/dataset/underage-eligible-list`
- **ETL table**: `br__dataset.underage_eligible_list`
- **Description**: IDs eligible for the Under18 widget rollout
- **When to use**: Defining the target population for U18 experiments and features
- **Main fields**: `customer__id`
- **Granularity**: 1 row = 1 eligible customer

---

## 📂 Customer Segmentation and Profile

### `br_segments_v5`
- **Itaipu path**: —
- **ETL table**: `br__dataset.br_segments_v5`
- **Description**: Income segmentation of BR customers by month. Filter `income_segments = "under_18"` identifies the segment
- **When to use**: Filter U18 customers by income segment; cross-reference with other datasets without using monthly_underage_customers
- **Main fields**: `customer__id`, `income_month` (alias `month`), `income_segments`, `sub_segments`, `customer_age_range`, `income_ensemble_monthly`, `graduated`, `flag_vulnerable_1sm`
- **Granularity**: 1 row = 1 customer × 1 month
- **Note**: field `graduated` (boolean) indicates whether the customer is a U18 Graduate. `income_segments` = A/B/C/D/E (do not use the literal value `"under_18"` — that is the value of the `income_segments` field in `br_segments_v5` only for customers with no income defined yet / underage customers)

### `customer_profile_segmentation`
- **Itaipu path**: —
- **ETL table**: `br__dataset.customer_profile_segmentation`
- **Description**: Customer profile segmentation — Ultravioleta flag, income segment, and customer type
- **When to use**: Identify Ultravioleta (UV) customers; segmentation by current income profile; cross-reference with U18/Graduates base
- **Main fields**: `customer__id`, `customer__is_uv` (boolean), `customer__income_segment`, `customer__type`
- **Granularity**: 1 row = 1 customer (current snapshot)
- **⚠️ Warning**: Owner is the VictimsProtection squad (Fraud) — requires access to the fraud domain for some fields

### `customer_id_to_customer_billing_address_state`
- **Itaipu path**: `nu-br/dataset/customer-id-to-customer-billing-address-state`
- **ETL table**: `br__dataset.customer_id_to_customer_billing_address_state`
- **Description**: Direct mapping of customer_id to the state (UF) of the current billing address
- **When to use**: Geographic analyses of U18 and Graduates; distribution by state; regional segmentation
- **Main fields**: `customer__id`, state (UF) — confirm exact column name for UF
- **Granularity**: 1 row = 1 customer (current UF)

### `customer_id_to_customer_shipping_address_state`
- **Itaipu path**: `nu-br/dataset/customer-id-to-customer-shipping-address-state`
- **ETL table**: `br__dataset.customer_id_to_customer_shipping_address_state`
- **Description**: Direct mapping of customer_id to the state (UF) of the current shipping address
- **When to use**: Alternative to billing address for geographic analyses; prefer billing address as the default
- **Main fields**: `customer__id`, state (UF) — confirm exact column name for UF
- **Granularity**: 1 row = 1 customer (current UF)

### `customer_device_aggregation_monthly`
- **Itaipu path**: `nu-br/dataset/customer-device-aggregation-monthly`
- **ETL table**: `br__dataset.customer_device_aggregation_monthly` ⚠️ confirm exact name
- **Description**: Aggregates device information per customer per month from Magnitude events. Allows understanding platform adoption (Android/iOS), device manufacturer and model over time.
- **When to use**: Monthly distribution of U18 by platform (Android vs iOS), manufacturer, or model; JOIN with `monthly_underage_customers` by `customer_id` and `month`
- **Main fields**: `customer_id`, `month`, `device_model`, `device_manufacturer`, `platform` (Android/iOS), `os_version` — ⚠️ column names to confirm via SQL
- **Granularity**: 1 row = 1 customer × 1 month
- **Field source**: Confluence "Mobile Geolocation Datasets" + "Revamping App Foundation Monitoring" (artur_raw_data / Magnitude)

### `customer_id_to_nu_device_id_snapshot`
- **Itaipu path**: `nu-br/dataset/customer-id-to-nu-device-id-snapshot`
- **ETL table**: `br__dataset.customer_id_to_nu_device_id_snapshot` ⚠️ confirm exact name
- **Description**: Current snapshot of the last device associated with each customer_id — contains model, manufacturer, and other device attributes
- **When to use**: Current (snapshot) distribution of U18 by platform or manufacturer without needing monthly aggregation; simpler than `customer_device_aggregation_monthly` for "today" questions
- **Main fields**: `customer_id`, `nu_device_id`, `device_model`, `device_manufacturer`, `platform`, `os_version` — ⚠️ names to confirm
- **Granularity**: 1 row = 1 customer_id (last known device)

### `acquisition_funnel`
- **Itaipu path**: —
- **ETL table**: `br__dataset.acquisition_funnel`
- **Description**: Acquisition funnel with customer release dates
- **When to use**: Cohort analyses by release date; proportion of U18 vs. adults in the funnel
- **Main fields**: `customer__id`, `released_at`, `is_canonical`
- **Granularity**: 1 row = 1 acquisition event

---

## 📂 Engagement and Activity

### `cross_product_customer_activity_v1`
- **Itaipu path**: —
- **ETL table**: `br__dataset.cross_product_customer_activity_v1`
- **Description**: Cross-product customer activity by month; includes valid and active customer flag
- **When to use**: Define hard churn (`!valid_nubank_customer_in_month`); calculate activity rate
- **Main fields**: `customer__id`, `savings_account__id`, `last_day_of_month` (alias `month`), `valid_nubank_customer_in_month`, `active_nubank_customer_in_month`
- **Granularity**: 1 row = 1 customer × 1 month

### `customer_kpis`
- **Itaipu path**: —
- **ETL table**: `br__dataset.customer_kpis`
- **Description**: Monthly customer KPIs including Nubank activity flag and customer tier
- **When to use**: Calculate monthly activity rate; get customer tier (U18 via LG, Graduates directly); complement `cross_product_customer_activity_v1`
- **Main fields**: `customer__id`, `month`, `active_nubank_customer_in_month`, `tier`
- **Granularity**: 1 row = 1 customer × 1 month
- **Tier note**: `tier` values = `roxinho`, `nubank-mais`, `ultravioleta`, `under_18`, `PJ`. For U18 analyses: LG's tier (join via `legal_guardian_customer__id`), excluding `under_18` and `PJ`

### `customer_engagement_and_profitability`
- **Itaipu path**: —
- **ETL table**: `br__dataset.customer_engagement_and_profitability`
- **Description**: Engagement and profitability per customer/month; includes Primary bank status metrics (PBR/PBA)
- **When to use**: Primary bank status analysis for Graduates; contribution margin; profitability metrics
- **Main fields**: `customer__id`, `month`, `contribution_margin`, `pbr`, `pbr_most_recent`, `pba`, `pba_most_recent`
- **Granularity**: 1 row = 1 customer × 1 month
- **⚠️ Warning**: for Primary bank status analyses, use **`pbr_most_recent`** and **`pba_most_recent`** — not `pbr` or `pba`.

---

## 📂 NPS and Satisfaction

### `internal-nps-responses`
- **Itaipu path**: `dataset/internal-nps-responses`
- **ETL table**: `br__dataset.internal_nps_responses`
- **Description**: Internal NPS responses per customer and month; includes relational and transactional NPS
- **When to use**: Calculate rNPS for U18 and Graduates; satisfaction analysis; NPS × behavior correlation
- **Main fields**: `customer__id`, `month`, `nps`, `nps_type`, `nps_category`, `survey_rating__rated_at`, `template_name`
- **Granularity**: 1 row = 1 survey response

> **Encoding of the `nps` column**: values are **-1** (detractor), **0** (neutral), **1** (promoter) — not the raw 0–10 score. NULL = no response.
> **U18 note**: For U18 oversampling, filter `template_name = "cmss--relationship--continuous-monitoring--under-18-ad-hoc--survey-hub"`. For relational rNPS of the full base (includes U18), filter `nps_type = "relationship"` and `nps_category = "continuous_monitoring"` and join with `monthly_underage_customers`.

---

## 📂 Products and Features

### `money_boxes_daily_custody`
- **Itaipu path**: —
- **ETL table**: `br__dataset.money_boxes_daily_custody`
- **Description**: Daily custody of Savings Boxes (Caixinhas) per customer
- **When to use**: Calculate Savings Boxes (Caixinhas) adoption, AUC (assets under custody), and average balance for U18
- **Main fields**: `customer__id`, `date`, `month`, `custody_value`
- **Granularity**: 1 row = 1 customer × 1 day

### `investments_money_boxes_flow`
- **Itaipu path**: —
- **ETL table**: `br__dataset.investments_money_boxes_flow`
- **Description**: Savings Boxes (Caixinhas) movements (deposits and withdrawals) per customer
- **When to use**: Analyze frequency of Savings Boxes (Caixinhas) usage, inflow volume, U18 saving behavior
- **Main fields**: `customer__id`, `date`, `month`, `movimentation_type` (purchase/redemption), `movimentation_amount`
- **Granularity**: 1 row = 1 movement

### `abcard_key_integrity`
- **Itaipu path**: —
- **ETL table**: `br__dataset.abcard_key_integrity`
- **Description**: Integrity of ABCard accounts (additional card linked to the legal guardian's account)
- **When to use**: Analyze ABCard adoption and activation by U18 customers
- **Main fields**: `account__id`, `customer__id`
- **Granularity**: 1 row = 1 ABCard account

### `account_key_integrity`
- **Itaipu path**: —
- **ETL table**: `br__dataset.account_key_integrity`
- **Description**: Integrity of credit card (CC) accounts per customer; filterable by primary/complete
- **When to use**: Determine CC account creation date; `cc_account_created` flag in baseline
- **Main fields**: `customer__id`, `account__id`, `created_at`, `created_month`, `debug__is_primary`, `debug__is_complete`
- **Granularity**: 1 row = 1 account

### `credit_card_daily_snapshot`
- **Itaipu path**: —
- **ETL table**: `br__dataset.credit_card_daily_snapshot`
- **Description**: Daily snapshot of credit cards by relationship and status
- **When to use**: Card status at end of month; identify additional cards
- **Main fields**: `relationship__id`, `card__id`, `is_additional_card`, `date`, `month`, `credit_card_status`, `add_card_creation_month`
- **Granularity**: 1 row = 1 card × 1 day

### `additional_card_relationship_daily_snapshot`
- **Itaipu path**: —
- **ETL table**: `br__dataset.additional_card_relationship_daily_snapshot`
- **Description**: Daily snapshot of additional card relationships
- **When to use**: Purchase volume with ABCard; additional card adoption by U18
- **Main fields**: `customer__id` (holder), `relationship__id`, `date`, `month`, `card__id`
- **Granularity**: 1 row = 1 additional card relationship × 1 day

---

## 📂 Financial Transactions

### `settled-transactions-with-dissendium`
- **Itaipu path**: `dataset/settled-transactions-with-dissendium`
- **ETL table**: `br__dataset.settled_transactions_with_dissendium`
- **Description**: Settled credit card transactions enriched with Dissendium
- **When to use**: Identify first CC transaction (activation date); purchase volume per account
- **Main fields**: `account__id`, `transaction__time`, `transaction__id`, `transaction__amount`
- **Granularity**: 1 row = 1 settled transaction

### `clearing_info`
- **Itaipu path**: —
- **ETL table**: `br__dataset.clearing_info`
- **Description**: Credit card clearing information (monthly purchase volume)
- **When to use**: Calculate monthly CC purchase volume (PV) per account and card
- **Main fields**: `account__id`, `card__id`, `date`, `month`, `transaction_amount_brl`, `transaction__id`, `entry_index`
- **Granularity**: 1 row = 1 clearing entry

### `transfer_outs_category`
- **Itaipu path**: —
- **ETL table**: `br__dataset.transfer_outs_category`
- **Description**: Outgoing transfers with categorization (self-transfer, external, etc.)
- **When to use**: Calculate transfer out volume; identify self-transfers (portability)
- **Main fields**: `sender_customer__id`, `transfer_out__amount`, `transfer_out__id`, `receiver_category`, `transfer_kind`, `transfer_out__succeeded_at`, `transfer_out__post_date`, `transfer_out__status`
- **⚠️ Warning**: does not have a `month` column — derive with `LAST_DAY(transfer_out__post_date)`. Success status = `transfer_out_status__successful`.
- **Granularity**: 1 row = 1 outgoing transfer

### `gba-all-transfers-in`
- **Itaipu path**: `nu-br/dataset/gba-all-transfers-in`
- **ETL table**: `br__dataset.gba_all_transfers_in`
- **Description**: All incoming transfers (PIX, TED, etc.) per customer
- **When to use**: Calculate monthly incoming volume; analyze Primary bank status via incoming transfers
- **Main fields**: `customer__id`, `transfer_in__id`, `transfer_in__created_at`, `transfer_in__succeeded_at`, `transfer_in__amount`, `month`
- **Granularity**: 1 row = 1 incoming transfer

### `debit_purchases` (br__core)
- **Itaipu path**: —
- **ETL table**: `br__core.debit_purchases`
- **Description**: Debit purchases per savings account
- **When to use**: Calculate monthly debit purchase volume (PV) per customer; U18 total_spend
- **Main fields**: `savings_account__id`, `purchase__id`, `purchase__final_amount`, `purchase__occurred_at`, `month`
- **Granularity**: 1 row = 1 debit purchase

### `pix_alias_claims`
- **Itaipu path**: —
- **ETL table**: `br__dataset.pix_alias_claims`
- **Description**: PIX key portability requests (incoming and outgoing)
- **When to use**: Analyze PIX key portability as a proxy for Primary bank status (`key_claimed` = key coming to Nubank, `key_lost` = key leaving)
- **Main fields**: `customer__id`, `claim__type`, `claim__status`, `claim__direction`, `claimer__customer_type`, `month`
- **Granularity**: 1 row = 1 portability request

---

## 📂 Fraud

### `fraud_fraudsters_and_suspects_big_mama_reports_metrics`
- **Itaipu path**: —
- **ETL table**: `br__dataset.fraud_fraudsters_and_suspects_big_mama_reports_metrics`
- **Description**: Confirmed fraudsters and suspects data with the date of first occurrence
- **When to use**: Cross-reference with CSI incidents to classify whether a victim was a fraudster; calculate fraud rate
- **Main fields**: `customer__id`, `first_fraudster_at`
- **Granularity**: 1 row = 1 fraudster/suspect

### `mule_accounts_all_contestations`
- **Itaipu path**: —
- **ETL table**: `br__dataset.mule_accounts_all_contestations`
- **Description**: Accounts identified as mule accounts with identification date
- **When to use**: Calculate mule account rate among U18; fraud monitoring
- **Main fields**: `customer__id`, `fraudster_at`, `contested_amount`, `recovery`, `report__reason`, `report__source`
- **Granularity**: 1 row = 1 mule account contestation
- **⚠️ Warning**: does not have a `month` column — derive with `LAST_DAY(CAST(fraudster_at AS DATE))`.

> **Note**: CSI (Central de Segurança de Incidentes) data is accessed via `csiMovementsCensored` from the import `/squads/loss-mitigation/Third-Party-Fraud/BeSec/BeSec-Imports-uc`.

---

## 📂 Customer Snapshots (br__core)

### `customer_daily_snapshot`
- **Itaipu path**: —
- **ETL table**: `br__core.customer_daily_snapshot`
- **Description**: Daily snapshot of individual customers (PF) with account status and full address
- **When to use**: Total Nubank customer count (U18 vs. adults); savings/CC account status; geographic analyses by state/city
- **Main fields**: `customer__id`, `customer_type`, `savings_account__id`, `savings_account__status`, `credit_card_account__status`, `date`, `month`, `customer__billing_address_state`, `customer__billing_address_city`, `customer__shipping_address_state`, `customer__shipping_address_city`
- **Granularity**: 1 row = 1 customer × 1 day
- **Geographic note**: `customer__billing_address_state` is the most reliable field for UF. For a lightweight lookup (UF only, without other columns), use `customer_id_to_customer_billing_address_state`

### `credit_card_account_current_snapshot`
- **Itaipu path**: —
- **ETL table**: `br__core.credit_card_account_current_snapshot`
- **Description**: Current snapshot of credit card accounts
- **When to use**: Joins with ABCard to get current CC account status
- **Main fields**: `account__id`, `customer__id`, `credit_card_account__created_at`, `credit_card_account__status`
- **Granularity**: 1 row = 1 credit card account (current snapshot)

---

## 📂 Output Tables — North Star Revamp (usr.under18)

Tables generated by the North Star Revamp project. Source for U18 QuickSight dashboards.

### `2025_h2_okrs_kpis_baseline_dataset`
- **ETL table**: `usr.under18.2025_h2_okrs_kpis_baseline_dataset`
- **Description**: Baseline dataset combining all U18 datasets at customer × month level. Contains metrics for churn, CC, Savings Boxes (Caixinhas), PIX, NPS, activity, and profitability
- **When to use**: Base for any granular U18 analysis; building new KPIs; input for the WOE/IV PBR model
- **Main fields**: `customer__id`, `month`, `is__underage`, `months_after_release`, `is__hard_churn`, `soft_churn`, `nps`, `pbr`, `pba`, `contribution_margin`, `cc_purchase_volume`, `total_spend`, `active_money_boxes_customer`, `key_claimed`, `key_lost`, and other product metrics
- **Granularity**: 1 row = 1 customer × 1 month

### `2025_h2_okrs_kpis_grouped_dataset`
- **ETL table**: `usr.under18.2025_h2_okrs_kpis_grouped_dataset`
- **Description**: Dataset aggregated by month with all OKRs and KPIs for the U18 segment (underages + graduates)
- **When to use**: Feed QuickSight dashboards; track monthly OKRs; executive reports
- **Main fields**: `month`, `total_underages`, `graduates_w_cc`, `abc_active_users`, `monthly_cc_pv`, `underage_rnps`, `graduates_rnps`, `graduates_pbr`, `graduates_pba`, `underage_money_boxes_adoption`, `underage_soft_churn`, `underage_pix_key_claimed`
- **Granularity**: 1 row = 1 month

### `overview_segments_grouped_dataset_overall`
- **ETL table**: `usr.under18.overview_segments_grouped_dataset_overall`
- **Description**: Dataset aggregated by month with all OKRs/KPIs for the U18 segment, segmented by `type` (customer_age_group / tier / income_segments_group). Union of three partial datasets.
- **When to use**: KPI analyses by age group, tier, or income segment. Primary source for questions like "which tier has the highest PBR?" or "which income segment has the highest Savings Boxes (Caixinhas) rate?"
- **Main fields**: `month`, `agg_column` (dimension value), `type` (dimension: age_group/tier/income), `total_underages`, `graduates_w_cc`, `abc_active_users`, `monthly_cc_pv`, `rnps`, `activity_rate`, `soft_churn`, `hard_churn`, `released_accounts`, `money_boxes_adoption`, `money_boxes_auc`, `avg_total_spend`, `customers_pix_key_claimed`, `total_legal_guardians`
- **Granularity**: 1 row = 1 month × 1 dimension value × 1 dimension type
- **Generated by**: notebook `[2025-12][Updated] QuickSight Segments Monitoring Base Dataset.ipynb`
- **Intermediate tables** (generated monthly with suffix `_YYYYMM`):
  - `usr.under18.overview_segments_grouped_dataset_by_age_group_YYYYMM`
  - `usr.under18.overview_segments_grouped_dataset_by_tier_YYYYMM`
  - `usr.under18.overview_segments_grouped_dataset_by_income_segments_YYYYMM`
- **⚠️ Warning**: `type` values = `customer_age_group`, `tier`, `income_segments_group`. Filter by `type` before aggregating to avoid double-counting.

### `fraud_rate_dataset`
- **ETL table**: `usr.under18.fraud_rate_dataset`
- **Description**: Monthly fraud rate for U18 customers, segmented by age group (`0-12`, `13-17`, `0-17`)
- **When to use**: Fraud monitoring in the segment; comparison by age group
- **Main fields**: `month`, `customer_age_range`, `fraud_rate`
- **Granularity**: 1 row = 1 month × 1 age group
- **⚠️ Warning**: `fraud_rate` is already in % — do not multiply. `month` uses the first day of the month (`2026-03-01`), unlike other tables which use `LAST_DAY`.

---

## 🔗 Relationships between datasets

```
monthly_underage_customers (customer__id, month)  ← MAIN BASE
    ├── cross_product_customer_activity_v1     (customer__id, month)
    ├── customer_engagement_and_profitability  (customer__id, month)
    ├── customer_kpis                          (customer__id, month)
    ├── internal-nps-responses                 (customer__id, month)
    ├── transfer_outs_category                 (customer__id, month)
    ├── gba-all-transfers-in                   (customer__id, month)
    ├── money_boxes_daily_custody              (customer__id, month)
    ├── investments_money_boxes_flow           (customer__id, month)
    ├── pix_alias_claims                       (customer__id, month)
    └── underage_legal_guardians_relationship  (customer__id)
            └── legal_guardian_customer__id

account_key_integrity (customer__id → account__id)
    ├── clearing_info                          (account__id, month)
    ├── credit_card_daily_snapshot             (card__id, month)
    └── settled-transactions-with-dissendium   (account__id)

abcard_key_integrity (customer__id → account__id)
    └── additional_card_relationship_daily_snapshot (relationship__id, month)
            └── credit_card_daily_snapshot     (relationship__id, month)

cross_product_customer_activity_v1 (savings_account__id)
    └── debit_purchases                        (savings_account__id, month)
```

**Universal join field**: `customer__id` — present in all customer datasets.

---

## ✏️ How to add a new dataset

```markdown
### `dataset-name`
- **Itaipu path**: `nu-br/dataset/dataset-name` (or `—` if not itaipu)
- **ETL table**: `schema.table`
- **Description**: 
- **When to use**: 
- **Main fields**: 
- **Granularity**: 
```
