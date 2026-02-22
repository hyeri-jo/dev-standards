# CLAUDE.md — Engineering Standards

## Workflow

1. `git init` before writing code. Commit after every logical unit. Never go 30 minutes without a commit.
2. Scaffold project structure with empty directories and files before implementing anything.
3. Build one feature at a time. Test it. Commit it. Then start the next feature.
4. After every change: lint, test, fix failures, commit. Do not stack features on untested code.
5. If the spec doesn't cover something, leave a `# TODO:` and move on. Do not invent.

## Project Structure

Scaffold this (or language-appropriate equivalent) before writing implementation code:

```
project-root/
├── src/
│   ├── routes/          # HTTP layer: one file per resource
│   ├── services/        # Business logic (no HTTP, no SQL)
│   ├── queries/         # Data access (no HTTP, no business logic)
│   ├── models/          # Dataclasses, types, schemas
│   ├── utils/           # Shared helpers, constants
│   └── config.py        # Configuration loading, defaults, validation
├── tests/
│   ├── unit/
│   ├── integration/
│   └── conftest.py
├── migrations/
├── .gitignore
├── README.md
├── requirements.txt
└── CLAUDE.md
```

Create a new directory when 3+ files serve the same purpose. Don't nest more than 3 levels deep.

## File & Function Limits

| Metric | Limit |
|--------|-------|
| Lines per file | **300 max** |
| Lines per function | **50 max** |
| Lines per route handler | **20 max** |
| Functions per file | **15 max** |
| Parameters per function | **5 max** |
| Nesting depth | **4 levels max** |

When approaching 250 lines, plan the split. Do not write a large file and "refactor later."

## Architecture Layers

```
Routes (HTTP parsing) → Services (business logic) → Queries (data access)
```

Do not skip layers. Do not reverse dependencies.
- Routes → Services → Queries. Never the reverse.
- `utils` imports nothing project-specific. Everything may import `utils`.
- One router per resource: `routes/runs.py`, `routes/agents.py`. Not one file with all routes.
- Route handlers parse input, call a service, return output. No business logic, no direct DB access.

## Code Style

- Type hints on all function signatures including return types.
- One-line docstrings on public functions: what it does, not how.
- Functions over classes. Classes only for shared interfaces and dataclasses.
- Dataclasses or Pydantic models for structured data. Not dicts.
- No global mutable state. Pass config and connections explicitly.
- No commented-out code. Delete it. Git has history.
- Catch specific exceptions. Never bare `except:` or `except Exception`.
- Log errors with context: `logger.error(f"Failed to register agent {agent_id}: {e}")`.
- Use `logging`, not `print`. One logger per module: `logger = logging.getLogger(__name__)`.
- Constants that vary between deployments belong in config, not source code.

### Naming

- Functions: `verb_noun` — `get_agent`, `validate_token`, `create_run`.
- Constants: `UPPER_SNAKE_CASE` — `MAX_RETRIES`, `DEFAULT_PORT`.
- Booleans: `is_active`, `has_permission`, `should_retry`. Not `flag`, `check`, `status`.
- Variables: descriptive. `agent_count` not `n`. `token_expiry` not `te`.

## Database

- Parameterized queries only. Never interpolate values into SQL strings.
- Numbered migration files: `001_initial.sql`, `002_add_index.sql`. Track applied migrations in a `schema_version` table.
- Migrations are idempotent. Check preconditions before altering schema.
- Every migration has a `-- DOWN` section for rollback.
- Never modify a committed migration. Create a new one.
- All timestamps stored as ISO 8601 UTC strings.
- Wrap multi-statement writes in explicit transactions.

## Testing

Shape over coverage. Every component needs:
- **Routes:** one happy-path test, one malformed-input test (→ 400), one not-found test (→ 404).
- **Services:** core logic paths, edge cases, expected error raises.
- **Migrations:** apply-once test, apply-twice-idempotent test, rollback test.
- **Integration boundaries:** contract test for outgoing request shape, contract test for incoming payload parsing, idempotency test, error-handling test for each status code in spec.
- **Config:** default-works test, file-overrides-default test, env-overrides-file test.

Tests use in-memory databases, mock external HTTP calls, and never depend on execution order. Each test tests ONE thing. Name it: `test_expired_token_returns_401`, not `test_auth`.

## Config

Precedence: `CLI flag > env var > config file > built-in default`. Every value has a built-in default. Log effective config with sources at startup.

## HTTP Discipline

- Construct all URLs from config at runtime. Never hardcode host, port, or path.
- Explicit `timeout=` on every outgoing HTTP call (30s default, 10s for health checks).
- Handle every error code the other service can return. No catch-all error handlers.
- Log outgoing URL + method + response status on all cross-service calls.
- Idempotency keys on all POST requests that create resources.

## Do Not Build

Unless the spec explicitly requires it: auth, websockets, task queues, caching, ORMs, GraphQL, gRPC, Docker configs, CI/CD pipelines, API doc generators, monitoring beyond spec, admin panels beyond spec.

If you think the project needs something not in the spec, leave a `# TODO: consider X for Y reason` and move on.

## Anti-Patterns

| Name | Symptom | Fix |
|------|---------|-----|
| **Monolith** | All code in 1–3 files | Split into layers from the start |
| **Big Bang** | Implement everything then test | One feature at a time, tested before moving on |
| **No Git** | No commits until "done" | Commit every logical unit, every 30 min max |
| **God Function** | 80+ line handler mixing concerns | Delegate to services, max 20 lines per handler |
| **Copy-Paste Config** | Hardcoded `localhost:9000` everywhere | Read from config at runtime |
| **Invented Feature** | Building things the spec didn't ask for | `TODO` comment and move on |
| **Test Afterthought** | "I'll add tests later" | Tests written alongside implementation |
| **Dict Soup** | Passing raw dicts between layers | Dataclasses/Pydantic models for all structured data |
| **Bare Except** | `except Exception: pass` | Catch specific exceptions, log with context |
| **SQL in Routes** | DB queries inside HTTP handlers | Route → Service → Query, no skipping |

## Review Checklist

- [ ] Git repo with granular commits
- [ ] Project has directory structure with separated layers
- [ ] No file over 300 lines
- [ ] No function over 50 lines
- [ ] No route handler over 20 lines
- [ ] Routes contain no SQL or business logic
- [ ] All SQL parameterized, multi-statement writes in transactions
- [ ] All HTTP calls have `timeout=`
- [ ] All URLs from config, no hardcoded hosts/ports
- [ ] All new code has type hints and docstrings
- [ ] Tests exist and pass for all new/changed behavior
- [ ] All migrations idempotent with rollback
- [ ] All config values have defaults; effective config logged at startup
- [ ] No forbidden libraries or unspecified features built
- [ ] No commented-out code
