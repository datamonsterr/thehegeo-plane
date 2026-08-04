# CLAUDE.md

Guidance for Claude Code when working in this repository (`thehegeo-plane`).

## What this is

A workspace that wraps two independently-versioned git submodules and the tooling to develop them against either a shared VPS environment or fully local stacks:

- **`plane-mcp-server/`** — Python/FastMCP Model Context Protocol server exposing Plane's project management API as MCP tools (`fastmcp`, `pydantic`, `uv`). Remote: `git@github.com:fukemy/plane-mcp-server.git`.
- **`plane-workspace/`** — A customized fork of Plane (project management tool) for self-hosted Community Edition, targeting `plane.thehegeo.com` / workspace `so-khcn-hanoi`. Django API + React/TypeScript frontends (`web`, `admin`, `space`), managed with `pnpm`/`turbo`. Remote: `git@github.com:fukemy/plane-workspace.git`.

Both submodule remotes use SSH consistently (see `.gitmodules`).

The broader system this belongs to: **Element (Matrix client) — Synapse (Matrix homeserver) — GeoAgent/openclaw (AI agent runtime) — plane-mcp-server**. openclaw agents run on the VPS, each with its own Matrix bot identity, and use `plane-mcp-server` as an MCP tool server to interact with Plane on the user's behalf, backed by a self-hosted Qwen model via a LiteLLM-compatible endpoint.

## File structure

```
thehegeo-plane/
├── .claude/
│   ├── agents/            # write-test, run-test, debug, check-log-on-vps
│   ├── rules/development.md
│   └── settings.json      # enables superpowers plugin, project env
├── .env.example           # copy to .env, fill in VPS/Plane/LiteLLM credentials
├── .env                    # gitignored — real credentials live here only
├── .specify/               # spec-kit (speckit) — constitution, templates, workflows
├── mise.toml              # workspace-wide + per-submodule tasks
├── plane-mcp-server/       # git submodule
└── plane-workspace/        # git submodule
```

Each submodule has its own `CLAUDE.md`/`AGENTS.md` with stack-specific detail:
- `plane-mcp-server/CLAUDE.md` — MCP server architecture, tool pattern, env vars. Also documents that submodule's own two-repo (company org + personal fork) sync requirement — read it before pushing inside that submodule.
- `plane-workspace/AGENTS.md` — Plane fork commands, code style, backend test workflow.

## What's on the VPS

Host `103.252.74.63` (hostname `ecs-vedax-01`), root access. Credentials in `.env` as `VPS_HOST`/`VPS_USER`/`VPS_PASSWORD` — see `.env.example`. Never hardcode these in tracked files; use the `check-log-on-vps` subagent or load `.env` into the shell.

Running there:
- **Plane CE** (`community-*` containers): web, admin, space, api, worker, beat-worker, migrator, live, plane-db (Postgres), plane-redis (Valkey), plane-mq (RabbitMQ), plane-minio, kpi-engine, proxy (Caddy). Proxy exposes port `3331` for the API/frontend.
- **plane-mcp** container, port `8211`, pointed at the VPS's own Plane instance (`PLANE_BASE_URL=http://103.252.74.63:3331`).
- **Element/Synapse (Matrix)**: `matrix-synapse` (port `8008`), `matrix-postgres`. (`matrix-mas`, `synapse-admin` exist but may be stopped — verify current state, don't assume.)
- **openclaw (GeoAgent) agents**: binary `/usr/bin/openclaw`, one config per user under `/root/openclaw/<user>/openclaw.json`. Each agent config wires a local gateway, the LiteLLM model provider, a Matrix bot identity, and an MCP client pointed at the local `plane-mcp` server.
- **LiteLLM/Qwen backend**: OpenAI-compatible endpoint at `http://27.118.26.52:8000/v1` (a separate host from the VPS itself, reachable over its network), serving `qwen3.6-35b-a3b` via vLLM.

Many other unrelated projects/containers also run on this box (taxai, hanoiwork, librebooking, etc.) — don't touch them.

## How to access and get keys

- SSH: `ssh root@$VPS_HOST` with password auth (`$VPS_PASSWORD`), no key configured. From scripts, use `paramiko` (see `check-log-on-vps` agent for the exact pattern) rather than shelling out to interactive `ssh`.
- Plane API key: generate from the Plane instance's workspace settings (`so-khcn-hanoi`) UI, or read the existing key from `plane-mcp-server/.env` / `plane_mcp/env.bak.*` on the VPS (via SSH) if reusing an existing one — never commit it, only store in local `.env`.
- LiteLLM/Qwen backend requires no auth beyond `sk-local` (see openclaw configs on the VPS) — it's an internal-network endpoint, not exposed publicly.

## mise environment setup

Root `mise.toml` declares `uv 0.9.18` + `node 22.18.0` and loads `.env` automatically (`env._.file = ".env"`). Run `mise trust` once after cloning (required since this repo isn't yet a mise-trusted path by default), then:

```bash
mise tasks              # list all available tasks
mise run mcp:install    # uv pip install -e '.[dev]' in plane-mcp-server
mise run mcp:test       # pytest in plane-mcp-server
mise run mcp:lint       # ruff check
mise run mcp:up/down    # docker compose for plane-mcp only

mise run web:install    # pnpm install in plane-workspace
mise run web:setup      # generate plane-workspace .env files (run once)
mise run web:dev        # pnpm dev (web:3000, admin:3001)
mise run web:lint       # pnpm check (format+lint+types)
mise run web:test-api   # Django/pytest suite in isolated docker-compose-test stack
mise run web:up/down    # full local Plane stack via docker compose

mise run test           # mcp:test + web:test-api
mise run lint           # mcp:lint + web:lint
mise run up / down      # everything
```

## Architecture: local vs VPS pointing

- Only working on **plane-mcp-server**: point `PLANE_BASE_URL` at the VPS-hosted Plane (`.env` default) and run/test the MCP server locally. No need to stand up Plane itself.
- Working on **plane-workspace** (schema/API/frontend changes): run Plane's own stack locally (`mise run web:up`) so the shared VPS instance isn't mutated, and point a locally-run plane-mcp-server at `http://localhost:3331` instead while integration-testing the two together.

## Subagents

- `write-test` — adds test coverage in either submodule, matching existing conventions (pytest for plane-mcp-server; Django/pytest for apps/api; Vitest for TS packages).
- `run-test` — runs the appropriate suite, reports pass/fail with concrete failure detail, doesn't fix anything.
- `debug` — root-causes and fixes a specific failing test or reported bug, using check-log-on-vps to pull VPS logs when the failure is only visible there.
- `check-log-on-vps` — read-only SSH inspection of VPS container status/logs, openclaw state, LiteLLM backend health.

See `.claude/rules/development.md` for git/submodule workflow, formatting/lint commands, and the full local-vs-VPS decision rule.

## Spec-driven development (speckit)

This project is initialized with [GitHub spec-kit](https://github.com/github/spec-kit) (`specify` CLI). The project constitution lives at `.specify/memory/constitution.md` (submodule integrity, test-first MCP tools, environment-aware architecture, secret hygiene, simplicity — see that file for the full rationale). Workflow: `/speckit-specify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`, with optional `/speckit-clarify`, `/speckit-analyze`, `/speckit-checklist` in between.

## Plugins

Enabled project-wide via `.claude/settings.json`: `superpowers`, `mattpocock-skills` (TDD, grill-with-docs), `pyright-lsp`, `typescript-lsp`, `github`, `claude-md-management`, `code-simplifier`.

## Skills

Installed via `npx skills` (non-interactive, tracked in `skills-lock.json`) under `.claude/skills/`:
- Git/GitHub: `git-commit`, `git-guardrails-claude-code`, `using-git-worktrees`, `conventional-commit`, `git-flow-branch-creator`.
- Spec-kit: `speckit-constitution`, `speckit-specify`, `speckit-plan`, `speckit-tasks`, `speckit-implement`, `speckit-clarify`, `speckit-analyze`, `speckit-checklist`, `speckit-converge`, `speckit-taskstoissues`.
- plane-mcp-server stack: `fastmcp-client-cli` (discover/call tools on MCP servers), `testing-python` (pytest design, fixtures, mocking, async — from the FastMCP maintainers), `pydantic` (data modeling, constraints, model hierarchies).
- Matrix/Element/Synapse: `matrix-administration` (Synapse admin API — room health, user offboarding, homeserver-admin operations), `matrix-communication` (composing/sending Matrix messages, E2EE-aware).
- plane-workspace database: `postgresql-code-review`, `postgresql-table-design` (schema design, indexing, query review for the Django/Postgres backend).
- Testing best practices: `testing-best-practices` (unit test structure, isolation, assertions, mocking), `integration-testing` (API/database/service-layer integration test patterns), `e2e-testing-patterns` (Playwright/Cypress, flaky-test debugging, selector strategy).
