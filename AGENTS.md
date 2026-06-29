# MCP Atlassian

> **Audience**: LLM-driven engineering agents

---

## Repository map

| Path | Purpose |
| --- | --- |
| `src/mcp_atlassian/` | Library source (Python ≥ 3.10) |
| `  ├─ jira/` | Jira client + 21 mixins (issues, search, SLA, metrics, …) |
| `  ├─ confluence/` | Confluence client + 8 mixins (pages, search, analytics, …) |
| `  ├─ models/` | Pydantic v2 data models (`ApiModel` base) |
| `  ├─ servers/` | FastMCP server instances (`jira_mcp`, `confluence_mcp`) |
| `  ├─ preprocessing/` | Content conversion (ADF/Storage → Markdown) |
| `  └─ utils/` | Shared utilities (auth, logging, SSL, decorators) |
| `tests/` | Pytest suite — unit, integration, real-API validation |
| `scripts/` | OAuth setup and testing scripts |

---

## Architecture

- **Mixin composition**: `JiraFetcher` composes 21 mixins, `ConfluenceFetcher` composes 8. Client inheritance is transitive through mixins.
- **FastMCP servers**: `servers/main.py` → lifespan → dependency injection via `get_jira_fetcher(ctx)` / `get_confluence_fetcher(ctx)`.
- **Tool naming**: `{service}_{action}_{target}` (e.g., `jira_create_issue`, `confluence_get_page`).
- **Config**: Environment-based `from_env()` factory on `JiraConfig` / `ConfluenceConfig` dataclasses.
- **Auth**: Basic (Cloud + Server/DC), PAT (Server/DC), OAuth 2.0 (Cloud + Server/DC) — with multi-tenant header support.
- **Models**: All extend `ApiModel` → `from_api_response()` + `to_simplified_dict()`.

---

## Dev workflow

```bash
uv sync --frozen --all-extras --dev  # install dependencies
pre-commit install                    # setup hooks
pre-commit run --all-files           # Ruff + mypy
uv run pytest -xvs                   # full test suite
uv run pytest tests/unit/ -xvs       # unit tests only
uv run pytest tests/integration/     # integration tests
uv run pytest --cov=src/mcp_atlassian --cov-report=term-missing  # coverage
```

*Tests must pass* and *lint/typing must be clean* before committing.

---

## Rules

1. **Package management**: ONLY use `uv`, NEVER `pip`
2. **Branching**: NEVER work on `main`, always create feature branches
3. **Type safety**: All functions require type hints
4. **Testing**: New features need tests, bug fixes need regression tests
5. **Commits**: Use trailers for attribution, never mention tools/AI
6. **Commit types**: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `ci` — scopes: `jira`, `confluence`, `server`, `auth`, `docker`, `docs`
7. **File hygiene**: Prefer editing existing files over creating new ones

---

## Code conventions

- **Language**: Python ≥ 3.10
- **Line length**: 88 characters maximum
- **Imports**: Absolute imports, sorted by Ruff
- **Naming**: `snake_case` functions, `PascalCase` classes
- **Docstrings**: Google-style for all public APIs
- **Error handling**: Specific exceptions only

---

## Gotchas

- **Cloud vs Server/DC**: API endpoints, field names, and auth methods differ. Always check `is_cloud` before assuming behavior.
- **OAuth 2.0**: Supported on both Cloud and Server/Data Center. PAT is also available for Server/DC. Basic auth (user + API token) works on both Cloud and Server/DC.
- **Read-only mode**: `READ_ONLY_MODE=true` blocks all write tools at server level.
- **Type checking**: pre-commit runs **mypy** (strict mode).
- **Environment**: See `.env.example` for all configuration options (auth, proxy, SLA, filtering).

---

## Quick reference

```bash
# Running the server
uv run mcp-atlassian                 # Start server
uv run mcp-atlassian --oauth-setup   # OAuth wizard
uv run mcp-atlassian -v              # Verbose mode

# Git workflow
git checkout -b feature/description   # New feature
git checkout -b fix/issue-description # Bug fix
git commit --trailer "Reported-by:<name>"      # Attribution
git commit --trailer "Github-Issue:#<number>"  # Issue reference
```
---

## COMPOUND KNOWLEDGE BASE & DEVELOPMENT ENVIRONMENT

**Last Updated**: $(date +%Y-%m-%d)

> Central registry of development knowledge, tools, capabilities, and automation


### 📚 Knowledge Base

**Location**: `~/.config/opencode/compound-knowledge/`


**Structure**:
- `global/` - Project-agnostic knowledge (frameworks, tools, patterns)
- `projects/[name]/` - Project-specific knowledge (domain, architecture)

**Stats**: 7 solutions (7 global, 0 project)

**Quick Search**:
```bash
# Search everything
grep -ri "keywords" ~/.config/opencode/compound-knowledge/

# Global only
grep -ri "keywords" ~/.config/opencode/compound-knowledge/global/

# This project
grep -ri "keywords" ~/.config/opencode/compound-knowledge/projects/$(basename $(pwd))/
```

**Time Savings**: First solve: 30min → Next solve: 3min (90% faster)


### 🔌 MCP Servers

- `atlassian` - local
- `gemini-impl` - local
- `hallucination-detector` - local
- `jama` - local
- `perplexity` - local
- `playwright` - local
- `qwen-impl` - local
- `support-tools` - local

### 🤖 Automation & Hooks

**Orchestrator Behavior** (configured via `~/.config/opencode/oh-my-opencode-slim.json`):
- **Before tasks**: Search compound KB for similar solutions
- **After completion**: Remind to document solution

**Periodic Maintenance** (recommended):
```bash
# Weekly: Regenerate KB index
~/.config/opencode/compound-knowledge/generate-index.sh

# Monthly: Review and consolidate similar solutions
# Quarterly: Extract patterns from repeated solutions
```

**Auto-Documentation Triggers**:
- Tests pass after fixing failure → Document solution
- Error resolved → Document fix
- Performance improved → Document optimization
- Integration working → Document configuration


### 🛠️ Tools & Utilities

**Compound Engineering**:
- `~/.config/opencode/compound-knowledge/new-solution.sh` - Create solution doc
- `~/.config/opencode/compound-knowledge/generate-index.sh` - Regenerate index
- `~/.config/opencode/compound-knowledge/sync-to-agents.sh` - Update AGENTS.md files

**OpenCode Agents** (oh-my-opencode-slim):
- `orchestrator` - Master coordinator (with compound engineering)
- `explorer` - Codebase reconnaissance
- `oracle` - Strategic advisor
- `librarian` - External knowledge (websearch, context7, grep_app MCPs)
- `designer` - UI/UX implementation
- `fixer` - Fast implementation
- `code-simplifier` - Post-work code refinement


### 🎯 Skills

**speckit** (feature specification):
- `speckit.plan` - Implementation planning
- `speckit.specify` - Feature specification
- `speckit.tasks` - Task generation
- `speckit.implement` - Implementation guidance


### 📋 Quick Reference

**Full Index**: `~/.config/opencode/compound-knowledge/INDEX.md`

**Documentation Templates**:
```markdown
---
title: "Problem description"
category: [build-errors|test-failures|runtime-errors|performance-issues|
          database-issues|security-issues|ui-bugs|integration-issues|logic-errors]
date: YYYY-MM-DD
severity: high|medium|low
tags: [tag1, tag2]
time_to_solve: XXmin
---

## Problem Symptom
[What was observed]

## Solution
[How you fixed it]

## Prevention
[How to avoid future]
```

**Decision Tree** (Global vs Project-Specific):
- Framework/tool issue → `global/`
- General pattern → `global/`
- Project domain logic → `projects/[name]/`
- Project architecture → `projects/[name]/`
- When in doubt → `global/`

---

