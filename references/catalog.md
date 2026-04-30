# Catálogo de Datasets — Segmento Under 18

> **Repositório central**: `nubank/itaipu`
> **Branch padrão**: `main`
> **Última atualização**: 2026-04-23
> **Domínio itaipu**: `under_eighteen`
> **ACG principal**: `acg.br.owner-squad.growth-brazil-under18`

---

## Como ler este catálogo

Cada dataset tem:
- **Itaipu path**: path no repositório itaipu (use via função `datasets()` no notebook)
- **Tabela ETL**: nome da tabela no Databricks Unity Catalog
- **Descrição**: o que contém
- **Quando usar**: situações em que este dataset é o correto
- **Campos principais**: colunas mais relevantes para análises U18
- **Granularidade**: o que representa cada linha

---

## 📂 Datasets Core U18 (itaipu — domínio `under_eighteen`)

Datasets de ownership do squad U18. Fonte primária para qualquer análise do segmento.

### `monthly-underage-customers`
- **Itaipu path**: `nu-br/dataset/monthly-underage-customers`
- **Tabela ETL**: `br__dataset.monthly_underage_customers`
- **Descrição**: Snapshot mensal de clientes U18 — inclui ativos, graduados e status de underage
- **Quando usar**: Base de qualquer análise U18. Filtragem por `is__underage` para ativos vs. graduados
- **Campos principais**: `customer__id`, `month`, `is__underage`, `release_month`, `graduation_month`, `customer_age`, `customer_age_group`, `customer_age_range`
- **Granularidade**: 1 linha = 1 cliente × 1 mês

### `underage-current-snapshot`
- **Itaipu path**: `nu-br/dataset/underage-current-snapshot`
- **Tabela ETL**: `br__dataset.underage_current_snapshot`
- **Descrição**: Snapshot atual de clientes ativamente U18 (1 linha por customer_id)
- **Quando usar**: Quando precisar da visão atual, não histórica, da base U18
- **Campos principais**: `customer__id`, `release_month`, `graduation_month`, `customer_age`, `customer_age_group`
- **Nota**: não possui `customer_age_range`. A coluna de faixa etária nesta tabela é `customer_age_group` (ex: `00_08`, `09_12`, `13_15`, `16_17`, `18+`)
- **Granularidade**: 1 linha = 1 cliente (snapshot atual)

### `current-underage-customers-ids`
- **Itaipu path**: `nu-br/dataset/current-underage-customers-ids`
- **Tabela ETL**: `br__dataset.current_underage_customers_ids`
- **Descrição**: Lista de IDs de clientes atualmente menores de 18 anos
- **Quando usar**: Filtros rápidos de elegibilidade; joins para identificar clientes U18 ativos
- **Campos principais**: `customer__id`
- **Granularidade**: 1 linha = 1 cliente U18 ativo

### `underage-legal-guardians-relationship`
- **Itaipu path**: `nu-br/dataset/underage-legal-guardians-relationship`
- **Tabela ETL**: `br__dataset.underage_legal_guardians_relationship`
- **Descrição**: Relacionamento atual entre clientes U18 e seus responsáveis legais — inclui campos demográficos do LG e do menor
- **Quando usar**: Análises de tier e income segment de U18 (via LG); income segment de graduados (via `inferred_income_segments`); contagem de LGs; experimentos de parental features
- **Campos principais**: `customer__id`, `legal_guardian_customer__id`, `legal_guardian_income_segments`, `inferred_income_segments`, `guardianship_status`, `is__underage`, `customer_age_group`
- **Granularidade**: 1 linha = 1 par cliente U18 × responsável legal. Um mesmo `customer__id` pode aparecer em mais de 1 linha caso tenha múltiplos responsáveis legais.
- **Lógica de income segment**:
  - **U18 ativos**: usar `legal_guardian_income_segments` — filtrar `guardianship_status IN ('active_group_lg_valid', 'inactive_group_graduation_lg_valid')` e `legal_guardian_income_segments != 'under_18'`. Quando há múltiplos LGs, pegar o de maior prioridade: `high_income > super_core > mass_market`.
  - **Graduados**: usar `inferred_income_segments` (renda inferida do próprio cliente)
  - Excluir: `income_segments = 'under_18'` (sem renda definida)
- **Lógica de tier** (via join com `customer_kpis`):
  - **U18 ativos**: tier do LG, via join `legal_guardian_customer__id → customer_kpis.customer__id`. Prioridade: `ultravioleta > nubank-mais > roxinho`. Excluir `under_18` e `PJ`.
  - **Graduados**: tier do próprio cliente via `customer_kpis` direto

### `underage-legal-guardians-historical-relationship`
- **Itaipu path**: `nu-br/dataset/underage-legal-guardians-historical-relationship`
- **Tabela ETL**: `br__dataset.underage_legal_guardians_historical_relationship`
- **Descrição**: Histórico de relacionamentos U18/responsável (via Social Platform)
- **Quando usar**: Análises longitudinais de vínculos familiares; detecção de mudanças de responsável
- **Campos principais**: `customer__id`, `legal_guardian_customer__id`, `guardianship_status`, `guardianship_started_at`, `guardianship_ended_at`, `is_canonical_guardianship`, `is_current_or_latest_guardianship`, `lg_not_valid`, `underage_not_valid`
- **Granularidade**: 1 linha = 1 par cliente × responsável por período. Um mesmo `customer__id` pode aparecer em mais de 1 linha caso tenha múltiplos responsáveis legais.
- **Atenção**: não tem coluna `ended_at`. Para filtrar vínculos ativos usar `guardianship_status = 'active_group_lg_valid_underage_valid'` AND `is_canonical_guardianship = TRUE`.

### `underage-legal-guardians-customers`
- **Itaipu path**: `nu-br/dataset/underage-legal-guardians-customers`
- **Tabela ETL**: `br__dataset.underage_legal_guardians_customers`
- **Descrição**: IDs de clientes que são responsáveis legais de um menor
- **Quando usar**: Segmentação de responsáveis legais para comunicações, experimentos com pais
- **Campos principais**: `customer__id` (legal guardian)
- **Granularidade**: 1 linha = 1 responsável legal

### `underage-enablement`
- **Itaipu path**: `nu-br/dataset/underage-enablement`
- **Tabela ETL**: `br__dataset.underage_enablement`
- **Descrição**: 1 linha por cliente U18 com flags booleanas indicando quais produtos estão habilitados
- **Quando usar**: Análise de adoção de produtos habilitados para U18; segmentação por produto ativo
- **Campos principais**: `customer__id`, flags booleanas por produto habilitado
- **Granularidade**: 1 linha = 1 cliente U18

### `underages-released-plus-60d-to-graduate`
- **Itaipu path**: `nu-br/dataset/underages-released-plus-60d-to-graduate`
- **Tabela ETL**: `br__dataset.underages_released_plus_60d_to_graduate`
- **Descrição**: Clientes que entraram no segmento U18 com mais de 60 dias até a graduação
- **Quando usar**: Análises de cohort de clientes com maior tempo de vida no segmento
- **Campos principais**: `customer__id`, `release_month`, `graduation_month`
- **Granularidade**: 1 linha = 1 cliente

### `creche-underage-customers`
- **Itaipu path**: `nu-br/dataset/creche-underage-customers`
- **Tabela ETL**: `br__dataset.creche_underage_customers`
- **Descrição**: IDs classificados como menores de idade via sistema Creche
- **Quando usar**: Validação de elegibilidade U18; cruzamento com outros sistemas de classificação etária
- **Campos principais**: `customer__id`
- **Granularidade**: 1 linha = 1 cliente

### `underage-eligible-list`
- **Itaipu path**: `nu-br/dataset/underage-eligible-list`
- **Tabela ETL**: `br__dataset.underage_eligible_list`
- **Descrição**: IDs elegíveis para o rollout do widget Under18
- **Quando usar**: Definição de população-alvo para experimentos e features U18
- **Campos principais**: `customer__id`
- **Granularidade**: 1 linha = 1 cliente elegível

---

## 📂 Segmentação e Perfil de Clientes

### `br_segments_v5`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.br_segments_v5`
- **Descrição**: Segmentação de renda de clientes BR por mês. Filtro `income_segments = "under_18"` identifica o segmento
- **Quando usar**: Filtrar clientes U18 por segmento de renda; cruzar com outros datasets sem usar monthly_underage_customers
- **Campos principais**: `customer__id`, `income_month` (alias `month`), `income_segments`, `sub_segments`, `customer_age_range`, `income_ensemble_monthly`, `graduated`, `flag_vulnerable_1sm`
- **Granularidade**: 1 linha = 1 cliente × 1 mês
- **Nota**: campo `graduated` (booleano) indica se o cliente é um graduado U18. `income_segments` = A/B/C/D/E (não usar valor literal `"under_18"` — esse é o valor do campo `income_segments` na `br_segments_v5` apenas para clientes sem renda definida ainda / menores)

### `customer_profile_segmentation`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.customer_profile_segmentation`
- **Descrição**: Segmentação de perfil de clientes — flag Ultravioleta, segmento de renda e tipo de cliente
- **Quando usar**: Identificar clientes Ultravioleta (UV); segmentação por perfil de renda atual; cruzar com base U18/graduados
- **Campos principais**: `customer__id`, `customer__is_uv` (booleano), `customer__income_segment`, `customer__type`
- **Granularidade**: 1 linha = 1 cliente (snapshot atual)
- **Atenção**: Owner é o squad VictimsProtection (Fraud) — requer acesso ao domínio fraud para alguns campos

### `customer_id_to_customer_billing_address_state`
- **Itaipu path**: `nu-br/dataset/customer-id-to-customer-billing-address-state`
- **Tabela ETL**: `br__dataset.customer_id_to_customer_billing_address_state`
- **Descrição**: Mapeamento direto de customer_id para estado (UF) do endereço de cobrança atual
- **Quando usar**: Análises geográficas de U18 e graduados; distribuição por estado; segmentação regional
- **Campos principais**: `customer__id`, estado (UF) — confirmar nome exato da coluna de UF
- **Granularidade**: 1 linha = 1 cliente (UF atual)

### `customer_id_to_customer_shipping_address_state`
- **Itaipu path**: `nu-br/dataset/customer-id-to-customer-shipping-address-state`
- **Tabela ETL**: `br__dataset.customer_id_to_customer_shipping_address_state`
- **Descrição**: Mapeamento direto de customer_id para estado (UF) do endereço de entrega atual
- **Quando usar**: Alternativa ao billing address para análises geográficas; preferir billing address como padrão
- **Campos principais**: `customer__id`, estado (UF) — confirmar nome exato da coluna de UF
- **Granularidade**: 1 linha = 1 cliente (UF atual)

### `customer_device_aggregation_monthly`
- **Itaipu path**: `nu-br/dataset/customer-device-aggregation-monthly`
- **Tabela ETL**: `br__dataset.customer_device_aggregation_monthly` ⚠️ confirmar nome exato
- **Descrição**: Agrega informações de device por cliente por mês a partir de eventos Magnitude. Permite entender adoção de plataforma (Android/iOS), fabricante e modelo de aparelho ao longo do tempo.
- **Quando usar**: Distribuição mensal de U18 por plataforma (Android vs iOS), fabricante ou modelo; JOIN com `monthly_underage_customers` por `customer_id` e `month`
- **Campos principais**: `customer_id`, `month`, `device_model`, `device_manufacturer`, `platform` (Android/iOS), `os_version` — ⚠️ nomes de colunas a confirmar via SQL
- **Granularidade**: 1 linha = 1 cliente × 1 mês
- **Fonte dos campos**: Confluence "Mobile Geolocation Datasets" + "Revamping App Foundation Monitoring" (artur_raw_data / Magnitude)

### `customer_id_to_nu_device_id_snapshot`
- **Itaipu path**: `nu-br/dataset/customer-id-to-nu-device-id-snapshot`
- **Tabela ETL**: `br__dataset.customer_id_to_nu_device_id_snapshot` ⚠️ confirmar nome exato
- **Descrição**: Snapshot atual do último device associado a cada customer_id — contém model, manufacturer e demais atributos do device
- **Quando usar**: Distribuição atual (snapshot) de U18 por plataforma ou fabricante sem necessidade de agrupamento mensal; mais simples que `customer_device_aggregation_monthly` para perguntas "hoje"
- **Campos principais**: `customer_id`, `nu_device_id`, `device_model`, `device_manufacturer`, `platform`, `os_version` — ⚠️ nomes a confirmar
- **Granularidade**: 1 linha = 1 customer_id (último device conhecido)

### `acquisition_funnel`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.acquisition_funnel`
- **Descrição**: Funil de aquisição com datas de release de clientes
- **Quando usar**: Análises de coorte por data de release; proporção de U18 vs. adultos no funil
- **Campos principais**: `customer__id`, `released_at`, `is_canonical`
- **Granularidade**: 1 linha = 1 evento de aquisição

---

## 📂 Engajamento e Atividade

### `cross_product_customer_activity_v1`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.cross_product_customer_activity_v1`
- **Descrição**: Atividade cross-produto do cliente por mês; inclui flag de cliente válido e ativo
- **Quando usar**: Definir hard churn (`!valid_nubank_customer_in_month`); calcular taxa de atividade
- **Campos principais**: `customer__id`, `savings_account__id`, `last_day_of_month` (alias `month`), `valid_nubank_customer_in_month`, `active_nubank_customer_in_month`
- **Granularidade**: 1 linha = 1 cliente × 1 mês

### `customer_kpis`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.customer_kpis`
- **Descrição**: KPIs mensais de clientes incluindo flag de atividade Nubank e tier do cliente
- **Quando usar**: Calcular taxa de atividade mensal; obter tier de clientes (U18 via LG, graduados diretamente); complementar `cross_product_customer_activity_v1`
- **Campos principais**: `customer__id`, `month`, `active_nubank_customer_in_month`, `tier`
- **Granularidade**: 1 linha = 1 cliente × 1 mês
- **Nota tier**: valores de `tier` = `roxinho`, `nubank-mais`, `ultravioleta`, `under_18`, `PJ`. Para análises de U18: tier do LG (join via `legal_guardian_customer__id`), excluindo `under_18` e `PJ`

### `customer_engagement_and_profitability`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.customer_engagement_and_profitability`
- **Descrição**: Engajamento e lucratividade por cliente/mês; inclui métricas de principalidade (PBR/PBA)
- **Quando usar**: Análise de principalidade de graduados; contribution margin; métricas de rentabilidade
- **Campos principais**: `customer__id`, `month`, `contribution_margin`, `pbr`, `pbr_most_recent`, `pba`, `pba_most_recent`
- **Granularidade**: 1 linha = 1 cliente × 1 mês
- **Atenção**: para análises de principalidade, usar **`pbr_most_recent`** e **`pba_most_recent`** — não `pbr` nem `pba`.

---

## 📂 NPS e Satisfação

### `internal-nps-responses`
- **Itaipu path**: `dataset/internal-nps-responses`
- **Tabela ETL**: `br__dataset.internal_nps_responses`
- **Descrição**: Respostas de NPS interno por cliente e mês; inclui NPS relacional e transacional
- **Quando usar**: Calcular rNPS de U18 e graduados; análise de satisfação; correlação NPS × comportamento
- **Campos principais**: `customer__id`, `month`, `nps`, `nps_type`, `nps_category`, `survey_rating__rated_at`, `template_name`
- **Granularidade**: 1 linha = 1 resposta de pesquisa

> **Encoding da coluna `nps`**: valores são **-1** (detrator), **0** (neutro), **1** (promotor) — não a nota bruta 0–10. NULL = sem resposta.
> **Nota U18**: Para oversampling U18, filtrar `template_name = "cmss--relationship--continuous-monitoring--under-18-ad-hoc--survey-hub"`. Para rNPS relacional da base geral (inclui U18), filtrar `nps_type = "relationship"` e `nps_category = "continuous_monitoring"` e fazer join com `monthly_underage_customers`.

---

## 📂 Produtos e Features

### `money_boxes_daily_custody`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.money_boxes_daily_custody`
- **Descrição**: Custódia diária de caixinhas (savings boxes) por cliente
- **Quando usar**: Calcular adoção de caixinhas, AUC (assets under custody) e saldo médio U18
- **Campos principais**: `customer__id`, `date`, `month`, `custody_value`
- **Granularidade**: 1 linha = 1 cliente × 1 dia

### `investments_money_boxes_flow`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.investments_money_boxes_flow`
- **Descrição**: Movimentações de caixinhas (aportes e resgates) por cliente
- **Quando usar**: Analisar frequência de uso de caixinhas, volume de inflows, comportamento de poupança U18
- **Campos principais**: `customer__id`, `date`, `month`, `movimentation_type` (purchase/redemption), `movimentation_amount`
- **Granularidade**: 1 linha = 1 movimentação

### `abcard_key_integrity`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.abcard_key_integrity`
- **Descrição**: Integridade de contas ABCard (cartão adicional vinculado a conta do responsável)
- **Quando usar**: Analisar adoção e ativação de ABCard por clientes U18
- **Campos principais**: `account__id`, `customer__id`
- **Granularidade**: 1 linha = 1 conta ABCard

### `account_key_integrity`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.account_key_integrity`
- **Descrição**: Integridade de contas de crédito (CC) por cliente; filtrável por primary/complete
- **Quando usar**: Determinar data de criação de conta CC; flag `cc_account_created` no baseline
- **Campos principais**: `customer__id`, `account__id`, `created_at`, `created_month`, `debug__is_primary`, `debug__is_complete`
- **Granularidade**: 1 linha = 1 conta

### `credit_card_daily_snapshot`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.credit_card_daily_snapshot`
- **Descrição**: Snapshot diário de cartões de crédito por relacionamento e status
- **Quando usar**: Status de cartão no final do mês; identificar cartões adicionais
- **Campos principais**: `relationship__id`, `card__id`, `is_additional_card`, `date`, `month`, `credit_card_status`, `add_card_creation_month`
- **Granularidade**: 1 linha = 1 cartão × 1 dia

### `additional_card_relationship_daily_snapshot`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.additional_card_relationship_daily_snapshot`
- **Descrição**: Snapshot diário de relacionamentos de cartão adicional
- **Quando usar**: Volume de compras com ABCard; adoção do cartão adicional por U18
- **Campos principais**: `customer__id` (holder), `relationship__id`, `date`, `month`, `card__id`
- **Granularidade**: 1 linha = 1 relacionamento de cartão adicional × 1 dia

---

## 📂 Transações Financeiras

### `settled-transactions-with-dissendium`
- **Itaipu path**: `dataset/settled-transactions-with-dissendium`
- **Tabela ETL**: `br__dataset.settled_transactions_with_dissendium`
- **Descrição**: Transações liquidadas de cartão de crédito enriquecidas com Dissendium
- **Quando usar**: Identificar primeira transação CC (data de ativação); purchase volume por conta
- **Campos principais**: `account__id`, `transaction__time`, `transaction__id`, `transaction__amount`
- **Granularidade**: 1 linha = 1 transação liquidada

### `clearing_info`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.clearing_info`
- **Descrição**: Informações de clearing de cartão de crédito (purchase volume mensal)
- **Quando usar**: Calcular PV mensal de CC por conta e cartão
- **Campos principais**: `account__id`, `card__id`, `date`, `month`, `transaction_amount_brl`, `transaction__id`, `entry_index`
- **Granularidade**: 1 linha = 1 entrada de clearing

### `transfer_outs_category`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.transfer_outs_category`
- **Descrição**: Transferências enviadas com categorização (self-transfer, external, etc.)
- **Quando usar**: Calcular volume de transfers out; identificar self-transfers (portabilidade)
- **Campos principais**: `sender_customer__id`, `transfer_out__amount`, `transfer_out__id`, `receiver_category`, `transfer_kind`, `transfer_out__succeeded_at`, `transfer_out__post_date`, `transfer_out__status`
- **Atenção**: não tem coluna `month` — derivar com `LAST_DAY(transfer_out__post_date)`. Status de sucesso = `transfer_out_status__successful`.
- **Granularidade**: 1 linha = 1 transferência enviada

### `gba-all-transfers-in`
- **Itaipu path**: `nu-br/dataset/gba-all-transfers-in`
- **Tabela ETL**: `br__dataset.gba_all_transfers_in`
- **Descrição**: Todas as transferências recebidas (PIX, TED, etc.) por cliente
- **Quando usar**: Calcular volume de recebimentos mensais; analisar principalidade via recebimentos
- **Campos principais**: `customer__id`, `transfer_in__id`, `transfer_in__created_at`, `transfer_in__succeeded_at`, `transfer_in__amount`, `month`
- **Granularidade**: 1 linha = 1 transferência recebida

### `debit_purchases` (br__core)
- **Itaipu path**: —
- **Tabela ETL**: `br__core.debit_purchases`
- **Descrição**: Compras no débito por conta poupança
- **Quando usar**: Calcular PV débito mensal por cliente; total_spend U18
- **Campos principais**: `savings_account__id`, `purchase__id`, `purchase__final_amount`, `purchase__occurred_at`, `month`
- **Granularidade**: 1 linha = 1 compra débito

### `pix_alias_claims`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.pix_alias_claims`
- **Descrição**: Pedidos de portabilidade de chave PIX (entrada e saída)
- **Quando usar**: Analisar portabilidade de chave PIX como proxy de principalidade (`key_claimed` = chave vindo para Nubank, `key_lost` = chave saindo)
- **Campos principais**: `customer__id`, `claim__type`, `claim__status`, `claim__direction`, `claimer__customer_type`, `month`
- **Granularidade**: 1 linha = 1 pedido de portabilidade

---

## 📂 Fraude

### `fraud_fraudsters_and_suspects_big_mama_reports_metrics`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.fraud_fraudsters_and_suspects_big_mama_reports_metrics`
- **Descrição**: Dados de fraudadores confirmados e suspeitos com data da primeira ocorrência
- **Quando usar**: Cruzar com incidentes CSI para classificar se vítima era fraudster; calcular fraud rate
- **Campos principais**: `customer__id`, `first_fraudster_at`
- **Granularidade**: 1 linha = 1 fraudster/suspect

### `mule_accounts_all_contestations`
- **Itaipu path**: —
- **Tabela ETL**: `br__dataset.mule_accounts_all_contestations`
- **Descrição**: Contas identificadas como laranjas (mule accounts) com data de identificação
- **Quando usar**: Calcular taxa de contas laranja entre U18; monitoramento de fraude
- **Campos principais**: `customer__id`, `fraudster_at`, `contested_amount`, `recovery`, `report__reason`, `report__source`
- **Granularidade**: 1 linha = 1 contestação de conta laranja
- **Atenção**: não tem coluna `month` — derivar com `LAST_DAY(CAST(fraudster_at AS DATE))`.

> **Nota**: Dados de CSI (Central de Segurança de Incidentes) são acessados via `csiMovementsCensored` do import `/squads/loss-mitigation/Third-Party-Fraud/BeSec/BeSec-Imports-uc`.

---

## 📂 Snapshots de Clientes (br__core)

### `customer_daily_snapshot`
- **Itaipu path**: —
- **Tabela ETL**: `br__core.customer_daily_snapshot`
- **Descrição**: Snapshot diário de clientes PF com status de contas e endereço completo
- **Quando usar**: Contagem total de clientes Nubank (U18 vs. adultos); status de conta poupança/CC; análises geográficas por estado/cidade
- **Campos principais**: `customer__id`, `customer_type`, `savings_account__id`, `savings_account__status`, `credit_card_account__status`, `date`, `month`, `customer__billing_address_state`, `customer__billing_address_city`, `customer__shipping_address_state`, `customer__shipping_address_city`
- **Granularidade**: 1 linha = 1 cliente × 1 dia
- **Nota geográfica**: `customer__billing_address_state` é o campo mais confiável para UF. Para lookup leve (somente UF, sem demais colunas), usar `customer_id_to_customer_billing_address_state`

### `credit_card_account_current_snapshot`
- **Itaipu path**: —
- **Tabela ETL**: `br__core.credit_card_account_current_snapshot`
- **Descrição**: Snapshot atual de contas de crédito
- **Quando usar**: Joins com ABCard para obter status atual da conta CC
- **Campos principais**: `account__id`, `customer__id`, `credit_card_account__created_at`, `credit_card_account__status`
- **Granularidade**: 1 linha = 1 conta de crédito (snapshot atual)

---

## 📂 Tabelas de Output — North Star Revamp (usr.under18)

Tabelas geradas pelo projeto North Star Revamp. Fonte para dashboards QuickSight U18.

### `2025_h2_okrs_kpis_baseline_dataset`
- **Tabela ETL**: `usr.under18.2025_h2_okrs_kpis_baseline_dataset`
- **Descrição**: Dataset baseline combinando todos os datasets U18 em nível de cliente × mês. Contém métricas de churn, CC, caixinhas, PIX, NPS, atividade e lucratividade
- **Quando usar**: Base para qualquer análise granular U18; construção de novos KPIs; input para modelo WOE/IV de PBR
- **Campos principais**: `customer__id`, `month`, `is__underage`, `months_after_release`, `is__hard_churn`, `soft_churn`, `nps`, `pbr`, `pba`, `contribution_margin`, `cc_purchase_volume`, `total_spend`, `active_money_boxes_customer`, `key_claimed`, `key_lost`, e demais métricas de produto
- **Granularidade**: 1 linha = 1 cliente × 1 mês

### `2025_h2_okrs_kpis_grouped_dataset`
- **Tabela ETL**: `usr.under18.2025_h2_okrs_kpis_grouped_dataset`
- **Descrição**: Dataset agregado por mês com todos os OKRs e KPIs do segmento U18 (underages + graduates)
- **Quando usar**: Alimentar dashboards QuickSight; acompanhar OKRs mensais; relatórios executivos
- **Campos principais**: `month`, `total_underages`, `graduates_w_cc`, `abc_active_users`, `monthly_cc_pv`, `underage_rnps`, `graduates_rnps`, `graduates_pbr`, `graduates_pba`, `underage_money_boxes_adoption`, `underage_soft_churn`, `underage_pix_key_claimed`
- **Granularidade**: 1 linha = 1 mês

### `overview_segments_grouped_dataset_overall`
- **Tabela ETL**: `usr.under18.overview_segments_grouped_dataset_overall`
- **Descrição**: Dataset agregado por mês com todos os OKRs/KPIs do segmento U18, segmentado por `type` (customer_age_group / tier / income_segments_group). União de três datasets parciais.
- **Quando usar**: Análises de KPIs por faixa etária, tier ou income segment. Fonte principal para perguntas como "qual tier tem maior PBR?" ou "qual income segment tem maior taxa de caixinhas?"
- **Campos principais**: `month`, `agg_column` (valor da dimensão), `type` (dimensão: age_group/tier/income), `total_underages`, `graduates_w_cc`, `abc_active_users`, `monthly_cc_pv`, `rnps`, `activity_rate`, `soft_churn`, `hard_churn`, `released_accounts`, `money_boxes_adoption`, `money_boxes_auc`, `avg_total_spend`, `customers_pix_key_claimed`, `total_legal_guardians`
- **Granularidade**: 1 linha = 1 mês × 1 valor de dimensão × 1 tipo de dimensão
- **Gerado por**: notebook `[2025-12][Updated] QuickSight Segments Monitoring Base Dataset.ipynb`
- **Tabelas intermediárias** (geradas mensalmente com sufixo `_YYYYMM`):
  - `usr.under18.overview_segments_grouped_dataset_by_age_group_YYYYMM`
  - `usr.under18.overview_segments_grouped_dataset_by_tier_YYYYMM`
  - `usr.under18.overview_segments_grouped_dataset_by_income_segments_YYYYMM`
- **Atenção**: valores de `type` = `customer_age_group`, `tier`, `income_segments_group`. Filtrar pelo `type` antes de agregar para evitar dupla contagem.

### `fraud_rate_dataset`
- **Tabela ETL**: `usr.under18.fraud_rate_dataset`
- **Descrição**: Taxa de fraude mensal para clientes U18, segmentada por faixa etária (`0-12`, `13-17`, `0-17`)
- **Quando usar**: Monitoramento de fraude no segmento; comparativo por faixa etária
- **Campos principais**: `month`, `customer_age_range`, `fraud_rate`
- **Granularidade**: 1 linha = 1 mês × 1 faixa etária
- **Atenção**: `fraud_rate` já está em % — não multiplicar. `month` usa o primeiro dia do mês (`2026-03-01`), diferente das demais tabelas que usam `LAST_DAY`.

---

## 🔗 Relações entre datasets

```
monthly_underage_customers (customer__id, month)  ← BASE PRINCIPAL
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

**Campo de join universal**: `customer__id` — presente em todos os datasets de cliente.

---

## ✏️ Como adicionar um novo dataset

```markdown
### `nome-do-dataset`
- **Itaipu path**: `nu-br/dataset/nome-do-dataset` (ou `—` se não for itaipu)
- **Tabela ETL**: `schema.tabela`
- **Descrição**: 
- **Quando usar**: 
- **Campos principais**: 
- **Granularidade**: 
```
