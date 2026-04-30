# GitHub MCP Setup in Claude Code

## What is the GitHub MCP

The GitHub MCP (Model Context Protocol) allows Claude to access repositories,
read files, and navigate folder structures directly from the terminal, without needing
to clone the repository manually.

---

## Step-by-step installation

### 1. Prerequisites

- Node.js installed (`node --version` to check)
- Claude Code installed (`claude --version`)
- GitHub personal access token (see below)

### 2. Create a token on GitHub

1. Go to: https://github.com/settings/tokens
2. Click **"Generate new token (classic)"**
3. Check the permissions:
   - `repo` (full access to private repositories)
   - `read:org` (if your repos are in an organization)
4. Copy the generated token (starts with `ghp_...`)

### 3. Add the GitHub MCP to Claude Code

Run in the terminal:

```bash
claude mcp add github -- npx -y @modelcontextprotocol/server-github
```

When prompted, enter the token:

```bash
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_SEU_TOKEN_AQUI
```

### 4. Verify installation

```bash
claude mcp list
```

`github` should appear in the list of active MCPs.

---

## How Claude uses the MCP in this skill

With the MCP configured, Claude can automatically:

### List repository files
```
"List the files in the data/clientes folder of the repository minha-org/meu-repo"
```

### Read dataset content
```
"Read the first lines of the file data/clientes/base_clientes.csv"
```

### Discover new datasets
```
"What .parquet files exist in the repository?"
```

### Check folder structure
```
"Show the folder structure of the data/ directory"
```

---

## Variables to configure in SKILL.md

After installing, update the `SKILL.md` and `references/catalog.md` files with:

| Variable | Where to replace | Example |
|---|---|---|
| `SUA-ORG` | catalog.md line 3 | `nubank` |
| `SEU-REPO` | catalog.md line 3 | `data-lake-exports` |
| Dataset paths | catalog.md, each entry | `data/clientes/base.csv` |

---

## Troubleshooting

**Invalid token**: Check that the token has `repo` permissions and has not expired.

**Repository not found**: Confirm that the `org/repo` name is correct and that the token has access.

**File not found**: The path in the catalog may be outdated. Use the MCP to list
the directory and fix the catalog.

```bash
# To re-authenticate the MCP
claude mcp remove github
claude mcp add github -- npx -y @modelcontextprotocol/server-github
```

---

## Useful GitHub MCP command reference

| Action | MCP command |
|---|---|
| List directory | `list_directory` |
| Read file | `get_file_contents` |
| Search files | `search_code` |
| View recent commits | `list_commits` |
| View branches | `list_branches` |
