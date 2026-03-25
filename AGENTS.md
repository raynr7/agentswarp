# AGENTS.md — AgentSwarp

Guidance for AI coding agents working in this repository.

---

## Repository Overview

AgentSwarp is a self-hosted, no-code AI agent platform built with Bun, Hono, SvelteKit, and SQLite. It is designed to run on low RAM (512 MB minimum).

```
agentswarp/
├── src/main.ts              Entry point (Hono server, SQLite setup)
├── apps/
│   ├── web/                 SvelteKit frontend (port 3000)
│   └── server/              Bun + Hono API server (port 3001)
├── packages/
│   ├── core/                Agent runner, LLM abstraction, memory, scheduler
│   └── tools/               Built-in tool implementations (14 tools)
├── docs/                    Architecture and tool reference docs
├── public/                  Static assets served by Hono
├── .devcontainer/           Dev container config
└── .github/                 CI, PR template, issue templates
```

---

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Runtime    | Bun 1.0+                            |
| Backend    | Hono (HTTP + WebSocket)             |
| Frontend   | SvelteKit                           |
| Database   | SQLite via `better-sqlite3`         |
| Language   | TypeScript (strict, no `any`)       |
| Container  | Docker / Docker Compose             |

---

## Development Commands

```bash
bun install          # Install dependencies
bun dev              # Start dev server with file watching (port 3000)
bun start            # Start production server
bun build            # Build to ./dist
bun test             # Run tests
bun lint             # ESLint
bun format           # Prettier
```

---

## Code Conventions

- **TypeScript everywhere** — no `any` unless unavoidable; document why if used.
- **Prettier + ESLint** — run `bun format` and `bun lint` before committing.
- **Small, named functions** — prefer composition over inheritance.
- **Comments explain why**, not what.
- **No placeholders or TODOs** in committed code — implement fully or open an issue.
- SQLite access goes through `packages/core/` — do not add raw DB calls in route handlers.
- New tools belong in `packages/tools/src/` and must be registered in `packages/core/src/tool-registry.ts`.
- New API routes belong in `apps/server/` (not `src/main.ts`, which is the minimal entry point).

---

## Architecture Constraints

- **Memory budget**: keep the runtime footprint under 512 MB. Avoid loading large assets or models into process memory.
- **Step limit**: agent runs are capped at 15 steps to prevent infinite loops. Do not raise this without a corresponding safety review.
- **Code execution sandbox**: `execute_code` tool runs in a sandboxed context — do not widen its permissions.
- **WAL mode**: SQLite is opened with `journal_mode = WAL`. Maintain this for concurrent read performance.

---

## Environment Variables

Copy `.env.example` to `.env` before running locally. Key variables:

| Variable              | Purpose                                      |
|-----------------------|----------------------------------------------|
| `PORT`                | Server port (default `3000`)                 |
| `SECRET_KEY`          | Session/auth secret — change before deploy   |
| `DATABASE_URL`        | SQLite file path                             |
| `DEFAULT_LLM_PROVIDER`| `ollama` (default), `openai`, `groq`, etc.   |
| `DEFAULT_MODEL`       | Model name for the default provider          |
| `OLLAMA_BASE_URL`     | Ollama endpoint (default `localhost:11434`)  |

Never commit `.env` or any file containing real secrets.

---

## Adding a New Tool

1. Create `packages/tools/src/<tool-name>.ts` implementing the `Tool` interface from `packages/core/src/types.ts`.
2. Export it from `packages/tools/src/index.ts`.
3. Register it in `packages/core/src/tool-registry.ts`.
4. Add the required env vars to `.env.example` with empty values.
5. Document the tool in `docs/tools.md`.
6. Add a test in `packages/tools/src/__tests__/`.

---

## Pull Request Checklist

Before opening a PR, verify:

- [ ] `bun test` passes
- [ ] `bun lint` passes with no errors
- [ ] `bun format` applied
- [ ] No `any` types introduced without justification
- [ ] `.env.example` updated if new env vars were added
- [ ] `docs/` updated if behaviour or architecture changed
- [ ] Tested under constrained memory if the change touches the agent runner or tools

---

## CI

GitHub Actions runs on every push and PR:

- `bun install && bun test && bun run build` — must pass on all PRs.
- Docker image build runs on `main` only.

Do not merge if CI is red.

---

## File Ownership

| Area                        | Primary location                        |
|-----------------------------|-----------------------------------------|
| Agent execution logic       | `packages/core/src/agent-runner.ts`     |
| LLM provider abstraction    | `packages/core/src/llm-client.ts`       |
| Memory (KV + vector)        | `packages/core/src/memory.ts`, `vector-store.ts` |
| Tool implementations        | `packages/tools/src/`                  |
| Frontend UI                 | `apps/web/src/`                         |
| API routes                  | `apps/server/`                          |
| Static entry point          | `src/main.ts`                           |
