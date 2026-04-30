# Configuração do MCP GitHub no Claude Code

## O que é o MCP GitHub

O MCP (Model Context Protocol) do GitHub permite que o Claude acesse repositórios,
leia arquivos e navegue pela estrutura de pastas diretamente do terminal, sem precisar
clonar o repositório manualmente.

---

## Passo a passo de instalação

### 1. Pré-requisitos

- Node.js instalado (`node --version` para verificar)
- Claude Code instalado (`claude --version`)
- Token de acesso pessoal do GitHub (veja abaixo)

### 2. Criar token no GitHub

1. Acesse: https://github.com/settings/tokens
2. Clique em **"Generate new token (classic)"**
3. Marque as permissões:
   - `repo` (acesso completo a repositórios privados)
   - `read:org` (se seus repos estão em uma organização)
4. Copie o token gerado (começa com `ghp_...`)

### 3. Adicionar o MCP GitHub ao Claude Code

Execute no terminal:

```bash
claude mcp add github -- npx -y @modelcontextprotocol/server-github
```

Quando solicitado, informe o token:

```bash
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_SEU_TOKEN_AQUI
```

### 4. Verificar instalação

```bash
claude mcp list
```

Deve aparecer `github` na lista de MCPs ativos.

---

## Como o Claude usa o MCP nesta skill

Com o MCP configurado, o Claude consegue automaticamente:

### Listar arquivos do repositório
```
"Liste os arquivos na pasta data/clientes do repositório minha-org/meu-repo"
```

### Ler conteúdo de um dataset
```
"Leia as primeiras linhas do arquivo data/clientes/base_clientes.csv"
```

### Descobrir datasets novos
```
"Quais arquivos .parquet existem no repositório?"
```

### Verificar estrutura de pastas
```
"Mostre a estrutura de pastas do diretório data/"
```

---

## Variáveis a configurar no SKILL.md

Após instalar, atualize o arquivo `SKILL.md` e `references/catalog.md` com:

| Variável | Onde substituir | Exemplo |
|---|---|---|
| `SUA-ORG` | catalog.md linha 3 | `nubank` |
| `SEU-REPO` | catalog.md linha 3 | `data-lake-exports` |
| Paths dos datasets | catalog.md, cada entrada | `data/clientes/base.csv` |

---

## Solução de problemas

**Token inválido**: Verifique se o token tem as permissões `repo` e não expirou.

**Repositório não encontrado**: Confirme que o nome `org/repo` está correto e que o token tem acesso.

**Arquivo não encontrado**: O path no catálogo pode estar desatualizado. Use o MCP para listar
o diretório e corrija o catálogo.

```bash
# Para re-autenticar o MCP
claude mcp remove github
claude mcp add github -- npx -y @modelcontextprotocol/server-github
```

---

## Referência de comandos MCP GitHub úteis

| Ação | Comando MCP |
|---|---|
| Listar diretório | `list_directory` |
| Ler arquivo | `get_file_contents` |
| Buscar arquivos | `search_code` |
| Ver commits recentes | `list_commits` |
| Ver branches | `list_branches` |
