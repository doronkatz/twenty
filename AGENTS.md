# Repository Guidelines — Twenty Fork

## Project Overview & Fork Purpose

This repository is a fork of [twentyhq/twenty](https://github.com/twentyhq/twenty). It adds three capability epics:

1. **Fastmail OAuth SSO** — Fastmail OAuth 2.0 as first-class SSO provider
2. **Fastmail Email/Calendar/Contacts** — Fastmail JMAP/CalDAV/CardDAV as native service integrations
3. **OpenRouter AI Routing** — OpenRouter as a configurable LLM gateway

**Stack:** Nx monorepo · Yarn 4 · NestJS (server) · React (front) · PostgreSQL · Redis

---

## Canonical Links

- **Linear project:** [Twenty-CRM](https://linear.app/cascadia-ai/project/twenty-crm-0355d0e78453)
- **GitHub repo:** `https://github.com/doronkatz/twenty`
- **Upstream fork source:** `https://github.com/twentyhq/twenty`
- **Symphony setup:** `Docs/symphony/Twenty-Symphony-Setup.md`
- **Completion checklist:** `Docs/symphony/Ticket-Completion-Checklist.md`
- **ExecPlan rules:** `.agent/PLANS.md`
- **Obsidian project:** `10 Projects/10 Current Projects/Twenty/`

---

## Package Structure

```
packages/
├── twenty-front/          # React frontend
├── twenty-server/         # NestJS backend — integration work goes here
│   └── src/modules/
│       ├── connected-account/          # OAuth/OAuth2 client management
│       │   ├── oauth2-client-manager/  # ← Fastmail OAuth provider goes here
│       │   └── services/
│       ├── calendar/                  # Calendar module — CalDAV client goes here
│       ├── emailing/                  # Email module — JMAP client goes here
│       └── (no LLM module yet)        # OpenRouter LLM client goes here
├── twenty-ui/             # Shared UI components
├── twenty-shared/         # Common types
├── twenty-codex-plugin/   # Existing Codex plugin (do not modify for fork features)
└── twenty-docs/           # Documentation site
```

---

## Where to Add Code

### Fastmail OAuth SSO
- **Integration point:** `packages/twenty-server/src/modules/connected-account/oauth2-client-manager/`
- **Env vars:** add to `packages/twenty-server/src/modules/connected-account/` config
- **Sign-in UI:** `packages/twenty-front/src/modules/auth/` — follow existing Google/Microsoft button pattern
- **Callback route:** `packages/twenty-server/src/modules/connected-account/` — follow existing OAuth callback pattern

### Fastmail Email/Calendar/Contacts
- **JMAP client:** `packages/twenty-server/src/modules/emailing/` — new Fastmail JMAP service
- **CalDAV client:** `packages/twenty-server/src/modules/calendar/` — new Fastmail CalDAV driver
- **CardDAV client:** `packages/twenty-server/src/modules/` — new contacts module or existing person/company module extension
- **Sync routes:** `packages/twenty-server/src/modules/connected-account-sync-webhooks/`

### OpenRouter LLM Routing
- **New package:** `packages/twenty-llm/` or integrate into `packages/twenty-server/`
- **Client:** OpenAI-compatible `/v1/chat/completions` interface
- **Env vars:** `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL`

---

## Build, Test, and Development Commands

Run from the repo root (`/Users/doronkatz/Development/Apps/twenty`):

```bash
# Install dependencies
yarn install

# Start full dev environment
yarn start

# Individual packages
npx nx start twenty-front      # Frontend dev server
npx nx start twenty-server     # Backend dev server

# Linting (diff with main — fastest)
npx nx lint:diff-with-main twenty-server
npx nx lint:diff-with-main twenty-front

# Type checking
npx nx typecheck twenty-server
npx nx typecheck twenty-front

# Testing
npx nx test twenty-server
npx nx test twenty-front

# Build
npx nx build twenty-shared
npx nx build twenty-server
npx nx build twenty-front
```

---

## Coding Style & Naming Conventions

- **Types over interfaces** (except when extending third-party interfaces)
- **String literals over enums** (except for GraphQL enums)
- **Named exports only** (no default exports)
- **No abbreviations** in variable names
- **Functional components only** in React
- **Comments:** explain WHY not WHAT; short-form `//`
- Follow existing patterns in the upstream codebase — read the surrounding files before adding new ones

---

## Commit & Pull Request Guidelines

- Imperative commit subjects: `feat(fastmail): add Fastmail OAuth 2.0 provider`
- Link the Linear ticket in the commit/PR body
- Include test results
- **Upstream sync:** rebase from `twentyhq/twenty` `main` regularly; keep fork changes isolated to integration modules

---

## Agent-Specific Instructions

For non-trivial features, write and follow an ExecPlan as described in `.agent/PLANS.md`. Use `Docs/symphony/Twenty-Symphony-Setup.md` as the required Symphony setup and review gate.

Every Symphony-executed Linear ticket requires, before Done:

1. **QA Review** — validates acceptance criteria, tests, visual evidence
2. **Product Review** — validates PRD alignment, MVP scope
3. **Architect Review** — validates architecture, security, integration constraints

**Product Owner:** Sam Whitfield — authorised to approve PRDs, reviews, and autonomously author PRDs.

**Operator mailboxes:**
- `doron@cascadiaai.cloud` — primary operator
- `hermes@cascadiaai.cloud` — agentic mailbox for autonomous CRM workflows
