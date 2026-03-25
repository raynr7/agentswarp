# Phase 2 Migration Guide

This document describes the files introduced or replaced in Phase 2 (Batch B + C) and what each one does. Use it as a reference when integrating Phase 2 changes into a fresh clone or when reviewing what changed between v0.1 and v0.2.

---

## What Changed

Phase 2 adds the visual no-code canvas, command palette, memory dashboard, voice controls, personality system, and swarm visualizer. It also introduces a typed API client, a WebSocket store, and a Docker Compose configuration tuned to fit within 1 GB RAM.

---

## File Inventory

### Frontend — `apps/web/src/`

| File | Action | Purpose |
|------|--------|---------|
| `app.css` | Replace | CSS design system: dark/light theme tokens, utility classes, animations |
| `lib/types.ts` | New | Shared TypeScript interfaces: `Agent`, `Run`, `RunStep`, `Memory`, `WorkspaceFile`, `Personality`, `AppSettings`, `Tool`, `ToastItem` |
| `lib/api.ts` | Replace | Typed API client with auth injection and namespaced methods (`agents`, `runs`, `memory`, `settings`, `auth`) |
| `lib/stores/ws.ts` | New | Svelte WebSocket store with auto-reconnect backoff and per-run step subscriptions |
| `lib/stores/toast.ts` | New | Toast notification queue with auto-dismiss |
| `lib/stores/theme.ts` | New | Dark/light/system theme store with `localStorage` persistence |
| `lib/components/ui/Button.svelte` | New | Button with `variant`, `size`, and `loading` props |
| `lib/components/ui/Badge.svelte` | New | Status badge with animated pulse dot for `running` state |
| `lib/components/ui/Modal.svelte` | New | Accessible modal: backdrop click, ESC close, Svelte 5 snippets |
| `lib/components/ui/Toast.svelte` | New | Auto-dismiss toast with progress bar and type-coloured icon |
| `lib/components/layout/CommandPalette.svelte` | New | Cmd+K palette: searches agents, actions, and runs with keyboard navigation |
| `lib/components/agents/PersonalityPicker.svelte` | New | Personality dropdown with preview pane and custom personality creation |
| `lib/components/agents/AgentCard.svelte` | New | Agent preview card with status dot, hover action bar, and run button |
| `lib/components/agents/AgentEditor.svelte` | New | Agent create/edit form: personality picker, tool checkboxes, trigger config |
| `lib/components/runs/SwarmVisualizer.svelte` | New | Vertical CSS timeline of run steps with type icons and live mode |
| `lib/components/memory/MemoryDashboard.svelte` | New | Tabbed memory browser: KV store, vector search, workspace files |
| `lib/components/voice/VoiceButton.svelte` | New | Browser STT/TTS voice controls with mic button and speaker mute toggle |
| `routes/+layout.svelte` | Replace | Root layout: fixed sidebar, nav links, theme toggle, WebSocket status dot |
| `routes/+page.svelte` | Replace | Dashboard: stats grid, recent runs table, quick actions, live updates |
| `routes/+error.svelte` | New | Terminal-style error page with status code, message, and optional stack trace |
| `routes/agents/[id]/+page.svelte` | Replace | Agent detail: Overview / Runs / Memory / Settings tabs, live run view |
| `routes/agents/new/+page.svelte` | New | New agent creation page wrapping `AgentEditor` |
| `routes/memory/+page.svelte` | New | Global memory view with agent selector and `MemoryDashboard` |
| `routes/settings/+page.svelte` | New | Settings: LLM provider, voice config, personalities, danger zone |

### Backend / Tools — `packages/`

| File | Action | Purpose |
|------|--------|---------|
| `packages/tools/src/searxng.ts` | New | SearXNG search tool with DuckDuckGo fallback, 5 s timeout, Zod input validation |

### Infrastructure

| File | Action | Purpose |
|------|--------|---------|
| `docker-compose.yml` | Update | Three-service compose: `app` (200 MB), `web` (64 MB), `searxng` (256 MB) — fits within 1 GB |

---

## Memory Budget (Docker Compose)

| Service | Limit |
|---------|-------|
| `app` (API server) | 200 MB |
| `web` (SvelteKit) | 64 MB |
| `searxng` | 256 MB |
| **Total** | ~520 MB |

Leaves headroom for the OS and SQLite on a 1 GB host.

---

## New Environment Variables (Phase 2)

Add these to `.env` / `.env.example` if not already present:

| Variable | Purpose |
|----------|---------|
| `PUBLIC_API_URL` | Frontend → API base URL (default `http://localhost:3001`) |
| `PUBLIC_WS_URL` | Frontend → WebSocket URL (default `ws://localhost:3001/ws`) |
| `SEARXNG_BASE_URL` | SearXNG instance URL (optional; falls back to DuckDuckGo) |
| `ELEVENLABS_API_KEY` | ElevenLabs TTS (optional) |
| `ELEVENLABS_VOICE_ID` | ElevenLabs voice ID (optional) |

---

## Integration Checklist

When applying Phase 2 files to a fresh clone:

- [ ] Replace files marked **Replace** — do not merge with v0.1 versions.
- [ ] Add files marked **New** at the paths listed above.
- [ ] Update `docker-compose.yml` with the new memory-limited service definitions.
- [ ] Add Phase 2 env vars to `.env.example`.
- [ ] Register `searxng` in `packages/core/src/tool-registry.ts`.
- [ ] Run `bun install` — no new top-level dependencies; SvelteKit deps are in `apps/web/`.
- [ ] Run `bun test` and `bun lint` before committing.
