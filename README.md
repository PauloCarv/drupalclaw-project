# DrupalClaw

A self-hosted, agent-first Drupal development workspace. Runs entirely in Docker and provides a browser-based IDE with chat, terminal, editor, file browser, and Drupal-specific panels — all powered by an AI agent with support for multiple LLM providers (GitHub Copilot, Anthropic Claude, OpenAI, and others).

## What it is

DrupalClaw wraps [PiClaw](https://github.com/rcarmo/piclaw) (a Bun/TypeScript AI agent backend) with a custom React frontend and a Drupal-specific toolset:

- **Chat** — talk to the agent to scaffold modules, debug issues, run Drush commands, manage the Docker stack
- **Terminal** — full PTY terminal inside the browser
- **Editor** — Monaco-based code editor with file browser
- **Dev Panel** — one-click Drupal commands (cache rebuild, status, module install, DB export/import, logs, analysis)
- **Flows** — automated multi-step workflows triggered manually or on a schedule, with run history and chat/plan output
- **Plans** — durable, executable strategy documents created from chat or flows, with step-by-step execution and validation
- **Marketplace** — browse and install skills from any compatible skill catalog; works with any catalog that follows the open format
- **MCP support** — connect external tools (GitHub, Jira, etc.) via the Model Context Protocol

The AI agent knows Drupal: it reads SKILL.md files for 15+ Drupal-specific operations and executes them step by step, including orchestrating Docker containers for the PHP-FPM + nginx + database dev stack.

## Architecture

```
Browser
  └── React 18 frontend (Vite + Tailwind + Zustand + Monaco + xterm.js)
        └── PiClaw backend (Bun — chat engine, SSE, WebSocket PTY, keychain)
              └── Docker host socket (sibling containers)
                    ├── PHP-FPM 8.3 + nginx (Drupal execution)
                    └── MariaDB / PostgreSQL / SQLite
```

- **Frontend** (`frontend/`) — custom React app served as static files by PiClaw
- **Backend** (`backend/config/`) — system prompt + dev panel config overlaid on PiClaw
- **Skills** (`skills/`) — 15 Drupal-specific agent skills (SKILL.md format)
- **Workspace** (`workspace/`) — mounted as `/workspace` inside the container; Drupal project lives at `/workspace/drupal`
- **Config** (`config/`) — PiClaw agent config, templates, assets (mounted as `/config`)

## Requirements

- Docker + Docker Compose
- ~4 GB disk (base image + PHP extensions + Drupal project)
- An LLM provider API key or OAuth access (GitHub Copilot, Anthropic, OpenAI, etc.)

## Installation

### 1. Clone

```bash
git clone https://github.com/PauloCarv/drupalclaw-project.git
cd drupalclaw-project
```

### 2. Start

```bash
cd docker
docker compose up -d
```

The image is pulled automatically from `ghcr.io/paulocarv/drupalclaw-project:latest` — no build step required.

> **No registry access?** If you can't reach GHCR (restricted network, air-gapped machine), build locally instead:
> ```bash
> cd docker
> DOCKER_BUILDKIT=0 docker compose build
> docker compose up -d
> ```
> `DOCKER_BUILDKIT=0` is required — the Dockerfile uses the classic builder. The local build takes precedence over the registry image once built.

### 3. Open in browser

```
http://localhost:8090
```

On first launch you'll be guided through the provider setup (OOBE): pick your LLM provider and authenticate via OAuth or API key.

### 4. Create your Drupal project

Once the workspace is open, use the chat:

```
drupal-serve
```

This starts the Docker stack (PHP-FPM + nginx + database). Then:

```
drupal-init
```

The agent will ask whether to create a new project via Composer or clone an existing Git repository, and whether to import a database dump or files archive.

## Configuration

### LLM provider

Configured via the OOBE wizard on first launch, or via `/login` in the chat at any time.

### Docker stack port

The UI runs on port `8090` by default. To change it, edit `docker/docker-compose.yml`:

```yaml
ports:
  - "8090:8090"
```

### Database

When running `drupal-serve`, the agent asks which database to use:
- **MariaDB** (recommended, MySQL-compatible)
- **PostgreSQL**
- **SQLite** (no extra container, file-based)

### MCP servers

MCP servers can be configured via chat (the agent writes `/workspace/.pi/mcp.json`) or directly by editing that file. After saving, send `/restart` in the chat to activate.

Example to add the GitHub MCP server:
```
Add a GitHub MCP server with my token ghp_...
```

## Development

To rebuild only the frontend after changes:

```bash
cd frontend
npm install
npm run build
docker cp dist/. docker-drupalclaw-1:/usr/local/lib/bun/install/global/node_modules/piclaw/runtime/web/static/drupalclaw/
```

To run the frontend dev server with hot reload (proxies API to the container):

```bash
cd frontend
npm run dev
# open http://localhost:5173
```

## Interaction modes

DrupalClaw has two interaction modes, switchable via the top bar:

| Mode | Description |
|---|---|
| **Learning** | After each non-trivial operation, the agent appends a `💡 How to replicate manually:` block with the equivalent shell commands and offers to go deeper. Useful when you want to understand what's happening under the hood. |
| **Expert** | Responses are concise — no didactic blocks, no explanations unless asked. Optimised for speed and reduced noise. |

The mode is persisted in `/workspace/.piclaw/user-prefs.json` and respected by all Drupal skills.

## Flows

Flows are multi-step automations that the agent executes sequentially. Each flow can contain:
- **Skill steps** — invoke any Drupal skill (`/skill:drupal-cr`, etc.)
- **Message steps** — send an instruction to the agent
- **MCP steps** — interact with a connected MCP server (GitHub, Jira, etc.)

Flows can be triggered **manually** or on a **schedule** (interval or cron expression). Run history is available in the Flows tab, with options to analyse output in chat or create a Plan from the result.

Parameters (`{{param}}`) can be defined on a flow and filled in at run time.

## Plans

Plans are Markdown files stored at `.piclaw/plans/<id>.md` with YAML frontmatter. They represent a strategy document with executable steps and verification criteria.

### Creating a plan

- **From chat** — use Plan Mode (the `Plan` toggle in the chat input) to ask the agent to propose a plan before executing. The agent produces a `[PLAN: title]...[/PLAN]` block with a "Save plan" button.
- **Manually** — click `+` in the Plans tab.
- **From a flow** — click "Create plan" in the flow run history to send the output to the agent for analysis.

### Plan lifecycle

```
draft → (Execute) → running → completed / failed → (Validate) → completed / failed
```

| Status | Meaning |
|---|---|
| `draft` | Created, not yet executed |
| `running` | Execution or validation in progress |
| `completed` | All steps and/or verification checks passed |
| `failed` | One or more steps failed |

### Executing a plan

Click **Execute** in the Plans tab. The agent runs each step in order, marking checkboxes (`- [ ]` → `- [x]`) as it goes. Progress is visible live in the Plans tab. When finished, the view switches automatically to Chat with the agent's final report.

### Validating a plan

Click **Validate** (available after execution). The agent runs the `## Verification` checks and updates their checkboxes. Sets status to `completed` if all pass, `failed` otherwise.

### Plan file format

```markdown
---
id: install-admin-toolbar
title: "Install Admin Toolbar"
status: draft
source: chat
created: 2026-05-26T10:00:00Z
updated: 2026-05-26T10:00:00Z
runs: []
---

## Context

Why this plan exists and what it achieves.

## Steps

- [ ] composer require drupal/admin_toolbar
- [ ] drush en admin_toolbar admin_toolbar_tools -y
- [ ] drush cr

## Verification

- [ ] Module appears in drush pm:list --status=enabled
- [ ] Admin toolbar visible in /admin
```

Plans are plain Markdown and can be read and edited directly in any text editor or via the built-in Monaco editor in the Plans tab.

## Drupal skills

| Command | Description |
|---|---|
| `drupal-serve` | Start Docker stack (PHP-FPM + nginx + DB) |
| `drupal-stack [action]` | Stack lifecycle: start / stop / restart / destroy |
| `drupal-init` | Create or clone a Drupal project |
| `drupal-cr` | Cache rebuild (drush cr) |
| `drupal-status` | Full Drupal status report |
| `drupal-module [name]` | Scaffold a custom module |
| `drupal-contrib [module]` | Prepare a custom module for drupal.org and guide its publication |
| `drupal-theme [name]` | Create a custom theme from the core Starterkit |
| `drupal-install [module]` | Install a contrib module via Composer + Drush |
| `drupal-analyze` | PHPStan + PHPCS analysis |
| `drupal-fix` | Auto-fix code style (PHPCBF) |
| `drupal-db-export` | Export database to SQL dump |
| `drupal-db-import [file]` | Import SQL dump |
| `drupal-db-query [sql]` | Run SQL query via Drush |
| `drupal-logs` | Recent watchdog + container logs |
| `drupal-debug` | Full diagnostic report |
| `drupal-perf` | Performance analysis |
| `drupal-index` | **Code intelligence index** — see below |

### Code intelligence: drupal-index

`drupal-index` builds a knowledge graph of your Drupal codebase using [GitNexus](https://github.com/abhigyanpatwari/GitNexus) and registers it as an MCP server. Once active, the agent can answer architecture and dependency questions with a single query instead of exploring files one by one.

```
drupal-index
```

What it indexes: classes, functions, hooks, and the relationships between them (call graphs, dependencies, blast radius of a change). The index is scoped to `/workspace/drupal` — it never touches the workspace root or config directories.

After indexing, run `/restart` in chat to activate the GitNexus MCP. You can then ask questions like:

- *"Which modules call the `node_access` hook?"*
- *"What is the blast radius of changing `MyService`?"*
- *"Show me the call graph for `FaqController::item`."*

On the first run, indexing a full Drupal project takes 5–10 minutes. Subsequent runs update only what changed. Use `drupal-index --force` to rebuild from scratch after a major refactor.

## Marketplace

The Marketplace tab lets you browse and install skills from external catalogs without leaving the workspace. DrupalClaw is catalog-agnostic: any source that exposes skills in the open `drupalclaw-marketplace.json` format is supported.

### Installing a skill

1. Open the **Marketplace** tab
2. Add a catalog URL
3. Browse or search the available skills
4. Click **Install** next to a skill
5. Send `/restart` in chat to reload the agent with the new skill

Installed skills appear in the Skills panel and in the chat autocomplete, alongside built-in ones.

### Catalog format

Any catalog can be pointed at via URL. See the [Wiki](https://github.com/PauloCarv/drupalclaw-project/wiki) for the `drupalclaw-marketplace.json` format specification.

## Updating

DrupalClaw uses [semantic versioning](https://semver.org). Docker images are published to GHCR with version tags (`v1.0.0`, `v1.0`) and `:latest`.

**Your data is safe.** The Drupal project, chat history, flows, plans, and provider credentials all live in Docker volumes — they are never touched by an image update.

To update to the latest version, pull the repository first (the compose file can change between releases), then the image:

```bash
git pull
cd docker
docker compose pull
docker compose up -d
```

> **Upgrading to 1.6.0 or later from an earlier version:** provider credentials and agent state now live in the `drupalclaw_agent` Docker volume instead of `config/.pi/agent`. On the first start, DrupalClaw copies your existing login and sessions into the volume once, so you do not need to log in again. The old folder is left untouched.

To pin to a specific version, edit `docker-compose.yml`:

```yaml
image: ghcr.io/paulocarv/drupalclaw-project:1.0.0
```

The app shows the installed version and checks for updates automatically (Settings → Version). A badge appears in the top bar when a new release is available.

## License

MIT, see [LICENSE](LICENSE). DrupalClaw runs on [PiClaw](https://github.com/rcarmo/piclaw); files taken from PiClaw keep its MIT license, Copyright (c) 2026 Rui Carmo.
