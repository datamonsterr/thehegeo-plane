<!--
Sync Impact Report
Version change: [TEMPLATE] → 1.0.0
Modified principles: n/a (initial ratification)
Added sections:
  - Core Principles: Submodule Integrity, Test-First for MCP Tools, Environment-Aware
    Architecture, Secret Hygiene, Simplicity and Directness
  - Technology & Workflow Constraints
  - Governance
Removed sections: none
Follow-up TODOs: none
-->

# thehegeo-plane Constitution

## Core Principles

### I. Submodule Integrity

`plane-mcp-server` and `plane-workspace` are independent repositories with their own
remotes and commit histories, vendored into this workspace as git submodules. Commits
to submodule content MUST be made from within the submodule directory and pushed to
that submodule's own remote — never authored as if they were part of the workspace
repository's history. After a submodule commit is pushed, the workspace root MUST
record the new pointer in its own commit (`git add <submodule> && git commit`).
`git submodule update --remote` MUST NOT be run casually, since it silently moves the
pointer to the submodule's current upstream `HEAD`, which may not be the commit
intended; pin explicitly instead (`cd <submodule> && git checkout <sha>`).

Rationale: the two submodules are shared with other consumers outside this workspace.
Blurring the two histories corrupts them for everyone, and an unpinned pointer bump can
silently pull in unreviewed upstream changes.

### II. Test-First for MCP Tools

Every new or changed tool in `plane-mcp-server` MUST have pytest coverage under
`tests/test_*.py` matching the existing test conventions before the change is
considered done. Before writing a new tool, its behavior MUST be verified against a
real Plane CE instance via `uv run python` — mocked-only verification is insufficient
for a tool whose entire purpose is talking to a real Plane API.

Rationale: MCP tools are thin wrappers around a live API surface; behavior drift
between the SDK, the tool wrapper, and the real API is the dominant failure mode, and
only a real round-trip plus a regression test catches it.

### III. Environment-Aware Architecture

Where a change points at runtime (VPS-hosted Plane vs. a local Plane stack) MUST be
decided by what is being changed, not by convenience:
- Changing only `plane-mcp-server`: point `PLANE_BASE_URL` at the VPS-hosted Plane
  (`http://103.252.74.63:3331`) and run the MCP server locally or in its own container.
  Do not stand up a local Plane instance for this case.
- Changing `plane-workspace` (API, schema, or frontend): run Plane's own
  `docker-compose.yml` locally and point `plane-mcp-server` at
  `http://localhost:3331` while testing the two together.
- A local development MCP server MUST NOT be pointed at the VPS's Plane instance while
  making destructive or test-data-generating changes — the VPS `so-khcn-hanoi`
  workspace is a shared environment, not a sandbox.

Rationale: the VPS instance is shared by real users and other agents (openclaw,
Element/Synapse integrations); treating it as disposable test infrastructure breaks
other people's work.

### IV. Secret Hygiene

This is a public GitHub repository. `.env`, `.env.local`, `.env.*.local`,
`.env.test.local`, and any file containing the VPS password, Plane API keys, or
LiteLLM keys MUST NEVER be committed. `.env.example` documents the required shape of
configuration with placeholder values only. Before any commit or push, staged changes
MUST be reviewed for accidental secret inclusion, especially in files whose names do
not obviously suggest they hold credentials.

Rationale: a single leaked commit is not undoable by deleting the file in a later
commit — it remains in history — so prevention at commit time is the only real
control.

### V. Simplicity and Directness

Do not add abstractions, configuration flags, or defensive error handling for cases
that cannot happen. Match the existing codebase's level of directness in both
submodules. In `plane-mcp-server`, one tool MUST correspond to one clear user intent —
do not fold multiple unrelated operations behind a single tool for convenience.

Rationale: both submodules are already-established codebases with their own settled
conventions (documented in their respective `CLAUDE.md`/`AGENTS.md`); introducing a
parallel style inside them raises the cost of every future change for no benefit.

## Technology & Workflow Constraints

- `plane-mcp-server`: dependency/venv management via `uv`; linting/formatting via
  `ruff` (line length 120, rules `E, F, I, UP, B`); tests via `pytest`. Do not
  introduce an alternate Python package manager or test runner.
- `plane-workspace`: package management via `pnpm` (workspace + `turbo`); frontend
  tests via `Vitest`; `apps/api` (Django) tests run inside its isolated Docker Compose
  stack (`docker-compose-test.yml`), never directly on host. Do not use `npm` or
  `yarn`, and do not run Django tests outside the Docker stack.
- Git workflow: prefer `git rebase` over merge commits when bringing a feature branch
  up to date with `main`, to keep history linear. Never rebase a branch that has
  already been pushed and reviewed without warning collaborators first. Never
  `git push --force` to `main` in either the workspace repo or a submodule.
- Commit messages: imperative mood, and explain *why* a change was made, not *what*
  changed — the diff already shows what changed.

## Governance

This constitution supersedes ad-hoc practice for any conflict between the two. Any
amendment to this document MUST also update the relevant `CLAUDE.md`/`AGENTS.md` files
if those files describe the amended behavior, so the two do not drift apart.

Amendment procedure:
1. Propose the change and the reasoning behind it.
2. Update this file, incrementing `CONSTITUTION_VERSION` per semantic versioning:
   MAJOR for backward-incompatible principle removals/redefinitions, MINOR for new
   principles or materially expanded guidance, PATCH for clarifications and wording.
3. Record the change in a Sync Impact Report comment at the top of this file.
4. Update `LAST_AMENDED_DATE`.

Compliance review: significant changes to either submodule's testing, secret-handling,
or environment-pointing behavior should be checked against this constitution before
merge. Complexity added beyond what a principle allows MUST be justified in the
change's description, not silently introduced.

**Version**: 1.0.0 | **Ratified**: 2026-08-04 | **Last Amended**: 2026-08-04
