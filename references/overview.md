# Under 18 Segment Overview — Nubank Brazil

> ⚠️ **This file is a fallback — do not use the numbers directly.**
> When presenting the overview, the skill should **always fetch fresh values from Databricks** first.
> The numbers below are automatically updated by the skill after each successful query.
> Last automatic update: **April/2026** — if this date is stale, run the overview again.

---

## 🏗️ What is the U18 segment?

Customers who opened an account at Nubank while **underage** (up to 17 years old), with the consent of a Legal Guardian (LG). The product is a payment account — with no credit card of their own. The customer remains "active U18" until they turn 18, at which point they **graduate** automatically and migrate to the adult segment.

**Journey summary:**
```
Release (account opening) → Active U18 → Graduation (18 years old) → Adult customer
```

---

## 👥 Base Size and Profile

The segment currently has **6.5 million active customers**. It is a base that renews constantly: every month ~256k new minors join (releases) and ~108k who turn 18 leave (graduations). The net balance is positive — the segment is growing.

This continuous inflow and outflow is one of the U18 segment's defining characteristics: unlike other segments, "exiting" (graduation) is not churn — it is success. The segment's goal is for customers to graduate as loyal Nubank users.

| Metric | Value | Reference |
|---|---|---|
| Active U18s (snapshot) | **6,496,255** | Apr/2026 |
| Releases per month | **256,456** | Mar/2026 |
| Graduations per month | **108,516** | Mar/2026 |
| Projected graduations (next 3 months) | **~359k** | Apr/2026 |
| Unique Legal Guardians / LG (historical) | **7,548,088** | Apr/2026 |
| Unique active Legal Guardians / LG | **~5.7MM** | Apr/2026 |

### Age group distribution (active base)

The base is concentrated among teenagers — not young children. This has direct product and communication implications: the primary audience already has the autonomy to use the app, understands money, and is forming their financial habits.

| Age group | % of base | Context |
|---|---|---|
| 00–08 years | 1.9% | Very small — account managed almost exclusively by the LG |
| 09–12 years | 17.9% | Pre-teens — financial engagement still limited |
| 13–15 years | **41.3%** | **Largest age group** — heart of the base |
| 16–17 years | 38.9% | High autonomy, close to graduation |
| 18+ | ~0.1% | Processing window — disregard |

> **Why it matters**: ~80% of the base is between 13–17 years old, meaning less than 5 years from graduation. The loyalty window is short — and it starts now.

---

## 📉 Base Health — Churn

| Metric | Value | Trend |
|---|---|---|
| Hard churn (account closed) | **0.01%/month** | Stable |
| Soft churn (4 months inactive) | **0.29%/month** | Stable (~35x higher than hard churn) |

### Soft churn by age group (Mar/2026)

| Age group | Soft churn rate |
|---|---|
| 00–08 | **0.63%** ← highest risk |
| 16–17 | 0.44% |
| 09–12 | 0.37% |
| 13–15 | 0.32% |

> **Definition**: soft churn is the **one-time event** in which a customer completes 4 consecutive months of inactivity (having previously been active). It is not a state — it is the month in which the customer "enters" churn. Children under 8 have higher churn because the account is managed almost exclusively by the LG, with very low self-engagement.

---

## ⭐ Satisfaction — NPS

| Group | rNPS | Details |
|---|---|---|
| Active U18s | **61.1** | Excellent (>50 = excellent) |
| Graduates | **69.4** | +8 pts vs active U18s |

### Promoter/neutral/detractor breakdown (U18, Mar/2026)
- Promoters: **74.1%**
- Neutrals: 12.8%
- Detractors: 13.1%
- Respondent base: ~62k/month

> **What it means**: an rNPS of 61 is high for a financial product. The 8-point jump at graduation suggests customers become even more satisfied when migrating to the adult product — a good signal of loyalty.

### ⚠️ rNPS limitations for U18 (North Star Revamp context)

The rNPS **is not a reliable loyalty indicator for this segment**. Internal and external evidence points to structural flaws:

- **Near-zero correlation with behavior**: r = 0.09 between rNPS and PBR (Primary Bank by Revenue) — NPS explains less than 1% of the variation in Primary bank status. A promoter customer has the same probability of using Nubank as their primary bank as a detractor.
- **Question comprehension failure**: ~24% of detractors reported not understanding what was being asked. The question assumes the ability to evaluate and recommend a bank — something many minors cannot meaningfully do.
- **Generational bias (Gen Z)**: teenagers systematically give lower scores on loyalty surveys compared to adults, regardless of actual satisfaction (Qualtrics XM, 2022; Bain PRISM, confirmed). The rNPS benchmark was built for adults.
- **Cognitive inadequacy for under-13s**: the question was sent to 9-year-old customers, who lack the cognitive development to evaluate bank loyalty.

**Decision**: rNPS will be replaced by a **propensity-to-PBR model** (PBR = Primary Bank by Revenue — a behavioral score based on transactions, active products, and engagement) as the segment's North Star. Behavioral data has greater predictive power and does not depend on self-assessment.

---

## 🏦 Primary Bank Status (PBR / PBA)

Primary bank status measures whether Nubank is the customer's **primary bank** — i.e., the bank where they concentrate their transactions and balance. It is the most important indicator of real loyalty, because it reflects behavior, not stated intent.

For the U18 segment, Primary bank status is measured **after graduation**: minors do not yet have their own income or credit card, so pre-18 behavior is limited. What the segment controls is how engaged and accustomed to Nubank the customer is at the time of graduation — which directly influences the probability of them adopting Nubank as their primary bank when they become an adult.

| Metric | Value | Reference |
|---|---|---|
| PBR Graduates | **46.6%** | Mar/2026 |
| PBA Graduates | **48.2%** | Mar/2026 |
| PBR D+90 by cohort (recent) | **~35–38%** | Oct–Dec/2025 cohorts |

> Almost half of Graduates already use Nubank as their primary bank — a result directly influenced by engagement during the U18 phase. The propensity-to-PBR model (North Star Revamp) was created to identify, while still in the U18 phase, which customers have the highest probability of becoming primary bank upon graduation.

---

## 📦 Products and Engagement

The product portfolio available to U18s is limited by regulation: minors cannot have their own credit card or take on credit. The available products are a payment account (debit, PIX, transfers) and investments (Savings Boxes (Caixinhas)). The credit card appears in metrics as a Legal Guardian's product — the LG holds the CC, and the minor uses it as an additional cardholder.

**Caixinhas** are the segment's anchor product: 40% adoption means 4 out of every 10 U18s have money saved at Nubank — a significant level of financial engagement for this audience and a strong indicator that the customer is using Nubank as a financial reference, not just as an allowance account.

| Product | Metric | Value | Reference |
|---|---|---|---|
| Caixinhas | Adoption | **39.8%** of U18s | Mar/2026 |
| Caixinhas | Total AUC | **R$765.9MM** | Mar/2026 |
| Credit card (via LG) | Adoption | **7.5%** of U18s | Mar/2026 |
| Credit card | Monthly PV | **R$238.8MM** | Mar/2026 |
| PIX | Key portability/month | **~18.3k customers (0.29%)** | Mar/2026 |
| Total spend | Average ticket | **R$575.72/active customer** | Mar/2026 |

---

## 🧬 Demographics

An important characteristic of this segment: **the Tier and income segment of U18s are not their own — they are inherited from the Legal Guardian (LG)**. This occurs because minors have no independent income or financial history for direct segmentation. In practice, a teenager whose LG is Ultravioleta is classified as Ultravioleta in the system, even if they themselves have no high-income products.

This means that the socioeconomic distribution of the U18 base **reflects Nubank's adult base** — and explains why the U18 base is so concentrated in Mass Market: Nubank has a predominance of middle/lower-income customers in Brazil.

### Tier (Mar/2026)

The U18 base is almost entirely Roxinho — the entry-level tier. Less than 2% has an elevated tier via their LG.

| Tier | % of U18 base |
|---|---|
| Roxinho | **98.2%** |
| Nubank Mais | 0.9% |
| Ultravioleta | 0.9% |

### Income Segment (Mar/2026)

Strong concentration in Mass Market, consistent with the socioeconomic profile of Nubank's adult base in Brazil.

| Income Segment | % of U18 base |
|---|---|
| Mass Market | **90.8%** |
| Super Core | 6.8% |
| High Income | 2.4% |

### Gender

> ⚠️ Gender dataset not yet mapped in the catalog. No canonical ETL table with this information for U18 customers has been identified. To be validated via Glean or with the data squad.

### Geographic Distribution (State)

The geographic distribution follows the pattern of Nubank's adult base, with concentration in the most populous states in the Southeast and Northeast. The validation query requires special handling of the address table (key-value format) — values to be confirmed.

_Top states expected: SP, RJ, MG, BA, RS — aligned with the general Nubank base._

### Device and Platform

Android predominance expected (~75–80%), aligned with Nubank's general base in Brazil. Distribution by manufacturer and model still to be validated — column names in the `customer_device_aggregation_monthly` dataset need to be confirmed via Databricks.

---

## 👨‍👩‍👧 Legal Guardians / LG

Every U18 customer needs a Legal Guardian (LG) to open an account — it is a regulatory requirement. The LG is typically a parent or guardian, and is the one who consents to opening the account and can manage it. This creates a unique dynamic: the minor's account is always linked to an adult who already is (or may become) a Nubank customer.

This has important analytical implications: the LG is the bridge between the U18 and the adult product. When the minor graduates, the LG's relationship with Nubank influences the adoption of products post-graduation. Additionally, as mentioned in the demographics section, the U18's Tier and income segment are inherited from the LG.

| Metric | Value |
|---|---|
| Unique LGs total historical | ~7.5MM |
| Unique active LGs (estimate) | ~5.7MM |
| U18s with multiple LGs | ~21–22k (separated couples, typically) |
| U18s with no active LG | ~1,384 (extremely rare cases) |

---

## 🎓 Graduates

Graduates are former U18s who turned 18 and automatically migrated to the adult segment. They are the segment's most strategic cohort: customers who grew up with Nubank, already know the product deeply, and enter adult financial life with Nubank as their reference.

Post-graduation behavior is the primary indicator of the U18 segment's success. A graduate with high Primary bank status (PBR) confirms that the U18 journey fulfilled its purpose. For this reason, the North Star Revamp measures the U18 segment's impact through **propensity to PBR** among Graduates, not by NPS during the underage phase.

| Metric | Value | Reference |
|---|---|---|
| Graduates with CC | **668k** | Mar/2026 |
| Total Graduates in the base | **[to be validated via SQL]** | — |
| Growth graduates_w_cc | **+154% in 6 months** | Oct/25→Mar/26 |
| rNPS Graduates | 69.4 | see NPS section |
| PBR Graduates | 46.6% | see Primary bank status section |

> **Note**: `graduates_w_cc` counts only Graduates with an active credit card — it is a subset. The actual total number of Graduates in the base is higher. To query: `SELECT COUNT(DISTINCT customer__id) FROM br__dataset.monthly_underage_customers WHERE is__underage = FALSE AND graduation_month IS NOT NULL AND month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))`.

---

## 🚨 Fraud

The fraud profile of the U18 segment is heterogeneous by age group. Teenagers aged 13–17 have a significantly higher fraud rate than younger children — the hypothesis is that they have greater autonomy to execute transactions, greater social exposure to fraud schemes (especially via social media), and lower risk perception.

The risk of mule accounts (accounts used as intermediaries in money laundering schemes) is a specific threat for this audience: teenagers can be recruited by third parties to "lend" their account without understanding the consequences.

| Metric | Value | Reference |
|---|---|---|
| Overall fraud rate (0–17) | **0.65%** | Mar/2026 |
| Rate 13–17 years | **1.42%** | Mar/2026 |
| Rate 0–12 years | 0.41% | Mar/2026 |
| Mule accounts identified/month | **~817 customers (0.013%)** | Mar/2026 |

> Teenagers aged 13–17 have a fraud rate 3.5x higher than children aged 0–12. Although the absolute volume is small relative to the total base, it is an operationally relevant risk given the vulnerability profile of this audience.

---

## 🔑 Key Metrics and What They Mean

| Metric | What it measures | Positive signal |
|---|---|---|
| **rNPS** | Relational satisfaction (promoters − detractors) | > 50; U18 = 61, Graduates = 69 |
| **Soft churn** | % who were inactive for 4 months after being active | < 0.3%; stable = good |
| **PBR** | % using Nu as primary bank | > 40% among Graduates = good |
| **Caixinhas adoption** | % of U18s with at least 1 active Caixinha | ~40%; financial engagement indicator |
| **CC PV** | Purchase volume on card linked to LG | Growth = U18 using the product |
| **Average ticket** | Average spend per active customer in the month | Indicates depth of usage |
| **Graduations/month** | Volume of customers leaving the segment | ~108k/month — constant outflow |
| **Releases/month** | Volume of new customers joining | ~254k/month — healthy growth |

---

## 📊 Segment output tables (North Star Revamp)

Generated monthly by the notebook `[2025-12][Updated] QuickSight Segments Monitoring Base Dataset.ipynb`:

| Table | Contents |
|---|---|
| `usr.under18.2025_h2_okrs_kpis_grouped_dataset` | Aggregated monthly KPIs (U18 + Graduates) — feeds dashboards |
| `usr.under18.2025_h2_okrs_kpis_baseline_dataset` | Granular per customer × month |
| `usr.under18.overview_segments_grouped_dataset_overall` | KPIs by Tier / income segment / age group |
| `usr.under18.fraud_rate_dataset` | Fraud rate by age group |
