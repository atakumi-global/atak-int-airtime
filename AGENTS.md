# AGENTS.md — Airtime

> Master contract for this repository: what it is, how it is worked, and what is
> never allowed. `README.md` covers setup and deployment; `HANDOVER.md` covers
> current state.

## What this is

Time tracking and budget management for self-hosted **Plane**. Airtime reads
projects and work items from Plane (per-user API token, encrypted at rest) and
adds time-and-materials budgets, rates, burn and export on top — without changing
Plane.

- **Repo:** https://github.com/atakumi-global/atak-int-airtime
- **Plane project:** `INTAIRTIME` — see `.plane.json`
- **Branch flow:** `dev` (default) → `stage` → `prod`, promoted only by the manual
  **Promote to stage** / **Promote to prod** workflows (production approved in the
  GitHub `prod` environment).
- **Data policy:** `standard` — see `atakumi-global/factory-config`
- **Knowledge base:** https://github.com/atakumi-global/kb-atak-int-airtime

## Plane — this project

The Plane rules (lifecycle, estimates, approval by state, pickup, links) are in the
factory standard section above. Project specifics:

- Workspace **`atakumi`**, project **Airtime**, identifier **`INTAIRTIME`**; ids in
  `.plane.json`.
- **Pickup:** items assigned to `martijn+agent@atakumi.com` in **Todo**.
- Designs link to their feature as **child** items.

### Links — always clickable

- Base `https://plane.atakumi.net`; workspace `atakumi`, project `INTAIRTIME` (`e7756e01-aeaf-4c66-9dfe-cc189a792546`).
- **Issue list:** `https://plane.atakumi.net/atakumi/projects/e7756e01-aeaf-4c66-9dfe-cc189a792546/issues/`
- **Work item:** that path plus `{work-item-uuid}/` — trailing slash is fine. The bare project root 404s, so link the `/issues/` list instead.
- **Format:** `[INTAIRTIME-32 — Short title](https://plane.atakumi.net/atakumi/projects/e7756e01-aeaf-4c66-9dfe-cc189a792546/issues/<work-item-uuid>/)`
- The work-item UUID is the item's `id` field (`workitem retrieve`, or `retrieve_by_identifier`). The human identifier (`INTAIRTIME-32`) is not in the URL.
- Every mention of a work item in a reply carries its link. No link means an incomplete answer.

## Stack

| Area | Tech |
| --- | --- |
| Server | TypeScript, Fastify, PostgreSQL 16 — accounts, roles, RBAC, audit log, Plane sync, time tracking, budgets/rates/burn, multi-currency, CSV export |
| Desktop | Tauri v2 + React + TypeScript (Windows client) |
| Runtime | Node 20+ |
| Package manager | npm (workspaces: root → `server`) |
| Deploy | Docker Compose; Coolify |

## Layout

```
server/                    Fastify API + PostgreSQL schema + tests
desktop/                   Tauri v2 Windows client (Vite + React)
prototypes/INTAIRTIME-16/v1   coded design artifacts (superseded)
prototypes/INTAIRTIME-16/v2   coded design artifacts — the APPROVED set
design-system/DESIGN.md    binding visual contract
air.ps1                    local stack: PostgreSQL + dev server
stack.sh                   local stack on Linux, agent server and dev preview (factory STACK.md)
```

## Key commands

```bash
# Root (proxies the server workspace)
npm run dev          # dev server
npm run build        # build server
npm run typecheck
npm run lint
npm test             # server tests (53)

# Desktop
cd desktop && npm run dev && npm test && npm run build

# Local stack (Windows)
.\air.ps1 start|status|attach|stop

# Local stack (Linux, agent server sandbox and dev preview) — factory STACK.md
./stack.sh start|stop|restart|status|url|logs
```

`./stack.sh` uses the Airtime port block 3500 (app/API 3500, PostgreSQL 3502), binds to
127.0.0.1 only and keeps development secrets in
`${XDG_STATE_HOME:-$HOME/.local/state}/stack/airtime-<instance>.env`, outside the working
tree. `STACK_INSTANCE` selects the compose project (`airtime-local` by default,
`airtime-preview` for the dev preview). The server applies its own migrations on startup.

## Done-gate

Run before calling anything done:

```bash
npm run lint && npm run typecheck && npm test && npm run build
cd desktop && npm run lint && npm test && npm run build
```

For design work, confirm the change matches `prototypes/INTAIRTIME-16/v2`.

## Conventions

- Server code in `server/src`; tests in `server/test/*.test.ts`
  (`node --test`, concurrency 1).
- Authorisation is enforced server-side in every route; the desktop client is
  never trusted.
- Secrets come from the environment (`.env`, gitignored); `opencode.json` is
  gitignored too.
- Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`,
  `test:`, `perf:`, `ci:`.

## Design

- `prototypes/INTAIRTIME-16/v2` is the approved coded design set — implement against
  it, not from memory.
- `design-system/DESIGN.md` is the binding contract; the target is **WCAG 2.2 AA**
  in both light and dark.
- New design outcomes are versioned under `prototypes/<work-item-id>/v<n>/`; a
  previous version is never overwritten.

## Handover

`HANDOVER.md` records current state, verified work and what is left. Update it
whenever state changes.
