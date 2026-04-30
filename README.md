# U18 Dataset Catalog — Skill para Claude Code

Skill de catálogo de dados do segmento **Under 18 (U18)** do Nubank para uso com [Claude Code](https://claude.ai/code).

Permite consultar métricas, rodar queries e explorar datasets do segmento diretamente via linguagem natural — sem precisar saber SQL ou onde cada dado está no Databricks.

---

## O que essa skill faz

- **Overview completo do segmento** — perfil da base, métricas-chave, comportamento e contexto, sempre com dados frescos do Databricks
- **43 perguntas validadas** em 11 categorias (churn, NPS, principalidade, fraude, demográficos, graduados e mais)
- **Detecção de ambiente** — verifica e guia a configuração do Databricks na abertura
- **Catálogo de datasets** — inventário completo de tabelas ETL com lógica de uso e campos relevantes

---

## Pré-requisitos

- [Claude Code](https://claude.ai/code) instalado
- Acesso ao Databricks workspace do Nubank
- MCP `databricks-notebooks` configurado no Claude Code (ver abaixo)

---

## Instalação

### 1. Instalar a skill

```bash
# Cria o diretório de skills (se não existir) e clona o repositório
mkdir -p ~/.claude/skills
git clone https://github.com/millena-loureiro/u18-dataset-catalog-skill.git \
  ~/.claude/skills/u18-dataset-catalog
```

Pronto. A skill já está disponível no Claude Code.

### 2. Configurar o MCP do Databricks (necessário para queries ao vivo)

Abra o arquivo de configuração do Claude Code:

```bash
# macOS
open ~/.claude/settings.json
```

Adicione a entrada do MCP em `mcpServers`. O formato exato depende do setup interno do Nubank — consulte o time de plataforma ou o arquivo [`references/github-mcp-setup.md`](references/github-mcp-setup.md) incluído nesta skill.

### 3. Obter o warehouse_id do Databricks

A skill precisa do ID do SQL Warehouse para rodar queries. Para encontrar o seu:

1. Acesse o Databricks workspace do Nubank
2. Menu lateral → **SQL → SQL Warehouses**
3. Clique no warehouse que você usa normalmente
4. Aba **"Connection details"** → copie o trecho após `/sql/1.0/warehouses/`

```
Exemplo: /sql/1.0/warehouses/c49985d5fbac9862
                              ↑ esse é o warehouse_id
```

A skill pedirá esse ID automaticamente na primeira vez que for usada.

---

## Como usar

No Claude Code, rode:

```
/u18-dataset-catalog
```

A skill verifica o ambiente, mostra o status de configuração e apresenta o menu de opções.

Você também pode fazer perguntas diretamente:

```
qual o rNPS dos U18 esse mês?
quantos clientes graduaram em março?
como está o soft churn por faixa etária?
```

---

## Estrutura do repositório

```
u18-dataset-catalog/
├── SKILL.md                          # Definição principal da skill
└── references/
    ├── overview.md                   # Briefing completo do segmento (cache/fallback)
    ├── catalog.md                    # Inventário de datasets ETL
    ├── validated-questions.md        # 43 perguntas validadas com queries
    ├── faq.md                        # Perguntas testadas via Databricks
    └── github-mcp-setup.md          # Instruções de configuração do MCP
```

---

## Atualizar a skill

```bash
cd ~/.claude/skills/u18-dataset-catalog
git pull
```

---

## Compatibilidade

| Ferramenta | Status |
|---|---|
| Claude Code (CLI) | ✅ Suportado |
| MCP `databricks-notebooks` | ✅ Necessário para queries ao vivo |
| MCP Glean | ✅ Usado para descoberta de datasets (já vem ativo no Nubank) |
| MCP GitHub | ⚪ Opcional |
