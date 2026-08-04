# Development Rules

This workspace (`thehegeo-plane`) wraps two independent git submodules — `plane-mcp-server/` and `plane-workspace/` — plus workspace-level tooling to point either one at the VPS or at a local stack. Read this before making changes.

## Submodule workflow

- `plane-mcp-server` and `plane-workspace` are git submodules with their own remotes (`fukemy/plane-mcp-server`, `fukemy/plane-workspace`). Commits inside them are made **from within the submodule directory** and pushed to their own remote — they are separate repos, not part of this workspace's history.
- After committing inside a submodule, come back to the workspace root and commit the updated submodule pointer (`git add plane-mcp-server && git commit -m "chore: bump plane-mcp-server submodule"`) so the workspace tracks the new commit.
- Never run `git submodule update --remote` casually — it silently moves the pointer to the submodule's latest `HEAD`, which may not be the commit you intended. Prefer `cd <submodule> && git checkout <sha>` then commit the pointer bump explicitly.
- `plane-mcp-server`'s own `CLAUDE.md` documents a **two-repo sync requirement** (company org repo + `fukemy` personal repo, kept in sync via cherry-pick, never `--ff-only`, never `--force`). That rule lives in and applies to the submodule itself — read it before pushing there.

## Git workflow

- Prefer `git rebase` over merge commits when bringing a feature branch up to date with `main`, to keep history linear. Never rebase a branch that's already been pushed and reviewed without warning collaborators.
- Never `git push --force` to `main` in either the workspace repo or a submodule. If a force-push is genuinely needed, confirm with the user first.
- Commit messages: imperative mood, explain *why* not *what* (the diff already shows what changed).
- Never commit `.env`, `.env.local`, or any file containing the VPS password, Plane API keys, or LiteLLM keys. `.env.example` (committed) documents the shape; `.env` (gitignored) holds real values.

## plane-mcp-server (Python / FastMCP / pydantic / uv)

- Dependency and venv management is via `uv` (see `mise.toml`: `uv = "0.9.18"`). Use `uv run <cmd>`, not a manually activated venv.
- Formatting/linting: `ruff format plane_mcp/` and `ruff check plane_mcp/` — line length 120, rules `E, F, I, UP, B`.
- Tool modules follow one pattern: `register_*_tools(mcp: FastMCP)` registers `@mcp.tool()` functions that call `get_plane_client_context()` for the authenticated client + workspace slug, then return a pydantic model from `plane-sdk`. Match this exactly for new tools — don't introduce a different registration style.
- Constraint from the submodule's own `CLAUDE.md`: only edit `plane_mcp/`, never touch `plane-sdk` itself; verify behavior against a real Plane CE instance with `uv run python` before writing a new tool; one tool = one clear user intent; core tools should return `web_url` where applicable.
- Tests are pytest, `tests/test_*.py`. Integration tests need `.env.test.local` with real credentials — never commit that file.

## plane-workspace (Plane fork — Django API + React/TS frontends)

- Package manager is `pnpm` (workspace via `pnpm-workspace.yaml` + `turbo.json`). Don't use `npm`/`yarn` here.
- `apps/api` (Django) tests run in an isolated Docker Compose stack (`docker-compose-test.yml`), not directly on host — see `apps/api/tests/RUNNING_TESTS.md` and `TESTING_GUIDE.md`.
- Frontend checks: `pnpm check` (format + lint + types), `pnpm check:lint` (OxLint), `pnpm check:types`. Auto-fix with `pnpm fix`.
- TypeScript: strict mode, all files typed. Naming: camelCase for variables/functions, PascalCase for components/types. State goes in MobX stores under `packages/shared-state`.
- This is a customized fork for **Plane Community self-host** (`plane.thehegeo.com`, workspace `so-khcn-hanoi`) — don't assume upstream Plane Cloud behavior/config applies.

## Architecture: local vs VPS pointing

The VPS (`103.252.74.63`, see `.env.example`) runs a full copy of this stack (Plane CE, plane-mcp, Element/Synapse, openclaw agents, LiteLLM/Qwen backend). Decide where to point services based on what you're changing:

- **Only changing `plane-mcp-server`**: point `PLANE_BASE_URL` at the VPS-hosted Plane (`http://103.252.74.63:3331`) and run the MCP server locally/in its own container. No need to run Plane itself locally.
- **Changing `plane-workspace`** (API/schema/frontend): run Plane's own `docker-compose.yml` locally (`docker compose up`) so you're not mutating the shared VPS instance, and point plane-mcp-server at `http://localhost:3331` instead while testing the two together.
- Never point a local development MCP server at the VPS's Plane instance while also making destructive/test data changes — the VPS instance (`so-khcn-hanoi` workspace) is a shared environment, not a sandbox.

## Subagents available in this workspace

Use these instead of doing the work inline when they match:
- `write-test` — add test coverage in either submodule, matching existing conventions.
- `run-test` — run the appropriate test suite and report pass/fail without fixing anything.
- `debug` — root-cause and fix a specific failing test or reported bug.
- `check-log-on-vps` — SSH to the VPS to inspect container status/logs, openclaw state, or LLM backend health (read-only).

## General

- Don't add abstractions, config flags, or defensive error handling for cases that can't happen — match the existing codebase's level of directness.
- Both submodules already have their own `CLAUDE.md`/`AGENTS.md` (`plane-mcp-server/CLAUDE.md`, `plane-workspace/AGENTS.md`) — read those for stack-specific detail this file doesn't repeat.
