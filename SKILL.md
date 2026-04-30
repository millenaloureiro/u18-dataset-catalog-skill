---
name: u18-dataset-catalog
description: >
  Catálogo centralizado de datasets do segmento Under 18 (U18) da Nubank.
  Use esta skill SEMPRE que o usuário pedir para fazer análises de dados, relatórios,
  explorar dados de clientes menores de idade, métricas de produto, engajamento,
  principalidade, churn, fraude ou qualquer tarefa que envolva dados do segmento U18.
  Antes de qualquer ação com dados, consulte este catálogo para identificar quais
  datasets usar, qual tabela ETL acessar e como utilizá-los corretamente.
  Comando direto: /u18-dataset-catalog
  Gatilhos: "analisa os dados de", "quais dados temos sobre", "me mostra o dataset",
  "carrega os dados", "faz um relatório de", "explora os dados", "quero ver métricas de",
  "como está o churn", "principalidade dos graduados", "taxa de fraude U18".
compatibility:
  tools:
    - databricks-nubank-sql (MCP) — para consultar tabelas ETL via SQL
    - databricks-notebooks (MCP) — para executar notebooks Databricks
---

# Dataset Catalog Skill — Segmento Under 18

## Objetivo

Esta skill existe para que o Claude saiba, antes de qualquer análise ou tarefa com dados,
**quais datasets existem no segmento U18**, **qual tabela ETL usar no Databricks** e
**em que situações cada um deve ser consultado**.

O catálogo cobre datasets de ownership do squad U18 (repositório `nubank/itaipu`),
tabelas `br__dataset`, `br__core` e as tabelas de output do projeto North Star Revamp (`usr.under18`).

---

## Apresentação inicial

Quando a skill for invocada — via `/u18-dataset-catalog`, por gatilho natural ou pergunta direta — siga este fluxo **antes de exibir o menu**:

### PASSO 0 — Verificação de ambiente (obrigatório na abertura)

Verifique silenciosamente o status de cada dependência e exiba o resultado **antes do menu**:

**O que verificar e como:**

Esta skill depende de **um único recurso externo** para funcionar com 100% das capacidades: acesso ao Databricks SQL para rodar queries ao vivo. Tudo o mais (arquivos do catálogo, perguntas validadas, overview em cache) funciona localmente sem nenhuma configuração.

Verifique os dois itens abaixo na ordem:

**1. MCP do Databricks (`databricks-notebooks`):**
Tente chamar `execute_sql` com `SELECT 1`. Observe o tipo de erro:
- Ferramenta executou → MCP está carregado ✅
- Erro "tool not found" ou similar → MCP não está carregado na sessão ❌
- Qualquer outro erro (ex: falta warehouse_id) → MCP carregado, mas precisa de configuração ⚠️

**2. warehouse_id:**
Se o MCP está carregado (✅ ou ⚠️), verifique se um warehouse_id foi informado nesta sessão:
- Sim → ✅
- Não → ❌ (bloqueador para rodar queries)

---

**Exiba sempre a mensagem de boas-vindas primeiro:**

```
Bem-vind@ ao U18 Dataset Catalog! 👋

Antes de começar, vou verificar rapidinho se o ambiente
está pronto para queries ao vivo.
```

Em seguida, exiba o checklist com o status real detectado:

```
⚙️ Verificando ambiente...

  MCP Databricks SQL   ✅ / ⚠️ / ❌
  SQL Warehouse ID     ✅ / ❌
```

---

**Se ambos ✅:** exiba `Tudo certo, vamos lá! 🎉` e prossiga para o menu.

**Se MCP ✅ mas warehouse_id ❌:**
```
Quase lá! O Databricks está conectado — só falta o warehouse_id
para eu conseguir rodar as queries.

Para encontrar o seu:
  1. Acesse o Databricks workspace do Nubank
  2. Menu lateral → SQL → SQL Warehouses
  3. Clique no warehouse que você usa normalmente
  4. Aba "Connection details" → copie o trecho após /sql/1.0/warehouses/
     Exemplo: /sql/1.0/warehouses/abc123  →  ID = abc123

Me passa o ID e já configuramos. Ou continue sem — o overview
usará dados em cache com a data do último acesso.

Continuar sem o ID? [s/n]
```

**Se MCP ❌ (não carregado):**
```
O MCP do Databricks não está carregado nesta sessão.
Sem ele as queries ficam bloqueadas e o overview usará dados em cache.

Para ativar:
  1. Abra ~/.claude/settings.json
  2. Confirme que "databricks-notebooks" aparece em "mcpServers"
  3. Reinicie o Claude Code

Se ainda não configurou o MCP, consulte references/github-mcp-setup.md
ou peça ajuda ao time de plataforma do Nubank.

Continuar assim mesmo? [s/n]
```

**Em qualquer caso**, se o usuário optar por continuar sem resolver, prossiga para o menu normalmente — a skill funciona com dados em cache.

---

Após a verificação (e eventual setup), exiba o menu principal:

```
📊 U18 Dataset Catalog — Nubank
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[0]  📋  Overview completo do segmento U18
[1]  🔍  Explorar dados por categoria
[2]  ❓  O que essa skill pode fazer?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 Número ou pergunta direta
```

### Se o usuário escolher [?] — O que essa skill pode fazer?

Responda com uma explicação curta e direta:

---
**Esta skill é um catálogo de dados do segmento U18 do Nubank.** Com ela você pode:

- **Ver um overview do segmento** — perfil da base, métricas-chave, comportamento e contexto, sempre com dados frescos do Databricks
- **Explorar por categoria** — escolha um tema (churn, NPS, principalidade, fraude, etc.) e veja as perguntas já testadas com as queries certas
- **Fazer perguntas em linguagem natural** — "qual o rNPS dos U18 esse mês?", "quantos graduaram em março?" — a skill identifica o dataset certo e executa a query
- **Descobrir qual tabela ETL usar** — para qualquer análise do segmento, consulte o catálogo antes de escrever SQL
- **Manter o conhecimento atualizado** — sempre que o Databricks estiver disponível, os dados são buscados ao vivo

O catálogo cobre **43 perguntas validadas** em **11 categorias**, além de um inventário completo de datasets com lógicas de uso, campos principais e alertas de precisão.

---

Após exibir, volte ao menu principal.

### Se o usuário escolher [0] — Overview completo

O overview **sempre deve refletir dados atuais**. Siga este fluxo obrigatório:

1. **Leia `references/overview.md`** para carregar a estrutura, contexto e definições
2. **Busque os números frescos no Databricks** rodando as queries abaixo antes de apresentar
   — nunca apresente os valores armazenados no arquivo como se fossem atuais
3. **Apresente o briefing de forma conversacional** — não despeje o arquivo bruto;
   use os dados frescos para construir uma narrativa fluida com os números do mês fechado mais recente
4. **Atualize `references/overview.md`** com os novos valores após apresentar,
   para que o arquivo sirva de fallback caso o Databricks esteja indisponível
5. Ao final, ofereça a opção de aprofundar em qualquer categoria via o menu [1–11]

**Queries obrigatórias para atualizar o overview** (rodar na ordem, mês = `LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))`):

```sql
-- [1] Base, releases e graduações
SELECT
  (SELECT COUNT(DISTINCT customer__id) FROM br__dataset.underage_current_snapshot) AS u18_ativos,
  SUM(CASE WHEN release_month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1)) THEN 1 ELSE 0 END) AS releases_mes,
  SUM(CASE WHEN graduation_month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1)) THEN 1 ELSE 0 END) AS graduacoes_mes
FROM br__dataset.monthly_underage_customers
WHERE month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))

-- [2] KPIs agregados do mês fechado
SELECT total_underages, graduates_w_cc, underage_rnps, graduates_rnps,
       underage_soft_churn, underage_hard_churn,
       graduates_pbr * 100 AS pbr_pct, graduates_pba * 100 AS pba_pct,
       underage_money_boxes_adoption * 100 AS caixinhas_pct,
       monthly_cc_pv, avg_underage_total_spend AS ticket_medio,
       underage_money_boxes_auc
FROM usr.under18.2025_h2_okrs_kpis_grouped_dataset
WHERE month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))

-- [3] Distribuição por faixa etária
SELECT customer_age_group,
       COUNT(DISTINCT customer__id) AS total,
       ROUND(COUNT(DISTINCT customer__id) * 100.0 / SUM(COUNT(DISTINCT customer__id)) OVER (), 1) AS pct
FROM br__dataset.underage_current_snapshot
GROUP BY 1 ORDER BY 2 DESC
```

Se o Databricks estiver indisponível, use os valores armazenados em `overview.md` sinalizando
claramente a data de referência: _"⚠️ Dados de referência — mês fechado mais recente disponível: [mês]"_.

### Se o usuário escolher [1] — Explorar por categoria

Apresente o submenu de categorias:

```
📊 U18 Dataset Catalog — Explorar por categoria
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 [1]  👤  Base de clientes U18
 [2]  📉  Churn
 [3]  ⭐  NPS / Satisfação
 [4]  🏦  Principalidade (PBR / PBA)
 [5]  📦  Produtos e Features
 [6]  💸  Transferências
 [7]  👨‍👩‍👧  Responsáveis Legais
 [8]  🚨  Fraude
 [9]  📈  OKRs e KPIs
[10]  🧬  Demográficos
[11]  🎓  Graduados
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 Número ou pergunta direta
```

Quando o usuário escolher uma categoria:

1. Liste as perguntas validadas daquela categoria a partir de **`references/validated-questions.md`**
   (perguntas com query verificada e aprovada pela usuária — fonte primária do menu)
2. Se houver perguntas adicionais em **`references/faq.md`** que não estejam no arquivo acima,
   inclua-as como opções secundárias sinalizadas com _(validado via Databricks)_
3. Pergunte qual o usuário quer executar ou se prefere adaptar para um contexto diferente
4. Execute e responda sempre com as seções **🧠 Racional** e **🎯 Precisão** ao final

> O overview do segmento está em `references/overview.md`.
> O catálogo completo de datasets está em `references/catalog.md`.
> As perguntas validadas e aprovadas estão em `references/validated-questions.md`.
> O FAQ com perguntas verificadas via Databricks está em `references/faq.md`.

---

## Fluxo obrigatório para qualquer análise

Sempre que uma tarefa envolver dados, siga este fluxo:

1. **Consulte o catálogo** em `references/catalog.md` para identificar o(s) dataset(s) relevantes
2. **Informe o usuário** qual dataset será usado e por quê, antes de prosseguir
3. **Execute a consulta** via `databricks-nubank-sql` usando a tabela ETL correta
4. **Responda com racional e precisão** (ver seção abaixo)
5. Se o dataset não estiver no catálogo, busque no Glean ou via Databricks e sugira adicioná-lo

---

## Fonte de dados

- **Repositório itaipu**: `nubank/itaipu` — datasets de ownership do squad U18 acessados via `datasets()` nos notebooks Databricks
- **Tabelas ETL**: `br__dataset.*`, `br__core.*` — acessadas via SQL no Databricks Unity Catalog
- **Tabelas de output**: `usr.under18.*` — geradas pelo projeto North Star Revamp
- **Schema Unity Catalog**: sempre usar nome completo (`schema.tabela`)

---

## Regras de seleção de dataset

| Tipo de tarefa | Dataset principal |
|---|---|
| Base de clientes U18 ativos vs. graduados | `br__dataset.monthly_underage_customers` |
| Visão atual da base U18 | `br__dataset.underage_current_snapshot` |
| Churn (hard) | `br__dataset.cross_product_customer_activity_v1` (`!valid_nubank_customer_in_month`) |
| Churn (soft) | `usr.under18.2025_h2_okrs_kpis_baseline_dataset` coluna `soft_churn` — ver definição abaixo |
| NPS / satisfação U18 | `br__dataset.internal_nps_responses` (filtrar `nps_type = "relationship"`) |
| Principalidade de graduados | `br__dataset.customer_engagement_and_profitability` (`pbr`, `pba`) |
| Adoção de caixinhas | `br__dataset.money_boxes_daily_custody` + `investments_money_boxes_flow` |
| Purchase volume CC | `br__dataset.clearing_info` + `additional_card_relationship_daily_snapshot` |
| Transferências / recebimentos | `br__dataset.transfer_outs_category` + `gba-all-transfers-in` |
| Portabilidade PIX (principalidade) | `br__dataset.pix_alias_claims` |
| Fraude / mule accounts | `br__dataset.fraud_fraudsters_and_suspects_big_mama_reports_metrics` + `mule_accounts_all_contestations` |
| Responsáveis legais (LGs) | `br__dataset.underage_legal_guardians_historical_relationship` |
| OKRs e KPIs mensais agregados | `usr.under18.2025_h2_okrs_kpis_grouped_dataset` |
| Análise granular cliente × mês | `usr.under18.2025_h2_okrs_kpis_baseline_dataset` |
| Taxa de fraude por faixa etária | `usr.under18.fraud_rate_dataset` |
| KPIs por tier, income segment ou faixa etária | `usr.under18.overview_segments_grouped_dataset_overall` (filtrar por `type`) |
| Distribuição geográfica por estado (UF) | `br__dataset.customer_id_to_customer_billing_address_state` + JOIN com snapshot U18 |
| Distribuição por plataforma (Android/iOS), fabricante ou modelo | `br__dataset.customer_device_aggregation_monthly` (mensal) ou `customer_id_to_nu_device_id_snapshot` (snapshot) |

**Definição de soft churn**: evento pontual que ocorre quando um cliente completa **4 meses consecutivos de inatividade**,
tendo sido ativo pelo menos uma vez antes (`never_active = 0`). Não é um estado contínuo — é o momento em que o cliente
"entra" no soft churn. A coluna `soft_churn` no baseline dataset registra esse evento (0 ou 1 por mês). Para análises
de churn, sempre usar o último mês fechado — meses abertos inflam os números.

**Join universal**: `customer__id` — presente em todos os datasets de cliente.
**Atenção**: nunca assuma um nome de coluna ou tabela. Sempre confirme no catálogo antes de escrever SQL.

---

## Formato obrigatório de resposta

**Toda resposta** — incluindo perguntas já catalogadas no FAQ — deve terminar com duas seções fixas:

### 🧠 Racional

Explique em linguagem acessível (para quem conhece o segmento U18 mas não sabe SQL) **por que** os dados foram
buscados naquele dataset e **o que o número significa** para o negócio. Evite jargão técnico; prefira analogias
de negócio.

Estruture o racional em 3 partes:
- **De onde veio o dado**: qual tabela e por quê ela é a fonte correta para essa pergunta
- **O que o número significa**: interpretação para o negócio (não para dados)
- **O que pode influenciar**: fatores que poderiam fazer o número variar (filtros de tempo, meses abertos, etc.)

_Exemplo:_
> "Usamos o snapshot atual porque ele só contém clientes que ainda são menores de idade hoje — diferente da tabela
> histórica, que inclui quem já graduou. Isso garante que o número reflita exatamente quem está ativo no segmento agora.
> Se o mês ainda não fechou, esse número pode estar ligeiramente diferente do que será no fechamento oficial."

### 🎯 Precisão

Indique o grau de confiança na resposta:

- **Alta** — o dado vem diretamente de uma tabela canônica do squad U18, sem transformações, e é consistente
  com análises similares verificadas em outros contextos (Databricks, Glean, dashboards QuickSight)
- **Média** — o dado está correto na fonte consultada, mas pode haver variações dependendo de filtros,
  janelas de tempo ou outras metodologias usadas em relatórios internos
- **Baixa** — há incerteza sobre se a fonte consultada é a mais atual ou se a lógica aplicada é equivalente
  à usada em outros arquivos internos

Se a precisão for **Média** ou **Baixa**, explique brevemente o motivo e sugira como validar
(ex: cruzar com dashboard QuickSight, verificar no Glean, comparar com `usr.under18.*`).

---

## Quando o dataset não está no catálogo

Se o usuário pedir dados que não constam no catálogo:
1. Avise que o dataset não está catalogado
2. Busque no Glean (`mcp__glean_default__search`) com termos como `itaipu under-18 dataset <tema>`
3. Se encontrar, sugira adicionar ao catálogo em `references/catalog.md`

---

## Atualização do catálogo

O catálogo em `references/catalog.md` deve ser atualizado sempre que:
- Novos datasets forem identificados para o segmento U18
- Tabelas ETL forem renomeadas ou descontinuadas
- Novos campos relevantes forem identificados em análises

O arquivo `references/validated-questions.md` deve ser atualizado sempre que:
- A usuária validar que uma resposta da skill está correta
- Uma nova pergunta for testada e aprovada com output real

---

> 📖 Leia `references/catalog.md` para o inventário completo de datasets.
> ✅ Leia `references/validated-questions.md` para perguntas validadas e aprovadas pela usuária.
> 🔧 Leia `references/github-mcp-setup.md` para instruções de configuração do MCP GitHub (opcional).
