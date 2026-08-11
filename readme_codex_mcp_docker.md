# Codex + Docker MCP

## 1. Voraussetzungen

```bash
cd ~/projects/codex

docker --version
codex --version
```

## 2. Docker MCP Gateway installieren

Für Linux x86_64 wurde Version `v0.43.3` verwendet.

```bash
cd ~/projects/codex

mkdir -p ~/.docker/cli-plugins

gh release download v0.43.3 \
  --repo docker/mcp-gateway \
  --pattern 'docker-mcp-linux-amd64.tar.gz'

tar -xzf docker-mcp-linux-amd64.tar.gz

mv docker-mcp ~/.docker/cli-plugins/docker-mcp
chmod +x ~/.docker/cli-plugins/docker-mcp

docker mcp version
```

## 3. Docker MCP Gateway in Codex registrieren

```bash
cd ~/projects/codex

codex mcp add docker -- docker mcp gateway run

codex mcp list
```

## 4. Docker MCP Catalog installieren

```bash
cd ~/projects/codex

docker mcp catalog pull mcp/docker-mcp-catalog:latest

docker mcp catalog list
```

## 5. Docker Docs MCP mit Codex verbinden

```bash
cd ~/projects/codex

docker mcp profile create \
  --name codex \
  --server catalog://mcp/docker-mcp-catalog/docker-docs \
  --connect codex
```

## 6. Profil prüfen

```bash
cd ~/projects/codex

docker mcp profile show codex
```

Das Profil sollte den Server enthalten:

```text
docker-docs
```

## 7. Codex starten

```bash
cd ~/projects/codex

codex
```

## 8. Docker MCP testen

Beispiel-Prompt:

```text
Nutze den Docker-Docs-MCP-Server.

Erkläre mir kurz aus der aktuellen Docker-Dokumentation:
Was ist der Unterschied zwischen einem Docker Image und einem Container?

Verwende ausschließlich Docker Docs über MCP.
```

Bei erfolgreichem Zugriff erscheint beispielsweise:

```text
Called MCP_DOCKER.fetch_docker_docs
```

Damit funktioniert:

```text
Codex
  ↓
Docker MCP Gateway
  ↓
Docker Docs MCP
  ↓
Docker Docs
```
