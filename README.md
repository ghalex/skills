# Claude Code Skills

A curated collection of Claude Code skills for software engineers — covering backend scaffolding, frontend development, code review, architecture enforcement, and more.

## Installation

Install all skills:
```bash
npx skills add ghalex/skills
```

Install a specific skill:
```bash
npx skills add ghalex/skills --skill fastapi-setup
```

Install globally (available in all projects):
```bash
npx skills add ghalex/skills -g
```

---

## Skills

| Skill | Description |
|---|---|
| [`fastapi-setup`](#fastapi-setup) | Scaffold a production-ready FastAPI project |
| [`fastapi-monorepo-setup`](#fastapi-monorepo-setup) | Scaffold a production-ready FastAPI monorepo with uv workspaces |
| [`fastapi-architect`](#fastapi-architect) | Audit any FastAPI project against architecture rules |
| [`fastapi-rules`](#fastapi-rules) | Definitive FastAPI architecture rules for auditing and development |
| [`react-setup`](#react-setup) | Scaffold a production-ready React 19 + Vite SPA |
| [`react-architect`](#react-architect) | Audit any React SPA project against architecture rules |
| [`react-rules`](#react-rules) | Definitive React architecture rules for auditing and development |
| [`nextjs-architect`](#nextjs-architect) | Audit any Next.js App Router project against architecture rules |
| [`nextjs-rules`](#nextjs-rules) | Definitive Next.js App Router architecture rules for auditing and development |
| [`commit`](#commit) | Create well-structured git commits with conventional format |
| [`grill-me`](#grill-me) | Stress-test a plan or design by being interviewed relentlessly |
| [`grill-me-technical`](#grill-me-technical) | Stress-test a feature's full vertical slice (DB→UI), grounded in the code |
| [`handoff`](#handoff) | Compact the current conversation into a handoff document |
| [`create-a-prd`](#create-a-prd) | Turn a feature idea into a self-contained, durable PRD |
| [`prd-to-issues`](#prd-to-issues) | Break a PRD or plan into vertically-sliced issues for a ralph loop |
| [`vm-security`](#vm-security) | Audit and harden a Linux VM over SSH, and check it for signs of compromise |
| [`pr-review`](#pr-review) | Review a GitHub PR in rounds that converge, with the review's memory kept on the PR |
| [`drawio`](#drawio) | Draw and edit draw.io diagrams as plain XML in one consistent boxes-and-arrows style |
| [`build-slices`](#build-slices) | Build an issue slice by slice on one branch, one agent per slice, then one PR and a `pr-review` of it |
| [`build-issue`](#build-issue) | Build an issue with agents on one branch, one agent or one per slice by its size, then one PR and a `pr-review` of it |

---

## `fastapi-setup`

Scaffolds a complete FastAPI project with clean layered architecture, auth, Docker, and architecture rules baked in via `CLAUDE.md`.

**Includes:** SQLAlchemy 2.x · JWT auth · Pydantic v2 · services layer · agents dir · justfile · Dockerfile · CLAUDE.md

**Install:**
```bash
npx skills add ghalex/skills --skill fastapi-setup
```

**Usage:**
```bash
claude "create a new FastAPI project in dir myapi"
claude "scaffold a fastapi app called myapi"
```

---

## `fastapi-architect`

Audits any FastAPI project against a clean layered architecture — routes, services, models, agents, db access patterns. The rules themselves live in [`fastapi-rules`](#fastapi-rules); this skill loads them and adds the review process and report format.

**Install:**
```bash
npx skills add ghalex/skills --skill fastapi-architect
```

**Usage:**
```bash
claude "review my routes"
claude "audit this project"
claude "does this follow the fastapi rules"
```

---

## `fastapi-rules`

The definitive source for FastAPI architecture rules — used by both the architect (auditing) and during development (adding routes, services, models, features). Covers layout detection (standalone vs uv monorepo), the path map, and route/service/model/utils/agent conventions.

**Install:**
```bash
npx skills add ghalex/skills --skill fastapi-rules
```

**Usage:**
```bash
claude "add a new route"
claude "add a new service"
claude "implement this endpoint"
claude "review my code structure"
```

---

## `react-setup`

Scaffolds a complete React SPA with auth, routing, and state management ready to go.

**Includes:** React 19 · Vite 7 · TypeScript · Tailwind CSS v4 · shadcn/ui (new-york) · Redux Toolkit + RTK Query · React Router v7 · PrivateRoute/PublicRoute · JWT auth with localStorage · Dockerfile + nginx · CLAUDE.md

**Install:**
```bash
npx skills add ghalex/skills --skill react-setup
```

**Usage:**
```bash
claude "create a new React project called myapp"
claude "scaffold a react spa called dashboard"
claude "new react frontend"
```

---

## `fastapi-monorepo-setup`

Scaffolds a complete FastAPI monorepo using `uv` workspaces with 5 shared packages, JWT auth, SQLAlchemy, and Docker support.

**Includes:** uv workspaces · shared packages (config, db, models, utils, services) · JWT auth · SQLAlchemy 2.x · Pydantic v2 · Docker + docker-compose · CLAUDE.md

**Install:**
```bash
npx skills add ghalex/skills --skill fastapi-monorepo-setup
```

**Usage:**
```bash
claude "create a new fastapi monorepo called myapp"
claude "scaffold a fastapi monorepo project"
claude "add a new app to a fastapi monorepo"
```

---

## `react-architect`

Audits any React SPA project against a clean component architecture — pages, store, components, lib, and routing patterns. The rules themselves live in [`react-rules`](#react-rules); this skill loads them and adds the review process and report format.

**Install:**
```bash
npx skills add ghalex/skills --skill react-architect
```

**Usage:**
```bash
claude "review my components"
claude "audit this react project"
claude "does this follow react rules"
```

---

## `react-rules`

The definitive source for React architecture rules — used by both the architect (auditing) and during development (adding pages, components, store domains, features). Covers the expected stack, component structure, store organization, and design conventions.

**Install:**
```bash
npx skills add ghalex/skills --skill react-rules
```

**Usage:**
```bash
claude "add a new page"
claude "add a new store domain"
claude "implement this feature"
claude "review my frontend structure"
```

---

## `nextjs-architect`

Audits any Next.js App Router project against the rules — the server/client boundary, data access, route handlers, middleware, auth, caching, and metadata. The rules themselves live in [`nextjs-rules`](#nextjs-rules); this skill loads them and adds the review process, severity ranking, and report format.

**Install:**
```bash
npx skills add ghalex/skills --skill nextjs-architect
```

**Usage:**
```bash
claude "review this next app"
claude "audit this nextjs project"
claude "does this follow nextjs rules"
```

---

## `nextjs-rules`

The definitive source for Next.js App Router architecture rules — used by both the architect (auditing) and during development (adding routes, server actions, components, features). Server Components by default with Server Actions for mutations; route handlers reserved for webhooks and external consumers; `httpOnly` cookie sessions; explicit caching intent per segment; metadata on every page.

**Install:**
```bash
npx skills add ghalex/skills --skill nextjs-rules
```

**Usage:**
```bash
claude "add a new route"
claude "add a server action"
claude "implement this feature"
claude "review my app router structure"
```

---

## `commit`

Groups changed files into logical commits, asks for confirmation, then creates them sequentially using conventional commit format.

**Install:**
```bash
npx skills add ghalex/skills --skill commit
```

**Usage:**
```
/commit
```

---

## `grill-me`

Interviews you relentlessly about a plan or design — one question at a time, walking down each branch of the design tree and resolving dependencies between decisions before you build. Each question comes with a recommended answer.

**Install:**
```bash
npx skills add ghalex/skills --skill grill-me
```

**Usage:**
```bash
claude "grill me on this plan"
claude "stress-test this design before I build it"
```

---

## `grill-me-technical`

Interviews you relentlessly about the full technical architecture of a feature, one layer at a time, walking the vertical slice **bottom-up from the database to the UI** and grounding every question in the actual code. Loads `fastapi-rules` and `react-rules` for authoritative layer rules and path maps, reads what exists at each layer before asking, recommends an answer, and names the downstream ripple of each decision. The conversation is the output — no spec file.

**Install:**
```bash
npx skills add ghalex/skills --skill grill-me-technical
```

**Usage:**
```bash
claude "grill me technically on this feature"
claude "stress-test this feature's architecture from db to ui"
```

---

## `handoff`

Compacts the current conversation into a handoff document so a fresh agent can pick up the work. Saves to the OS temp directory, references existing artifacts instead of duplicating them, suggests skills for the next session, and redacts sensitive information.

**Install:**
```bash
npx skills add ghalex/skills --skill handoff
```

**Usage:**
```
/handoff
```

---

## `create-a-prd`

Turns a feature idea into a self-contained, durable Product Requirements Document. Interviews you about the problem and solution, verifies your assertions against the codebase, sketches the deep modules to build, then files the PRD as local Markdown at `prds/prd-<feature-name>.md`. The PRD avoids file paths and code snippets so it doesn't go stale as the code moves.

**Install:**
```bash
npx skills add ghalex/skills --skill create-a-prd
```

**Usage:**
```bash
claude "write a PRD for adding a new payment method"
claude "formalize this feature idea into a PRD"
claude "I need product requirements for the export feature"
```

---

## `prd-to-issues`

Breaks a PRD or plan into independently-grabbable, vertically-sliced Markdown issues — concrete work orders an agent can implement one-by-one in a **ralph loop**. Each slice is a tracer bullet through all layers end-to-end, sized to a single iteration, typed `afk` or `human`, and numbered topologically. Completion is tracked by file location (`issues/` → `issues/done/`) rather than a status field, so the loop never has to parse state.

**Install:**
```bash
npx skills add ghalex/skills --skill prd-to-issues
```

**Usage:**
```bash
claude "turn this PRD into issues"
claude "slice prds/prd-export.md into issues for a loop"
claude "break this plan into tickets I can hand to an agent"
```

---

## `vm-security`

Audits a Linux VM read-only (logins, root sessions, unknown IPs, persistence, odd processes, modified files), then hardens it: key-only SSH as one admin user, fail2ban, ufw, unattended upgrades, sysctl, journald cap, optional login alerts.

**Install:**
```bash
npx skills add ghalex/skills --skill vm-security
```

**Usage:**
```bash
claude "secure my server 1.2.3.4, admin user alice, key ~/.ssh/my-server-key"
claude "check 1.2.3.4 for anything suspicious, log in as alice with ~/.ssh/my-server-key"
```

---

## `pr-review`

Reviews a GitHub pull request the way an experienced reviewer does: one deep review first (parallel reviewers per area, every major verified by a separate agent and backed by a concrete failure scenario), then later rounds check only whether findings were addressed and what the new commits changed. The memory, meaning findings and their status, lives in one summary comment on the PR, so settled findings are never raised again and the rounds end. It never approves on GitHub.

**Install:**
```bash
npx skills add ghalex/skills --skill pr-review
```

**Usage:**
```
/pr-review 42
/pr-review 42 --dry-run
/pr-review 42 --fix
claude "re-review PR 42, check my fixes"
```

---

## `drawio`

Draws and edits [draw.io](https://www.drawio.com) diagrams as plain `.drawio` XML: machines as boxes, one colour per component, labelled orthogonal arrows. It reads the code for the facts first, validates the file against draw.io's generation checklist, and ships two example diagrams to copy from.

**Install:**
```bash
npx skills add ghalex/skills --skill drawio
```

**Usage:**
```bash
claude "draw an architecture diagram of this project in docs/architecture.drawio"
claude "draw how a request gets from the browser to the database"
```

---

## `build-slices`

Builds an issue or a plan in slices on one branch, with the session as the manager: it cuts the work into slices, asks the open choices one at a time, hands each slice to its own agent one after the other, checks each report, then opens one PR and has a last agent on Opus review it with [`pr-review`](#pr-review). It reports the findings and stops; nothing is fixed until you say so.

**Install:**
```bash
npx skills add ghalex/skills --skill build-slices
```

**Usage:**
```
/build-slices 235
claude "build issue 235 in slices, an agent per slice, then a PR and a review"
```

---

## `build-issue`

Builds an issue or a plan on one branch, with the session as the manager. It reads the issue and decides its size: a small issue is one slice built by one agent, a larger one is cut into slices with one agent each, one after the other. It asks the open choices one at a time, checks each agent's report, then opens one PR and has a last agent on Opus review it with [`pr-review`](#pr-review). It reports the findings and stops; nothing is fixed until you say so.

**Install:**
```bash
npx skills add ghalex/skills --skill build-issue
```

**Usage:**
```
/build-issue 235
claude "build issue 235 with an agent, then a PR and a review"
```

---

## Skill Format

Each skill is a directory with a `SKILL.md` file following the Claude Code skill format:

```
skills/
└── my-skill/
    ├── SKILL.md     # skill instructions (required)
    └── README.md    # documentation (optional)
```

## Contributing

PRs welcome. Each skill should:
- Have a clear, focused trigger phrase
- Include a `README.md` with usage examples
- Be self-contained in its own directory
