---
name: u18-dataset-catalog
description: >
  Centralized dataset catalog for the Under 18 (U18) segment at Nubank.
  Use this skill WHENEVER the user asks to perform data analysis, reports,
  explore data on underage customers, product metrics, engagement,
  primary bank status, churn, fraud, or any task involving U18 segment data.
  Before any data action, consult this catalog to identify which
  datasets to use, which ETL table to access, and how to use them correctly.
  Direct command: /u18-dataset-catalog
  Triggers: "analyze the data on", "what data do we have about", "show me the dataset",
  "load the data", "run a report on", "explore the data", "I want to see metrics on",
  "what does churn look like", "primary bank status of graduates", "U18 fraud rate".
compatibility:
  tools:
    - databricks-nubank-sql (MCP) — to query ETL tables via SQL
    - databricks-notebooks (MCP) — to run Databricks notebooks
---

# Dataset Catalog Skill — Under 18 Segment

## Objective

This skill exists so that Claude knows, before any analysis or data task,
**which datasets exist in the U18 segment**, **which ETL table to use in Databricks**, and
**in which situations each one should be consulted**.

The catalog covers datasets owned by the U18 squad (repository `nubank/itaipu`),
`br__dataset`, `br__core` tables, and the output tables from the North Star Revamp project (`usr.under18`).

---

## Initial presentation

When the skill is invoked — via `/u18-dataset-catalog`, a natural trigger, or a direct question — follow this flow **before displaying the menu**:

### STEP 0 — Environment check (required on startup)

Silently verify the status of each dependency and display the result **before the menu**:

**What to check and how:**

This skill depends on **a single external resource** to function at 100% capacity: access to Databricks SQL to run live queries. Everything else (catalog files, validated questions, cached overview) works locally without any configuration.

Check the two items below in order:

**1. Databricks MCP (`databricks-notebooks`):**
Try calling `execute_sql` with `SELECT 1`. Observe the error type:
- Tool executed → MCP is loaded ✅
- Error "tool not found" or similar → MCP is not loaded in the session ❌
- Any other error (e.g. missing warehouse_id) → MCP loaded, but needs configuration ⚠️

**2. warehouse_id:**
If the MCP is loaded (✅ or ⚠️), check whether a warehouse_id was provided in this session:
- Yes → ✅
- No → ❌ (blocker for running queries)

---

**Always display the welcome message first:**

```
Welcome to the U18 Dataset Catalog! 👋

Before we start, let me quickly check if the environment
is ready for live queries.
```

Then display the checklist with the actual detected status:

```
⚙️ Checking environment...

  Databricks SQL MCP   ✅ / ⚠️ / ❌
  SQL Warehouse ID     ✅ / ❌
```

---

**If both ✅:** display `All good, let's go! 🎉` and proceed to the menu.

**If MCP ✅ but warehouse_id ❌:**
```
Almost there! Databricks is connected — I just need the warehouse_id
to be able to run queries.

To find yours:
  1. Go to the Nubank Databricks workspace
  2. Left menu → SQL → SQL Warehouses
  3. Click the warehouse you normally use
  4. "Connection details" tab → copy the part after /sql/1.0/warehouses/
     Example: /sql/1.0/warehouses/abc123  →  ID = abc123

Share the ID and we'll configure it. Or continue without it — the overview
will use cached data with the date of the last access.

Continue without the ID? [y/n]
```

**If MCP ❌ (not loaded):**
```
The Databricks MCP is not loaded in this session.
Without it, queries are blocked and the overview will use cached data.

To activate:
  1. Open ~/.claude/settings.json
  2. Confirm that "databricks-notebooks" appears under "mcpServers"
  3. Restart Claude Code

If you haven't configured the MCP yet, see references/github-mcp-setup.md
or ask the Nubank platform team for help.

Continue anyway? [y/n]
```

**In any case**, if the user chooses to continue without resolving, proceed to the menu normally — the skill works with cached data.

---

After the check (and any setup), display the main menu:

```
📊 U18 Dataset Catalog — Nubank
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[0]  📋  Full U18 segment overview
[1]  🔍  Explore data by category
[2]  ❓  What can this skill do?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 Number or direct question
```

### If the user chooses [?] — What can this skill do?

Respond with a short, direct explanation:

---
**This skill is a data catalog for the Nubank U18 segment.** With it you can:

- **See a segment overview** — base profile, key metrics, behavior and context, always with fresh data from Databricks
- **Explore by category** — choose a topic (churn, NPS, primary bank status, fraud, etc.) and see already-tested questions with the correct queries
- **Ask questions in natural language** — "what is the U18 rNPS this month?", "how many graduated in March?" — the skill identifies the right dataset and runs the query
- **Discover which ETL table to use** — for any segment analysis, consult the catalog before writing SQL
- **Keep knowledge up to date** — whenever Databricks is available, data is fetched live

The catalog covers **43 validated questions** across **11 categories**, plus a complete dataset inventory with usage logic, key fields, and accuracy alerts.

---

After displaying, return to the main menu.

### If the user chooses [0] — Full overview

The overview **must always reflect current data**. Follow this mandatory flow:

1. **Read `references/overview.md`** to load the structure, context, and definitions
2. **Fetch fresh numbers from Databricks** by running the queries below before presenting
   — never present values stored in the file as if they were current
3. **Present the briefing conversationally** — do not dump the raw file;
   use the fresh data to build a fluid narrative with numbers from the most recent closed month
4. **Update `references/overview.md`** with the new values after presenting,
   so the file serves as a fallback if Databricks is unavailable
5. At the end, offer the option to dive deeper into any category via menu [1–11]

**Mandatory queries to update the overview** (run in order, month = `LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))`):

```sql
-- [1] Base, releases, and graduations
SELECT
  (SELECT COUNT(DISTINCT customer__id) FROM br__dataset.underage_current_snapshot) AS u18_ativos,
  SUM(CASE WHEN release_month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1)) THEN 1 ELSE 0 END) AS releases_mes,
  SUM(CASE WHEN graduation_month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1)) THEN 1 ELSE 0 END) AS graduacoes_mes
FROM br__dataset.monthly_underage_customers
WHERE month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))

-- [2] Aggregated KPIs for the closed month
SELECT total_underages, graduates_w_cc, underage_rnps, graduates_rnps,
       underage_soft_churn, underage_hard_churn,
       graduates_pbr * 100 AS pbr_pct, graduates_pba * 100 AS pba_pct,
       underage_money_boxes_adoption * 100 AS caixinhas_pct,
       monthly_cc_pv, avg_underage_total_spend AS ticket_medio,
       underage_money_boxes_auc
FROM usr.under18.2025_h2_okrs_kpis_grouped_dataset
WHERE month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))

-- [3] Distribution by age group
SELECT customer_age_group,
       COUNT(DISTINCT customer__id) AS total,
       ROUND(COUNT(DISTINCT customer__id) * 100.0 / SUM(COUNT(DISTINCT customer__id)) OVER (), 1) AS pct
FROM br__dataset.underage_current_snapshot
GROUP BY 1 ORDER BY 2 DESC
```

If Databricks is unavailable, use the values stored in `overview.md`, clearly indicating
the reference date: _"⚠️ Reference data — most recent available closed month: [month]"_.

### If the user chooses [1] — Explore by category

Display the category submenu:

```
📊 U18 Dataset Catalog — Explore by category
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 [1]  👤  U18 customer base
 [2]  📉  Churn
 [3]  ⭐  NPS / Satisfaction
 [4]  🏦  Primary bank status (PBR / PBA)
 [5]  📦  Products and Features
 [6]  💸  Transfers
 [7]  👨‍👩‍👧  Legal Guardians / LG
 [8]  🚨  Fraud
 [9]  📈  OKRs and KPIs
[10]  🧬  Demographics
[11]  🎓  Graduates
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 Number or direct question
```

When the user chooses a category:

1. List the validated questions for that category from **`references/validated-questions.md`**
   (questions with a query verified and approved by the user — primary source for the menu)
2. If there are additional questions in **`references/faq.md`** not already in the file above,
   include them as secondary options marked with _(validated via Databricks)_
3. Ask which one the user wants to run, or whether they prefer to adapt it to a different context
4. Run and always respond with the **🧠 Rationale** and **🎯 Precision** sections at the end

> The segment overview is in `references/overview.md`.
> The full dataset catalog is in `references/catalog.md`.
> Validated and approved questions are in `references/validated-questions.md`.
> The FAQ with Databricks-verified questions is in `references/faq.md`.

---

## Mandatory flow for any analysis

Whenever a task involves data, follow this flow:

1. **Consult the catalog** in `references/catalog.md` to identify the relevant dataset(s)
2. **Inform the user** which dataset will be used and why, before proceeding
3. **Run the query** via `databricks-nubank-sql` using the correct ETL table
4. **Respond with rationale and precision** (see section below)
5. If the dataset is not in the catalog, search in Glean or via Databricks and suggest adding it

---

## Data sources

- **itaipu repository**: `nubank/itaipu` — datasets owned by the U18 squad, accessed via `datasets()` in Databricks notebooks
- **ETL tables**: `br__dataset.*`, `br__core.*` — accessed via SQL in Databricks Unity Catalog
- **Output tables**: `usr.under18.*` — generated by the North Star Revamp project
- **Unity Catalog schema**: always use the full name (`schema.table`)

---

## Dataset selection rules

| Task type | Primary dataset |
|---|---|
| Active U18 vs. graduated customer base | `br__dataset.monthly_underage_customers` |
| Current U18 base snapshot | `br__dataset.underage_current_snapshot` |
| Churn (hard) | `br__dataset.cross_product_customer_activity_v1` (`!valid_nubank_customer_in_month`) |
| Churn (soft) | `usr.under18.2025_h2_okrs_kpis_baseline_dataset` column `soft_churn` — see definition below |
| NPS / U18 satisfaction | `br__dataset.internal_nps_responses` (filter `nps_type = "relationship"`) |
| Primary bank status of graduates | `br__dataset.customer_engagement_and_profitability` (`pbr`, `pba`) |
| Savings Boxes (Caixinhas) adoption | `br__dataset.money_boxes_daily_custody` + `investments_money_boxes_flow` |
| CC purchase volume | `br__dataset.clearing_info` + `additional_card_relationship_daily_snapshot` |
| Transfers / incoming payments | `br__dataset.transfer_outs_category` + `gba-all-transfers-in` |
| PIX portability (primary bank status) | `br__dataset.pix_alias_claims` |
| Fraud / mule accounts | `br__dataset.fraud_fraudsters_and_suspects_big_mama_reports_metrics` + `mule_accounts_all_contestations` |
| Legal Guardians (LGs) | `br__dataset.underage_legal_guardians_historical_relationship` |
| Aggregated monthly OKRs and KPIs | `usr.under18.2025_h2_okrs_kpis_grouped_dataset` |
| Granular customer × month analysis | `usr.under18.2025_h2_okrs_kpis_baseline_dataset` |
| Fraud rate by age group | `usr.under18.fraud_rate_dataset` |
| KPIs by tier, income segment, or age group | `usr.under18.overview_segments_grouped_dataset_overall` (filter by `type`) |
| Geographic distribution by state (UF) | `br__dataset.customer_id_to_customer_billing_address_state` + JOIN with U18 snapshot |
| Distribution by platform (Android/iOS), manufacturer, or model | `br__dataset.customer_device_aggregation_monthly` (monthly) or `customer_id_to_nu_device_id_snapshot` (snapshot) |

**Soft churn definition**: a one-time event that occurs when a customer completes **4 consecutive months of inactivity**,
having been active at least once before (`never_active = 0`). It is not a continuous state — it is the moment when the customer
"enters" soft churn. The `soft_churn` column in the baseline dataset records this event (0 or 1 per month). For churn analyses,
always use the last closed month — open months inflate the numbers.

**Universal join key**: `customer__id` — present in all customer datasets.
**Note**: never assume a column or table name. Always confirm in the catalog before writing SQL.

---

## Mandatory response format

**Every response** — including questions already cataloged in the FAQ — must end with two fixed sections:

### 🧠 Rationale

Explain in plain language (for someone who knows the U18 segment but does not know SQL) **why** the data was
fetched from that dataset and **what the number means** for the business. Avoid technical jargon; prefer business analogies.

Structure the rationale in 3 parts:
- **Where the data came from**: which table and why it is the correct source for this question
- **What the number means**: interpretation for the business (not for data)
- **What can influence it**: factors that could cause the number to vary (time filters, open months, etc.)

_Example:_
> "We used the current snapshot because it only contains customers who are still underage today — unlike the
> historical table, which includes those who have already graduated. This ensures the number reflects exactly
> who is currently active in the segment.
> If the month has not yet closed, this number may differ slightly from the official month-end figure."

### 🎯 Precision

Indicate the confidence level for the response:

- **High** — the data comes directly from a canonical U18 squad table, without transformations, and is consistent
  with similar analyses verified in other contexts (Databricks, Glean, QuickSight dashboards)
- **Medium** — the data is correct in the consulted source, but may vary depending on filters,
  time windows, or other methodologies used in internal reports
- **Low** — there is uncertainty about whether the consulted source is the most current or whether the applied logic is equivalent
  to the one used in other internal files

If precision is **Medium** or **Low**, briefly explain the reason and suggest how to validate
(e.g. cross-reference with QuickSight dashboard, check in Glean, compare with `usr.under18.*`).

---

## When the dataset is not in the catalog

If the user requests data not listed in the catalog:
1. Notify that the dataset is not cataloged
2. Search in Glean (`mcp__glean_default__search`) with terms such as `itaipu under-18 dataset <topic>`
3. If found, suggest adding it to the catalog in `references/catalog.md`

---

## Catalog updates

The catalog in `references/catalog.md` should be updated whenever:
- New datasets are identified for the U18 segment
- ETL tables are renamed or discontinued
- New relevant fields are identified in analyses

The file `references/validated-questions.md` should be updated whenever:
- The user confirms that a skill response is correct
- A new question is tested and approved with real output

---

> 📖 Read `references/catalog.md` for the complete dataset inventory.
> ✅ Read `references/validated-questions.md` for questions validated and approved by the user.
> 🔧 Read `references/github-mcp-setup.md` for GitHub MCP configuration instructions (optional).
