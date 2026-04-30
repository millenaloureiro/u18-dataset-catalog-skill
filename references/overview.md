# Overview do Segmento Under 18 — Nubank Brasil

> ⚠️ **Este arquivo é um fallback — não use os números diretamente.**
> Quando apresentar o overview, a skill deve **sempre buscar valores frescos no Databricks** primeiro.
> Os números abaixo são atualizados automaticamente pela skill após cada consulta bem-sucedida.
> Última atualização automática: **abril/2026** — se esta data estiver defasada, rode o overview novamente.

---

## 🏗️ O que é o segmento U18?

Clientes que abriram conta no Nubank sendo **menores de idade** (até 17 anos), com o consentimento de um responsável legal (LG). O produto é uma conta de pagamento — sem cartão de crédito próprio. O cliente permanece "U18 ativo" até completar 18 anos, momento em que **gradua** automaticamente e migra para o segmento de adultos.

**Jornada resumida:**
```
Release (abertura de conta) → U18 Ativo → Graduação (18 anos) → Cliente adulto
```

---

## 👥 Tamanho e Perfil da Base

O segmento tem hoje **6,5 milhões de clientes ativos**. É uma base que se renova constantemente: todo mês entram ~256k novos menores (releases) e saem ~108k que completam 18 anos (graduações). O saldo líquido é positivo — o segmento cresce.

Esse fluxo contínuo de entrada e saída é uma das particularidades do U18: ao contrário de outros segmentos, a "saída" (graduação) não é churn — é sucesso. O objetivo do segmento é que o cliente gradua fidelizado ao Nubank.

| Métrica | Valor | Referência |
|---|---|---|
| U18 ativos (snapshot) | **6.496.255** | abr/2026 |
| Releases por mês | **256.456** | mar/2026 |
| Graduações por mês | **108.516** | mar/2026 |
| Graduações previstas (próx. 3 meses) | **~359k** | abr/2026 |
| Responsáveis legais únicos (histórico) | **7.548.088** | abr/2026 |
| Responsáveis legais únicos ativos | **~5,7MM** | abr/2026 |

### Distribuição por faixa etária (base ativa)

A base é concentrada em adolescentes — não em crianças pequenas. Isso tem implicações diretas de produto e comunicação: o público principal já tem autonomia para usar o app, entende dinheiro e está formando seus hábitos financeiros.

| Faixa | % da base | Contexto |
|---|---|---|
| 00–08 anos | 1,9% | Muito pequena — conta gerenciada quase exclusivamente pelo LG |
| 09–12 anos | 17,9% | Pré-adolescentes — engajamento financeiro ainda limitado |
| 13–15 anos | **41,3%** | **Maior faixa** — coração da base |
| 16–17 anos | 38,9% | Alta autonomia, próximos da graduação |
| 18+ | ~0,1% | Janela de processamento — desconsiderar |

> **Por que importa**: ~80% da base está entre 13–17 anos, ou seja, a menos de 5 anos da graduação. A janela de fidelização é curta — e começa agora.

---

## 📉 Saúde da Base — Churn

| Métrica | Valor | Tendência |
|---|---|---|
| Hard churn (conta encerrada) | **0,01%/mês** | Estável |
| Soft churn (4 meses inativo) | **0,29%/mês** | Estável (~35x maior que hard churn) |

### Soft churn por faixa etária (mar/2026)

| Faixa | Taxa soft churn |
|---|---|
| 00–08 | **0,63%** ← maior risco |
| 16–17 | 0,44% |
| 09–12 | 0,37% |
| 13–15 | 0,32% |

> **Definição**: soft churn é o **evento pontual** em que o cliente completa 4 meses consecutivos de inatividade (tendo sido ativo antes). Não é um estado — é o mês em que "entra" no churn. Menores de 8 anos têm maior churn pois a conta é gerenciada quase exclusivamente pelo LG, com baixíssimo engajamento próprio.

---

## ⭐ Satisfação — NPS

| Grupo | rNPS | Detalhes |
|---|---|---|
| U18 ativos | **61,1** | Excelente (>50 = excelente) |
| Graduados | **69,4** | +8 pts vs U18 ativos |

### Distribuição promotores/neutros/detratores (U18, mar/2026)
- Promotores: **74,1%**
- Neutros: 12,8%
- Detratores: 13,1%
- Base de respondentes: ~62k/mês

> **O que significa**: rNPS de 61 é alto para um produto financeiro. O salto de 8 pts na graduação sugere que clientes ficam ainda mais satisfeitos ao migrar para o produto adulto — bom sinal de fidelidade.

### ⚠️ Limitações do rNPS para U18 (contexto North Star Revamp)

O rNPS **não é um indicador confiável de lealdade para este segmento**. Evidências internas e externas apontam para falhas estruturais:

- **Correlação quase nula com comportamento**: r = 0,09 entre rNPS e PBR — o NPS explica menos de 1% da variação em principalidade. Um cliente promotor tem a mesma probabilidade de usar o Nubank como banco principal que um detrator.
- **Não-compreensão da pergunta**: ~24% dos detratores relataram não entender o que estava sendo perguntado. O enunciado pressupõe capacidade de avaliar e recomendar um banco — algo que muitos menores não conseguem fazer de forma significativa.
- **Viés geracional (Gen Z)**: adolescentes sistematicamente dão notas mais baixas em surveys de lealdade em relação a adultos, independente da satisfação real (Qualtrics XM, 2022; Bain PRISM, confirmado). O benchmark de rNPS foi construído para adultos.
- **Inadequação cognitiva para menores de 13 anos**: a pergunta foi enviada a clientes de 9 anos, que carecem de desenvolvimento cognitivo para avaliar lealdade bancária.

**Decisão**: o rNPS será substituído por um **modelo de propensão a PBR** (score comportamental baseado em transações, produtos ativos e engajamento) como North Star do segmento. Dados comportamentais têm maior poder preditivo e não dependem de auto-avaliação.

---

## 🏦 Principalidade (PBR / PBA)

Principalidade mede se o Nubank é o **banco principal** do cliente — ou seja, o banco onde ele concentra suas transações e saldo. É o indicador mais importante de fidelidade real, porque reflete comportamento, não intenção declarada.

Para o segmento U18, a principalidade é medida **após a graduação**: o menor ainda não tem renda própria nem cartão de crédito próprio, então o comportamento pré-18 é limitado. O que o segmento controla é o quanto o cliente chega na graduação engajado e habituado ao Nubank — o que influencia diretamente a probabilidade de ele adotar o Nubank como banco principal ao virar adulto.

| Métrica | Valor | Referência |
|---|---|---|
| PBR graduados | **46,6%** | mar/2026 |
| PBA graduados | **48,2%** | mar/2026 |
| PBR D+90 por cohort (recente) | **~35–38%** | cohorts out–dez/2025 |

> Quase metade dos graduados já usa o Nubank como banco principal — resultado diretamente influenciado pelo engajamento durante a fase U18. O modelo de propensão a PBR (North Star Revamp) foi criado para identificar, ainda durante a fase U18, quais clientes têm maior chance de se tornarem banco principal ao graduar.

---

## 📦 Produtos e Engajamento

O portfólio de produtos disponíveis para U18 é limitado por regulação: menores não podem ter cartão de crédito próprio nem tomar crédito. Os produtos disponíveis são conta de pagamento (débito, PIX, transferências) e investimentos (Caixinhas). O cartão de crédito aparece nas métricas como um produto do responsável legal — é o LG que tem o CC, e o menor usa como adicional.

**Caixinhas** são o produto-âncora do segmento: 40% de adoção significa que 4 em cada 10 U18s têm dinheiro guardado no Nubank — um nível de engajamento financeiro expressivo para esse público e um forte indicador de que o cliente está usando o Nubank como referência financeira, não só como conta de mesada.

| Produto | Métrica | Valor | Referência |
|---|---|---|---|
| Caixinhas | Adoção | **39,8%** dos U18 | mar/2026 |
| Caixinhas | AUC total | **R$765,9MM** | mar/2026 |
| Cartão de crédito (via LG) | Adoção | **7,5%** dos U18 | mar/2026 |
| Cartão de crédito | PV mensal | **R$238,8MM** | mar/2026 |
| PIX | Portabilidade de chave/mês | **~18,3k clientes (0,29%)** | mar/2026 |
| Gastos totais | Ticket médio | **R$575,72/cliente ativo** | mar/2026 |

---

## 🧬 Demográficos

Uma particularidade importante do segmento: **tier e income segment de U18 não são próprios do menor — são herdados do responsável legal (LG)**. Isso ocorre porque menores não têm renda própria nem histórico financeiro para segmentação direta. Na prática, um adolescente filho de um LG Ultravioleta é classificado como Ultravioleta no sistema, mesmo que ele próprio não tenha qualquer produto de alta renda.

Isso significa que a distribuição socioeconômica da base U18 **reflete a base adulta do Nubank** — e explica por que a base U18 é tão concentrada em mass market: o Nubank tem predominância em clientes de renda média/baixa no Brasil.

### Tier (mar/2026)

A base U18 é quase inteiramente roxinho — o tier de entrada. Menos de 2% tem tier elevado via LG.

| Tier | % da base U18 |
|---|---|
| Roxinho | **98,2%** |
| Nubank Mais | 0,9% |
| Ultravioleta | 0,9% |

### Income Segment (mar/2026)

Concentração expressiva em mass market, consistente com o perfil socioeconômico da base adulta do Nubank no Brasil.

| Income Segment | % da base U18 |
|---|---|
| Mass Market | **90,8%** |
| Super Core | 6,8% |
| High Income | 2,4% |

### Gênero

> ⚠️ Dataset de gênero ainda não mapeado no catálogo. Não foi identificada uma tabela ETL canônica com essa informação para clientes U18. A validar via Glean ou com o squad de data.

### Distribuição Geográfica (UF)

A distribuição geográfica segue o padrão da base adulta do Nubank, com concentração nos estados mais populosos do Sudeste e Nordeste. A query de validação requer tratamento especial da tabela de endereço (formato chave-valor) — valores a confirmar.

_Top UFs esperados: SP, RJ, MG, BA, RS — alinhado com a base geral Nubank._

### Device e Plataforma

Predominância Android esperada (~75–80%), alinhada com a base geral do Nubank no Brasil. Distribuição por fabricante e modelo ainda a validar — nomes de colunas do dataset `customer_device_aggregation_monthly` precisam ser confirmados via Databricks.

---

## 👨‍👩‍👧 Responsáveis Legais (LGs)

Todo cliente U18 precisa de um responsável legal (LG) para abrir conta — é uma exigência regulatória. O LG é tipicamente pai, mãe ou tutor, e é quem consente com a abertura da conta e pode gerenciá-la. Isso cria uma dinâmica única: a conta do menor é sempre vinculada a um adulto que já é (ou pode se tornar) cliente do Nubank.

Isso tem implicações analíticas importantes: o LG é a ponte entre o U18 e o produto adulto. Quando o menor gradua, o relacionamento do LG com o Nubank influencia a adoção de produtos pós-graduação. Além disso, como mencionado na seção de demográficos, tier e income segment do U18 são herdados do LG.

| Métrica | Valor |
|---|---|
| LGs únicos histórico total | ~7,5MM |
| LGs únicos ativos (estimativa) | ~5,7MM |
| U18s com múltiplos LGs | ~21–22k (casais separados, tipicamente) |
| U18s sem LG ativo | ~1.384 (casos extremamente raros) |

---

## 🎓 Graduados

Graduados são ex-U18s que completaram 18 anos e migraram automaticamente para o segmento adulto. É a cohort mais estratégica do segmento: são clientes que cresceram com o Nubank, já conhecem o produto profundamente e chegam à vida adulta financeira com o Nubank como referência.

O comportamento pós-graduação é o principal indicador de sucesso do segmento U18. Um graduado com alta principalidade (PBR) confirma que a jornada U18 cumpriu seu papel. Por isso, o North Star Revamp mede o impacto do U18 pela **propensão a PBR** dos graduados, não pelo NPS durante a fase menor.

| Métrica | Valor | Referência |
|---|---|---|
| Graduados com CC | **668k** | mar/2026 |
| Total de graduados na base | **[a validar via SQL]** | — |
| Crescimento graduates_w_cc | **+154% em 6 meses** | out/25→mar/26 |
| rNPS graduados | 69,4 | ver seção NPS |
| PBR graduados | 46,6% | ver seção Principalidade |

> **Nota**: `graduates_w_cc` conta apenas graduados com cartão de crédito ativo — é um subconjunto. O total real de graduados na base é maior. Para consultar: `SELECT COUNT(DISTINCT customer__id) FROM br__dataset.monthly_underage_customers WHERE is__underage = FALSE AND graduation_month IS NOT NULL AND month = LAST_DAY(ADD_MONTHS(CURRENT_DATE, -1))`.

---

## 🚨 Fraude

O perfil de fraude do segmento U18 é heterogêneo por faixa etária. Adolescentes de 13–17 anos têm taxa de fraude significativamente maior que crianças menores — a hipótese é que têm maior autonomia para executar transações, maior exposição social a esquemas de fraude (especialmente via redes sociais) e menor percepção de risco.

O risco de mule account (conta usada como intermediária em esquemas de lavagem) é uma ameaça específica desse público: adolescentes podem ser cooptados por terceiros para "emprestar" a conta sem entender as consequências.

| Métrica | Valor | Referência |
|---|---|---|
| Taxa de fraude geral (0–17) | **0,65%** | mar/2026 |
| Taxa 13–17 anos | **1,42%** | mar/2026 |
| Taxa 0–12 anos | 0,41% | mar/2026 |
| Mule accounts identificados/mês | **~817 clientes (0,013%)** | mar/2026 |

> Adolescentes de 13–17 anos têm taxa de fraude 3,5x maior que crianças de 0–12. Apesar do volume absoluto ser pequeno em relação à base total, é um risco operacional relevante pelo perfil de vulnerabilidade do público.

---

## 🔑 Métricas-chave e o que significam

| Métrica | O que mede | Sinal positivo |
|---|---|---|
| **rNPS** | Satisfação relacional (promotores − detratores) | > 50; U18 = 61, graduados = 69 |
| **Soft churn** | % que ficou 4 meses inativo tendo sido ativo | < 0,3%; estável = bom |
| **PBR** | % que usa Nu como banco principal | > 40% em graduados = bom |
| **Adoção caixinhas** | % U18 com pelo menos 1 caixinha ativa | ~40%; indicador de engajamento financeiro |
| **PV CC** | Volume de compras no cartão vinculado ao LG | Crescimento = U18 usando o produto |
| **Ticket médio** | Gasto médio por cliente ativo no mês | Indica profundidade de uso |
| **Graduações/mês** | Volume de clientes saindo do segmento | ~108k/mês — fluxo constante de saída |
| **Releases/mês** | Volume de novos clientes entrando | ~254k/mês — crescimento saudável |

---

## 📊 Tabelas de output do segmento (North Star Revamp)

Geradas mensalmente pelo notebook `[2025-12][Updated] QuickSight Segments Monitoring Base Dataset.ipynb`:

| Tabela | O que contém |
|---|---|
| `usr.under18.2025_h2_okrs_kpis_grouped_dataset` | KPIs mensais agregados (U18 + graduados) — alimenta dashboards |
| `usr.under18.2025_h2_okrs_kpis_baseline_dataset` | Granular por cliente × mês |
| `usr.under18.overview_segments_grouped_dataset_overall` | KPIs por tier / income segment / faixa etária |
| `usr.under18.fraud_rate_dataset` | Taxa de fraude por faixa etária |
