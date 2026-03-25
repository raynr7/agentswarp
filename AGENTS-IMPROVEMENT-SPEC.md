# AGENTS.md Improvement Spec

This document records the audit findings and the concrete changes made or required to bring agent guidance up to a useful standard.

---

## Audit Summary

### What exists

| Artifact | Location | Quality |
|----------|----------|---------|
| `AGENTS.md` | — | **Missing** (created in this session) |
| Agent skill files (`.ona/skills/`, `.cursor/rules/`) | — | **Missing** |
| `CONTRIBUTING.md` | `/CONTRIBUTING.md` | Good baseline; lacks agent-specific detail |
| `README.md` | `/README.md` | Good user-facing overview; not agent-oriented |
| `swarm-core.md` | `/swarm-core.md` | Phase 2 code reference dump; not structured guidance |
| `docs/` | `/docs/` | Two useful docs (`how-it-works.md`, `tools.md`); no index |
| `.devcontainer/devcontainer.json` | `/.devcontainer/` | Uses heavy universal image; no Bun feature pinned |
| `.gitignore` | `/.gitignore` | Only contains `.vercel` — critically incomplete |
| CI (`ci.yml`) | `.github/workflows/` | Functional but no lint step |
| PR template | `.github/PULL_REQUEST_TEMPLATE.md` | Good |

---

## What Is Good

- **CONTRIBUTING.md** covers setup, code style, PR process, and community links clearly.
- **PR template** is well-structured with a type-of-change checklist and a 512 MB RAM reminder.
- **Issue templates** (bug + feature) are thorough and include environment fields.
- **docs/how-it-works.md** explains the ReAct loop with a clear ASCII diagram.
- **docs/tools.md** lists all 14 tools with required env vars — useful for agents adding integrations.
- **CI** runs install + test + build on every push/PR, and builds Docker on `main`.
- **`.env.example`** documents all env vars with comments.

---

## What Is Missing

### 1. `AGENTS.md` — created in this session
No file existed to orient AI coding agents. Created at `/AGENTS.md` covering:
- Repo structure map
- Tech stack table
- Dev commands
- Code conventions
- Architecture constraints (memory budget, step limit, sandbox)
- Step-by-step guide for adding a new tool
- PR checklist
- CI expectations
- File ownership table

### 2. `.gitignore` is nearly empty
Only `.vercel` is listed. The repo uses Bun, Node, TypeScript, and Docker. Without proper ignore rules, `node_modules/`, `dist/`, `.env`, `*.db`, and build artifacts will be committed accidentally.

**Required additions:**
```
# Dependencies
node_modules/

# Build output
dist/
.next/
.svelte-kit/

# Environment
.env
.env.local
.env.*.local

# Database files
*.db
*.db-shm
*.db-wal
data/

# Logs
*.log
npm-debug.log*
bun-debug.log*

# OS
.DS_Store
Thumbs.db

# Editor
.vscode/
.idea/
*.swp
*.swo
```

### 3. No lint step in CI
`ci.yml` runs `bun test` and `bun build` but not `bun lint`. Code style violations pass CI undetected.

**Required change** — add to the `test` job in `.github/workflows/ci.yml`:
```yaml
- run: bun lint
- run: bun format --check
```

### 4. Dev container uses a 10 GB universal image with no Bun feature
`devcontainer.json` uses `mcr.microsoft.com/devcontainers/universal:4.0.1-noble`. This is slow to pull and does not pin Bun. A Bun-specific or Node image with the Bun devcontainer feature is faster and more reproducible.

**Recommended change:**
```json
{
  "name": "AgentSwarp",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:22",
  "features": {
    "ghcr.io/devcontainers/features/bun:1": { "version": "1" }
  },
  "postCreateCommand": "bun install",
  "forwardPorts": [3000, 3001]
}
```

### 5. `swarm-core.md` is a raw code dump, not structured guidance
The file contains 26 source files pasted inline. It is not useful as documentation and will confuse agents that read it as authoritative. It should either be deleted or replaced with a structured Phase 2 migration guide.

### 6. No `docs/` index
`docs/` has two good files but no index or README. Agents and contributors cannot discover what is documented.

**Required:** add `docs/README.md` listing available docs and their purpose.

### 7. `src/main.ts` diverges from the documented architecture
README and `AGENTS.md` describe `apps/server/` as the API layer, but `src/main.ts` contains live route handlers and direct SQLite calls. This creates two competing entry points. The minimal `src/main.ts` should either be removed or reduced to a thin bootstrap that delegates to `apps/server/`.

---

## What Is Wrong

### Critical: `.gitignore` is dangerously incomplete
`node_modules/`, `.env`, `*.db`, and `dist/` are not ignored. Any `git add .` will stage secrets and large dependency trees. This must be fixed before any new contributor runs `bun install`.

### Inconsistency: `package.json` version vs roadmap
`package.json` declares `"version": "2.0.0"` but the README roadmap shows v0.2 as "In progress" and v1.0 as "Planned". The version field should match the public release state.

### Inconsistency: `DATABASE_URL` vs hardcoded path
`.env.example` sets `DATABASE_URL=./data/agentswarm.db` but `src/main.ts` opens `new Database("agentswarp.db")` ignoring the env var. The env var is documented but not respected.

---

## Improvement Priority

| Priority | Item | Effort |
|----------|------|--------|
| P0 | Fix `.gitignore` | 5 min |
| P0 | Respect `DATABASE_URL` in `src/main.ts` | 10 min |
| P1 | Add lint + format-check to CI | 5 min |
| P1 | Replace `swarm-core.md` with a structured migration guide or delete it | 30 min |
| P2 | Switch devcontainer to a lighter image with pinned Bun | 15 min |
| P2 | Add `docs/README.md` index | 10 min |
| P3 | Reconcile `src/main.ts` with `apps/server/` architecture | 1–2 h |
| P3 | Align `package.json` version with public roadmap | 5 min |

---

## Changes Made in This Session

| File | Action |
|------|--------|
| `AGENTS.md` | Created |
| `AGENTS-IMPROVEMENT-SPEC.md` | Created (this file) |

All remaining items above are **not yet implemented** and require explicit follow-up.
