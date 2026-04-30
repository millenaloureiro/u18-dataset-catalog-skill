# FAQ — Perguntas que a skill já sabe responder

> Estas perguntas foram validadas com output real do Databricks.
> Use-as como ponto de partida ou adapte para o seu contexto.

---

## 📊 Base de clientes U18

| # | Pergunta | Dataset | Campo-chave |
|---|---|---|---|
| 1 | Quantos clientes U18 ativos o Nubank tem hoje? | `underage_current_snapshot` | `customer__id` |
| 2 | Quantos clientes graduaram em um determinado mês? | `monthly_underage_customers` | `graduation_month` |
| 3 | Qual a distribuição de clientes U18 por faixa etária? | `underage_current_snapshot` | `customer_age_group` |
| 4 | Quantos clientes U18 deram release no último mês? | `underage_current_snapshot` | `release_month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))` |
| 5 | Quantos clientes U18 têm data de graduação prevista nos próximos 3 meses? | `underage_current_snapshot` | `graduation_month` |

---

## 📉 Churn

> **Definição**: soft churn é o evento de completar 4 meses consecutivos de inatividade (para clientes que já foram ativos). Não é um estado — é um evento pontual. Sempre usar o último mês fechado; meses abertos inflam os números.

| # | Pergunta | Dataset | Campo-chave |
|---|---|---|---|
| 6 | Qual a taxa de hard churn de clientes U18 no último mês? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_hard_churn` / `total_underages` |
| 7 | Qual a taxa de soft churn de clientes U18 no último mês? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_soft_churn` / `total_underages` |
| 8 | Qual a evolução do churn nos últimos 6 meses? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_hard_churn`, `underage_soft_churn`, `month` |
| 9 | Qual faixa etária tem maior taxa de soft churn? | `2025_h2_okrs_kpis_baseline_dataset` + `monthly_underage_customers` | `soft_churn`, `customer_age_group` |

---

---

## 😊 NPS / Satisfação

> **Atenção**: a coluna `nps` em `internal_nps_responses` é codificada como **-1** (detrator) / **0** (neutro) / **1** (promotor) — não a nota bruta 0–10. Para rNPS pré-calculado, usar `grouped_dataset`.

| # | Pergunta | Dataset | Campo-chave |
|---|---|---|---|
| 10 | Qual o rNPS atual dos clientes U18 ativos? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_rnps` |
| 11 | Qual o rNPS atual dos graduados? | `2025_h2_okrs_kpis_grouped_dataset` | `graduates_rnps` |
| 12 | Como evoluiu o rNPS de U18 e graduados nos últimos 6 meses? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_rnps`, `graduates_rnps`, `month` |
| 13 | Qual a distribuição de promotores, neutros e detratores entre U18? | `internal_nps_responses` + `monthly_underage_customers` | `nps` (-1/0/1), `nps_type = 'relationship'` |

---

---

## 🏦 Principalidade (PBR / PBA)

> **PBR** = Principal Banking Relationship (Nubank é o banco principal). **PBA** = Principal Banking Account (definição mais ampla). PBR mensal = stock de graduados que hoje usam o Nubank como banco principal. PBR D+90 = % de cada cohort de graduados que adotou PBR 3 meses após virar adulto.
> **Atenção**: ao calcular PBR D+90 por cohort, sempre usar `DISTINCT customer__id` no cohort — `monthly_underage_customers` tem 1 linha por mês, não por cliente.

| # | Pergunta | Dataset | Campo-chave |
|---|---|---|---|
| 14 | Como evoluiu o PBR e PBA dos graduados nos últimos meses? | `2025_h2_okrs_kpis_grouped_dataset` | `graduates_pbr`, `graduates_pba` |
| 15 | Qual o PBR D+90 por cohort de graduação? | `monthly_underage_customers` (DISTINCT) + `customer_engagement_and_profitability` | `graduation_month`, `pbr`, `month = LAST_DAY(ADD_MONTHS(graduation_month, 3))` |

---

---

## 📦 Produtos e Features

> **Atenção**: campos de adoção no `grouped_dataset` (`underage_money_boxes_adoption`, `overall_cc_adoption`, etc.) são **ratios (0–1)**, não contagens nem percentuais. Multiplicar por 100 para obter %.

| # | Pergunta | Dataset | Campo-chave |
|---|---|---|---|
| 16 | Qual a taxa de adoção de caixinhas entre U18? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_money_boxes_adoption` (ratio) |
| 17 | Qual a taxa de adoção de cartão de crédito entre U18? | `2025_h2_okrs_kpis_grouped_dataset` | `overall_cc_adoption` (ratio) |
| 18 | Quantos U18 portaram chave PIX para o Nubank no último mês? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_pix_key_claimed` (ratio) |
| 19 | Qual o AUC de caixinhas, PV de CC e ticket médio de gastos U18? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_money_boxes_auc`, `monthly_cc_pv`, `avg_underage_total_spend` |

---

_Mais perguntas serão adicionadas conforme forem validadas._
