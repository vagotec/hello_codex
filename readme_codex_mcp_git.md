# Codex + GitHub MCP

## 1. Voraussetzungen

```bash
cd ~/projects/codex

codex --version
gh --version
```

## 2. GitHub MCP in Codex registrieren

```bash
cd ~/projects/codex

codex mcp add github \
  --url https://api.githubcopilot.com/mcp/ \
  --bearer-token-env-var GITHUB_MCP_TOKEN
```

## 3. Konfiguration prüfen

```bash
cd ~/projects/codex

codex mcp list
codex mcp get github
```

## 4. GitHub Token erstellen

Auf GitHub einen **Fine-grained Personal Access Token** erstellen.

Für einen Read-only-Test:

- Repository access: nur gewünschtes Repository
- Contents: Read-only
- Metadata: Read-only

Token niemals direkt in `config.toml` eintragen.

## 5. Token im Terminal setzen

```bash
cd ~/projects/codex

read -s -p "GitHub MCP Token: " GITHUB_MCP_TOKEN
echo
export GITHUB_MCP_TOKEN
```

Token einfügen und Enter drücken.

## 6. Codex starten

Im selben Terminal:

```bash
cd ~/projects/codex

codex
```

## 7. MCP testen

Beispiel-Prompt:

```text
Nutze den GitHub-MCP-Server.

Lies ausschließlich das Repository vagotec/hello_codex.
Verändere nichts.

Zeige mir:
- Repository-Name
- Default-Branch
- letzten Commit
- kurze Zusammenfassung der README.md

Verwende MCP und nicht gh oder git.
```

Bei erfolgreichem Zugriff erscheinen beispielsweise Tools wie:

```text
github.search_repositories
github.get_file_contents
github.list_commits
```

## MCP entfernen

```bash
cd ~/projects/codex

codex mcp remove github
```
