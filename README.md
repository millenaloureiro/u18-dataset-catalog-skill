# U18 Dataset Catalog — Skill for Claude Code

Data catalog skill for the **Under 18 (U18)** segment at Nubank, designed for use with [Claude Code](https://claude.ai/code).

Enables querying metrics, running queries, and exploring segment datasets directly via natural language — no SQL knowledge required, and no need to know where each dataset lives in Databricks.

---

## What this skill does

- **Full segment overview** — base profile, key metrics, behavior and context, always with fresh data from Databricks
- **43 validated questions** across 11 categories (churn, NPS, Primary bank status, fraud, demographics, Graduates and more)
- **Environment detection** — checks and guides Databricks configuration on startup
- **Dataset catalog** — complete inventory of ETL tables with usage logic and relevant fields

---

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- Access to the Nubank Databricks workspace
- MCP `databricks-notebooks` configured in Claude Code (see below)

---

## Installation

### 1. Install the skill

```bash
# Creates the skills directory (if it doesn't exist) and clones the repository
mkdir -p ~/.claude/skills
git clone https://github.com/millenaloureiro/u18-dataset-catalog-skill.git \
  ~/.claude/skills/u18-dataset-catalog
```

Done. The skill is now available in Claude Code.

### 2. Configure the Databricks MCP (required for live queries)

Open the Claude Code configuration file:

```bash
# macOS
open ~/.claude/settings.json
```

Add the MCP entry under `mcpServers`. The exact format depends on Nubank's internal setup — consult the platform team or the [`references/github-mcp-setup.md`](references/github-mcp-setup.md) file included in this skill.

### 3. Get your Databricks warehouse_id

The skill needs the SQL Warehouse ID to run queries. To find yours:

1. Access the Nubank Databricks workspace
2. Side menu → **SQL → SQL Warehouses**
3. Click on the warehouse you normally use
4. **"Connection details"** tab → copy the part after `/sql/1.0/warehouses/`

```
Example: /sql/1.0/warehouses/c49985d5fbac9862
                              ↑ this is the warehouse_id
```

The skill will automatically ask for this ID the first time it is used.

---

## How to use

In Claude Code, run:

```
/u18-dataset-catalog
```

The skill checks the environment, shows the configuration status, and presents the options menu.

You can also ask questions directly:

```
what is the rNPS for U18s this month?
how many customers graduated in March?
what does soft churn look like by age group?
```

---

## Repository structure

```
u18-dataset-catalog/
├── SKILL.md                          # Main skill definition
└── references/
    ├── overview.md                   # Full segment briefing (cache/fallback)
    ├── catalog.md                    # ETL dataset inventory
    ├── validated-questions.md        # 43 validated questions with queries
    ├── faq.md                        # Questions tested via Databricks
    └── github-mcp-setup.md          # MCP configuration instructions
```

---

## Update the skill

```bash
cd ~/.claude/skills/u18-dataset-catalog
git pull
```

---

## Compatibility

| Tool | Status |
|---|---|
| Claude Code (CLI) | ✅ Supported |
| MCP `databricks-notebooks` | ✅ Required for live queries |
| MCP Glean | ✅ Used for dataset discovery (already active at Nubank) |
| MCP GitHub | ⚪ Optional |
