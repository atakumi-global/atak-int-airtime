# AGENTS.md — Airtime

> Master contract for this repository: what it is, how it is worked, and what is
> never allowed. `README.md` covers setup and deployment; `HANDOVER.md` covers
> current state.
>
> **Universal rules:** the factory standard for board projects,
> `/opt/factory/standards/agents/AGENTS.board.md`, installed with the agent runtime. The
> specifics below add to it, never contradict it.

## What this is

Time tracking and budget management for self-hosted **Plane**. Airtime reads
projects and work items from Plane (per-user API token, encrypted at rest) and
adds time-and-materials budgets, rates, burn and export on top — without changing
Plane.

- **Repo:** https://github.com/atakumi-global/atak-int-airtime
- **Board:** GitHub issues in this repository; the owner decides in the cards app
- **Branch flow:** `dev` (default) → `stage` → `prod`, promoted only by the manual
  **Promote to stage** / **Promote to prod** workflows (production approved in the
  GitHub `prod` environment).
- **Data policy:** `standard` — see `atakumi-global/factory-config`
- **Knowledge base:** https://github.com/atakumi-global/kb-atak-int-airtime

## The board — source of truth

Work is tracked in the GitHub issues of `atakumi-global/atak-int-airtime`: https://github.com/atakumi-global/atak-int-airtime/issues. The owner decides in the cards app. The board rules (states, the owner's swipes, milestones, `board`) are in the factory standard, loaded with the agent runtime; this section adds the project specifics.

- **State** is the label `factory: <state>`. Read and change it only with `board`; `board get <N>` again right before you act or report on an issue.
- **Issue numbers are assigned by GitHub.** Never choose, invent or reuse one. Refer to an issue as `#N` with its link: `https://github.com/atakumi-global/atak-int-airtime/issues/N`.
- **Approval is the owner's.** ready, approved, fix, live and answered come only from his swipes; an agent never approves.
- **Hand-over:** the owner hands work over per GitHub milestone. An issue without a milestone is not picked up.
- **Branches** use the identifier `INTAIRTIME`: `feat/INTAIRTIME-<N>-<k>-<slug>`.
- **The factory moved this project's work off Plane** (2026-12-10). Identifiers such as `INTAIRTIME-32` in older commits, branches and documents are from that time; each moved issue names its old identifier in its first line. Airtime the product still integrates with Plane: that is what it does, and it is unaffected.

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
- New design outcomes are versioned under `prototypes/<issue>/v<n>/`; a
  previous version is never overwritten.

## Handover

`HANDOVER.md` carries durable context: current state, battle scars, verified facts
and known gaps. Live state of work is on the board only; never record board state in
`HANDOVER.md`.
