# Perguntas Validadas — U18 Dataset Catalog

> **Como este arquivo funciona**:
> Cada pergunta aqui foi revisada e aprovada pela usuária (Millena Loureiro, BA do segmento U18).
> O menu de abertura da skill lê **este arquivo** para mostrar as opções por categoria.
> Não adicione perguntas aqui sem validação — use `faq.md` para perguntas testadas via Databricks
> mas ainda não revisadas pela usuária.
>
> **Formato de cada entrada**:
> - **Pergunta**: exatamente como o usuário poderia perguntar
> - **Dataset(s)**: tabela(s) ETL a usar
> - **Lógica principal**: o campo ou filtro central da resposta
> - **Validada em**: data de aprovação
> - **Observações**: alertas de precisão, edge cases, definições importantes

---

## 👤 [1] Base de clientes U18

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V01 | Quantos clientes U18 ativos o Nubank tem hoje? | `underage_current_snapshot` | `COUNT(DISTINCT customer__id)` | 2026-04-23 | Resultado em 23/04/2026: **6.466.865**. Snapshot pode não refletir releases/graduações do dia corrente. |
| V02 | Quantos clientes graduaram em um determinado mês? | `monthly_underage_customers` | `COUNT(DISTINCT customer__id)` WHERE `graduation_month = LAST_DAY('<mês>')` | 2026-04-23 | Ex: março/2026 = 108.511. `graduation_month` é atributo fixo do cliente — sempre passar o último dia do mês. |
| V03 | Qual a distribuição por faixa etária (atual)? | `underage_current_snapshot` | `GROUP BY customer_age_group` | 2026-04-23 | Em 23/04/2026: 00-08 (1,9%), 09-12 (17,9%), 13-15 (41,3%), 16-17 (38,9%), 18+ (0,1% — janela de processamento, desconsiderar). |
| V04 | Quantos U18 deram release no último mês? | `underage_current_snapshot` | `release_month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))` | 2026-04-23 | Ex: março/2026 = 254.438. Pode subcontar quem entrou e já graduou no mesmo mês; para exatidão total usar `monthly_underage_customers`. |
| V05 | Quantos U18 têm graduação prevista nos próximos 3 meses? | `underage_current_snapshot` | `graduation_month > CURRENT_DATE AND graduation_month <= LAST_DAY(ADD_MONTHS(CURRENT_DATE, 3))` | 2026-04-23 | Em 23/04/2026: 359.400 total (abr: 29.868, mai: 113.876, jun: 107.217, jul: 108.439). Campo determinístico. |

---

## 📉 [2] Churn (hard e soft)

> **Soft churn** = evento de completar 4 meses consecutivos de inatividade (clientes que já foram ativos antes).
> Não é um estado — é o mês em que o cliente "entra" no churn. Sempre usar o último mês fechado.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V06 | Qual a taxa de hard churn U18 no último mês fechado? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_hard_churn / total_underages`, mês anterior ao corrente | 2026-04-23 | Mar/2026: 509 clientes, 0,01%. Abril aberto — não usar como referência. |
| V07 | Qual a taxa de soft churn U18 no último mês fechado? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_soft_churn / total_underages`, mês anterior ao corrente | 2026-04-23 | Mar/2026: 17.994 clientes, 0,29%. ~35x mais que hard churn. Abril aberto — não usar. |
| V08 | Como evoluiu o churn nos últimos 6 meses? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_hard_churn`, `underage_soft_churn`, ORDER BY `month` DESC LIMIT 7 (descartar mês aberto) | 2026-04-23 | Hard churn estável em 0,01%. Soft churn entre 0,27%-0,29% (out/25–mar/26). Base cresceu 13% no período. |
| V09 | Qual faixa etária tem maior taxa de soft churn? | `2025_h2_okrs_kpis_baseline_dataset` + `monthly_underage_customers` | JOIN por `customer__id` e `month`, `SUM(soft_churn)/COUNT(DISTINCT customer__id)` por `customer_age_group` | 2026-04-23 | Mar/2026: 00-08 (0,63%), 16-17 (0,44%), 09-12 (0,37%), 13-15 (0,32%). Hard churn irrelevante para essa análise — impacto mínimo (0,01%). |

---

## ⭐ [3] NPS / Satisfação

> **Encoding**: `nps` em `internal_nps_responses` é **-1** (detrator), **0** (neutro), **1** (promotor).
> Para rNPS pré-calculado, usar `grouped_dataset`. Para análise granular, usar `internal_nps_responses`.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V10 | Qual o rNPS atual dos U18 ativos? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_rnps`, mês anterior ao corrente | 2026-04-23 | Mar/2026: 61,1. Acima de 50 = excelente. Calculado sobre NPS relacional por amostragem. |
| V11 | Qual o rNPS atual dos graduados? | `2025_h2_okrs_kpis_grouped_dataset` | `graduates_rnps`, mês anterior ao corrente | 2026-04-23 | Mar/2026: 69,4 — 8 pontos acima dos U18 ativos. Estável (abr/26 também 69,4). |
| V12 | Como evoluiu o rNPS de U18 e graduados nos últimos 6 meses? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_rnps`, `graduates_rnps`, ORDER BY `month` DESC LIMIT 7 (descartar mês aberto) | 2026-04-23 | U18: 61-63; Graduados: 66-69. Gap de ~6-8 pts estável. Sem deterioração no período. |
| V13 | Qual a distribuição de promotores, neutros e detratores entre U18? | `internal_nps_responses` + `monthly_underage_customers` | JOIN por `customer__id` e `month`, `nps_type = 'relationship'`, `nps_category = 'continuous_monitoring'`, `is__underage = TRUE` | 2026-04-23 | Mar/2026: promotores 74,1%, neutros 12,8%, detratores 13,1% (61.980 respondentes). rNPS implícito 61,0 — consistente com V10. |

---

## 🏦 [4] Principalidade (PBR / PBA)

> **PBR** = Principal Banking Relationship (Nubank como banco principal).
> **PBA** = Principal Banking Account (definição mais ampla).
> Ao calcular PBR D+90 por cohort, usar `DISTINCT customer__id` — `monthly_underage_customers` tem 1 linha/mês, não 1/cliente.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V14 | Como evoluiu o PBR e PBA dos graduados nos últimos meses? | `2025_h2_okrs_kpis_grouped_dataset` | `graduates_pbr * 100`, `graduates_pba * 100`, ORDER BY `month` DESC LIMIT 7 | 2026-04-23 | Mar/2026: PBR 46,6%, PBA 48,2%. Pico dez/25 (48,8%). Abril NULL = esperado. **Ao consultar `customer_engagement_and_profitability` diretamente, usar `pbr_most_recent` e não `pbr`.** |
| V15 | Qual o PBR D+90 por cohort de graduação? | `monthly_underage_customers` (DISTINCT) + `customer_engagement_and_profitability` | `DISTINCT customer__id` por cohort, JOIN em `month = LAST_DAY(ADD_MONTHS(graduation_month, 3))`, `pbr_most_recent = 1` | 2026-04-23 | Jul-set/25: ~38%; out-dez/25: ~35-36%. `pbr_most_recent` é BIGINT (usar `= 1`). Cohorts sem D+90 fechado retornam zero. |

---

## 📦 [5] Produtos e Features

> **Atenção**: campos de adoção no `grouped_dataset` (`underage_money_boxes_adoption`, `overall_cc_adoption`, etc.)
> são **ratios (0–1)**, não percentuais prontos. Multiplicar por 100 para obter %.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V16 | Qual a taxa de adoção de caixinhas entre U18? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_money_boxes_adoption * 100` | 2026-04-23 | Mar/2026: 39,8%. Estável entre 38-40% nos últimos meses. Coluna é ratio — multiplicar por 100 para %. |
| V17 | Qual a taxa de adoção de cartão vinculado ao responsável entre U18? | `2025_h2_okrs_kpis_grouped_dataset` | `overall_cc_adoption * 100` | 2026-04-23 | Mar/2026: 7,5%. Engloba ABCard e cartão adicional do responsável legal dado ao menor. Menores não podem ter CC próprio. Crescimento gradual jan-mar/26. |
| V18 | Quantos U18 portaram chave PIX para o Nubank no último mês? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_pix_key_claimed * total_underages` para volume absoluto | 2026-04-23 | Mar/2026: ~18.342 clientes, taxa 0,29%. Número absoluto é estimado (ratio × total). Para exatidão usar `pix_alias_claims`. |
| V19 | Qual o AUC de caixinhas, PV de CC e ticket médio de gastos U18? | `2025_h2_okrs_kpis_grouped_dataset` | `underage_money_boxes_auc`, `monthly_cc_pv`, `avg_underage_total_spend` | 2026-04-23 | Mar/2026: AUC R$765,9MM, PV CC R$238,8MM, ticket médio R$575,72. AUC = saldo total (não aportes). Ticket sobre clientes ativos. |

---

## 💸 [6] Transferências e Recebimentos

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V20 | Qual o volume de transferências enviadas e recebidas por U18 no mês? | `2025_h2_okrs_kpis_baseline_dataset` | `SUM(transfer_out__amount)`, `SUM(transfer_in__amount)`, filtrar `is__underage = TRUE` e mês desejado | 2026-04-23 | Mar/2026: out R$3,1 bi (4,9M clientes), in R$3,8 bi (5,1M clientes). Usar baseline — `transfer_outs_category` não tem coluna `month` (derivar de `transfer_out__post_date`). |

---

## 👨‍👩‍👧 [7] Responsáveis Legais (LGs)

> Usar `underage_legal_guardians_historical_relationship` para análises longitudinais.
> Usar `underage_legal_guardians_relationship` para snapshot atual do relacionamento.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V22 | Quantos responsáveis legais únicos estão cadastrados? | `underage_legal_guardians_historical_relationship` | `COUNT(DISTINCT legal_guardian_customer__id)` WHERE `guardianship_status = 'active_group_lg_valid_underage_valid'` AND `is_canonical_guardianship = TRUE` | 2026-04-23 | 5.720.780 LGs únicos ativos. Proporção ~1:1 com base U18. Não usar `ended_at` — não existe nessa tabela. |
| V23 | Quantos U18 estão sem LG ativo? | `underage_legal_guardians_historical_relationship` + `underage_legal_guardians_relationship` | Lógica em 2 passos (Spark) — categorias: `legal_guardian_with_cancelled_account` (~1.300) e `legal_guardian_without_released_account` (~84). Ignorar `no_or_invalid_consent`. | 2026-04-23 | Total ~1.384 U18s sem LG ativo. Não replicável em SQL simples — usar notebook U18 específico. Números validados pela equipe. |
| V24 | Quantos U18s têm múltiplos responsáveis legais? | `underage_legal_guardians_relationship` | `GROUP BY customer__id HAVING COUNT(DISTINCT legal_guardian_customer__id) > 1` | 2026-04-23 | ~21-22k U18s (21.713 via histórico filtrado; 22.364 via snapshot atual). Tipicamente filhos de casais separados. |

---

## 🚨 [8] Fraude

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V25 | Qual a taxa de fraude mensal por faixa etária U18? | `usr.under18.fraud_rate_dataset` | `fraud_rate` por `customer_age_range` e `month` — **coluna já em %**, não multiplicar | 2026-04-23 | Mar/2026: 0-12 (0,41%), 13-17 (1,42%), 0-17 (0,65%). `month` usa primeiro dia do mês (não LAST_DAY). Abr mês aberto. |
| V26 | Quantos U18 foram identificados como mule accounts no último mês? | `mule_accounts_all_contestations` + `monthly_underage_customers` | JOIN por `LAST_DAY(CAST(fraudster_at AS DATE)) = month`, `is__underage = TRUE` | 2026-04-23 | Mar/2026: 817 clientes (0,013% da base). Tabela não tem coluna `month` — derivar de `fraudster_at`. Pode ter defasagem entre ocorrência e identificação. |

---

## 📈 [9] OKRs e KPIs Agregados

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V27 | Qual o total de underages e graduates com CC nos últimos meses? | `2025_h2_okrs_kpis_grouped_dataset` | `total_underages`, `graduates_w_cc`, `month` | 2026-04-23 | Out/25: 5,5MM U18s, 262k graduates com CC; Mar/26: 6,3MM U18s, 668k graduates com CC (+154% em graduates_w_cc em 6 meses). |
| V28 | Quais os KPIs principais do último mês fechado? | `2025_h2_okrs_kpis_grouped_dataset` | todos os campos, `month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))` | 2026-04-23 | Mar/2026: 6,3MM U18s, hard churn 0,008%, soft churn 0,29%, rNPS 61,1, PBR graduados 46,6%, caixinhas 39,8%, ticket médio R$575,72. PBR/PBA ficam NULL em mês aberto. |

---

## 🧬 [10] Demográficos

> Análises de perfil e distribuição da base U18 por diferentes dimensões.
> Fonte pré-calculada para tier, income e faixa etária: `overview_segments_grouped_dataset_overall` (filtrar por `type`).
> Para geo: `customer_id_to_customer_billing_address_state` (UF) ou `customer_daily_snapshot` (UF + cidade).
> Para device: `customer_device_aggregation_monthly` (mensal) ou `customer_id_to_nu_device_id_snapshot` (snapshot atual).

### Tier

> **Tier de U18** = herdado do LG via `underage_legal_guardians_relationship` → join com `customer_kpis`. Prioridade: ultravioleta > nubank-mais > roxinho. Excluir `under_18` e `PJ`.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V29 | Qual a distribuição dos U18 por tier do responsável legal? | `overview_segments_grouped_dataset_overall` | `type = 'tier'`, `GROUP BY agg_column`, `SUM(total_underages)`, mês anterior ao corrente | 2026-04-30 | Valores: [a validar]. `agg_column` = nome do tier. Filtrar `agg_column IS NOT NULL`. |
| V30 | Quais os KPIs por tier (rNPS, soft churn, caixinhas, PV CC)? | `overview_segments_grouped_dataset_overall` | `type = 'tier'`, `AVG(rnps)`, `SUM(soft_churn)/SUM(total_underages)`, `AVG(money_boxes_adoption)`, `SUM(monthly_cc_pv)` | 2026-04-30 | Valores: [a validar]. `money_boxes_adoption` é ratio — multiplicar por 100 para %. |

### Income Segment

> **Income segment de U18** = `legal_guardian_income_segments` em `underage_legal_guardians_relationship`. Filtrar `guardianship_status IN ('active_group_lg_valid', 'inactive_group_graduation_lg_valid')`. Prioridade: high_income > super_core > mass_market.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V31 | Qual a distribuição dos U18 por income segment do LG? | `overview_segments_grouped_dataset_overall` | `type = 'income_segments_group'`, `GROUP BY agg_column`, `SUM(total_underages)`, mês anterior ao corrente | 2026-04-30 | Valores: [a validar]. `agg_column` = nome do income segment. Filtrar `agg_column IS NOT NULL`. |
| V32 | Quais os KPIs por income segment (rNPS, soft churn, caixinhas, PV CC)? | `overview_segments_grouped_dataset_overall` | `type = 'income_segments_group'`, `AVG(rnps)`, `SUM(soft_churn)/SUM(total_underages)`, `AVG(money_boxes_adoption)`, `SUM(monthly_cc_pv)` | 2026-04-30 | Valores: [a validar]. Comparar high_income vs mass_market para priorização. |

### Faixa Etária — KPIs Ampliados

> Complementa V03 (distribuição) e V09 (soft churn por faixa). Fonte mais completa: permite cross-dimensional faixa × KPI em uma tabela só.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V33 | Quais os KPIs completos por faixa etária (rNPS, soft churn, caixinhas)? | `overview_segments_grouped_dataset_overall` | `type = 'customer_age_group'`, `AVG(rnps)`, `SUM(soft_churn)/SUM(total_underages)`, `AVG(money_boxes_adoption)`, mês anterior ao corrente | 2026-04-30 | Valores: [a validar]. Substitui V09 para análises completas (adiciona rNPS e caixinhas por faixa). |

### Geográfico (Estado / Região)

> ⚠️ Nome exato da coluna de UF em `customer_id_to_customer_billing_address_state` pendente de confirmação via SQL.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V38 | Qual a distribuição dos U18 ativos por estado (UF)? | `underage_current_snapshot` + `customer_id_to_customer_billing_address_state` | JOIN por `customer__id`, `GROUP BY` UF, `COUNT(DISTINCT customer__id)` | 2026-04-30 | Valores: [a validar]. Usar billing address como padrão. Para lookup leve sem colunas extras, preferir `customer_id_to_customer_billing_address_state` ao `customer_daily_snapshot`. |
| V39 | Qual a distribuição dos U18 por região do Brasil (Norte, Nordeste, etc.)? | `underage_current_snapshot` + `customer_id_to_customer_billing_address_state` | JOIN por `customer__id`, `CASE WHEN` para mapear UF → região, `GROUP BY` região | 2026-04-30 | Valores: [a validar]. Não existe campo de região nativo — requer mapeamento manual no SQL. |
| V40 | Qual estado tem maior concentração de U18 em relação à base geral Nubank? | `underage_current_snapshot` + `customer_id_to_customer_billing_address_state` + `customer_daily_snapshot` | U18 por UF / total clientes por UF × 100 | 2026-04-30 | Valores: [a validar]. Identifica estados com maior "penetração U18" — útil para priorização de features regionais. |

### Device / Plataforma

> Fonte: eventos Magnitude — cobre clientes que abriram o app no período.
> ⚠️ Nomes exatos das colunas pendentes de validação via SQL (`platform`, `device_manufacturer`, `device_model`, `os_version`).

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V41 | Qual a distribuição dos U18 por plataforma (Android vs iOS)? | `monthly_underage_customers` + `customer_device_aggregation_monthly` | JOIN por `customer_id` e `month`, `GROUP BY platform`, `COUNT(DISTINCT customer_id)` | 2026-04-30 | Valores: [a validar]. Para snapshot atual: `customer_id_to_nu_device_id_snapshot` + `underage_current_snapshot`. |
| V42 | Qual a distribuição dos U18 por fabricante de aparelho (Samsung, Apple, Xiaomi, etc.)? | `monthly_underage_customers` + `customer_device_aggregation_monthly` | JOIN por `customer_id` e `month`, `GROUP BY device_manufacturer`, `COUNT(DISTINCT customer_id)` | 2026-04-30 | Valores: [a validar]. `device_manufacturer` tem ~420 valores distintos com variações de capitalização — usar `UPPER()` na query. |
| V43 | Qual a versão de OS mais comum entre U18 (Android e iOS separadamente)? | `monthly_underage_customers` + `customer_device_aggregation_monthly` | JOIN por `customer_id` e `month`, `GROUP BY platform, os_version`, `COUNT(DISTINCT customer_id) DESC` | 2026-04-30 | Valores: [a validar]. Relevante para decisões de versão mínima de app. |

---

## 🎓 [11] Graduados — Perfil e Comportamento

> Complementa as perguntas de NPS (V11, V12), principalidade (V14, V15) e OKRs (V27).
> **Graduado** = `monthly_underage_customers` WHERE `is__underage = FALSE AND graduation_month IS NOT NULL`.
> Para income segment: campo `inferred_income_segments` em `underage_legal_guardians_relationship` (renda do próprio cliente, não do LG).
> Para principalidade: usar `pbr_most_recent` (não `pbr`) em `customer_engagement_and_profitability`.

| # | Pergunta | Dataset(s) | Lógica principal | Validada em | Observações |
|---|---|---|---|---|---|
| V34 | Quantos graduados únicos o Nu tem no mês atual? | `monthly_underage_customers` | `is__underage = FALSE AND graduation_month IS NOT NULL`, `COUNT(DISTINCT customer__id)`, `month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))` | 2026-04-30 | Valores: [a validar]. Ref: V27 mostra `graduates_w_cc` 262k (out/25) → 668k (mar/26), mas esse campo é só graduados com CC — volume total é maior. |
| V35 | Qual a taxa de atividade dos graduados nos primeiros meses após a graduação? | `monthly_underage_customers` + `customer_kpis` | JOIN por `customer__id` e `month = LAST_DAY(ADD_MONTHS(graduation_month, N))`, `active_nubank_customer_in_month = TRUE`, GROUP BY cohort | 2026-04-30 | Valores: [a validar]. Permite medir retenção D+1, D+3, D+6 por cohort. |
| V36 | Qual a distribuição de income segment dos graduados? | `underage_legal_guardians_relationship` | `inferred_income_segments`, join com `monthly_underage_customers WHERE is__underage = FALSE`, excluir NULL e `'under_18'` | 2026-04-30 | Valores: [a validar]. Graduados usam `inferred_income_segments` (renda própria) — diferente de U18 que usa `legal_guardian_income_segments`. Comparar com V31 para ver migração de segmento. |
| V37 | Como evolui o PBR dos graduados em D+30, D+60, D+90 e D+180 por cohort? | `monthly_underage_customers` (DISTINCT) + `customer_engagement_and_profitability` | Por cada D+N: `month = LAST_DAY(ADD_MONTHS(graduation_month, N))`, `pbr_most_recent = 1`, GROUP BY cohort | 2026-04-30 | Ampliação de V15 (só D+90). `pbr_most_recent` é BIGINT (`= 1`). Cohorts sem D+N fechado retornam zero. |

---

## ✏️ Como adicionar uma pergunta validada

```markdown
| V## | Pergunta exata | `dataset_etl` | campo ou lógica | YYYY-MM-DD | observações |
```

Regra: só adicionar após aprovação explícita da usuária.
