# Twenty Fork — Agentic Workflow

## Status

**Active** — 2026-08-09

---

## State Machine

```
Backlog → Triage → Ready → In Progress → In Review → QA Review → Product Review → Architect Review → Done
                 ↑                                                                                      |
                 └────────────────────── Blocked / Rework ──────────────────────────────────────────────┘
```

**Triage:** Engineering Lead (Tommy) triages incoming tickets and sets priority.
**Ready:** Ticket is groomed, AC defined, no blocking dependencies.
**In Progress:** Symphony agent has acquired the worktree and is implementing.
**In Review:** Implementation complete; committee review begins.
**QA Review → Product Review → Architect Review:** Three independent agents review in parallel.
**Done:** All reviews approved, evidence attached, PR merged.

---

## Dispatch Policy

1. **Two-ticket per project cap** — only two Symphony worktrees per project at any time to avoid merge conflicts and context thrashing.
2. **Epic first** — always implement the oldest epic's oldest ticket first.
3. **Worktree before code** — acquire a git worktree before any implementation begins.
4. **PR over direct push** — all changes go through PR; no force-push to `main`.
5. **Upstream sync** — rebase from `twentyhq/twenty` `main` regularly; resolve conflicts in integration modules only.

---

## Product Owner Delegation

**Sam Whitfield** is the designated Product Owner for this fork and is authorised to:
- Approve PRDs and architecture decisions
- Conduct Product Review on PRs
- Author PRs autonomously (write, update, merge-approve)

Doron's sign-off is required for:
- Any change to the three epic scopes
- Any new epic introduction
- Release/merge to `main`

---

## Required Review and Approval Gate

No ticket may move to Done until all three agent approvals are present:

| Role | What they validate |
|------|-------------------|
| QA Review | Acceptance criteria, tests, visual evidence, CI green |
| Product Review | User story, PRD alignment, MVP scope, Phase 2 exclusions |
| Architect Review | Architecture, security, platform boundaries, integration constraints |

**Done rule:** A ticket is not Done unless CI is green on current PR head SHA plus QA, Product, and Architect approvals are attached.

---

## Ticket Index

| Epic | Linear | Tickets |
|------|--------|---------|
| Fastmail OAuth SSO | [HOA-101](https://linear.app/cascadia-ai/issue/HOA-101) | [HOA-104](https://linear.app/cascadia-ai/issue/HOA-104)–[HOA-108](https://linear.app/cascadia-ai/issue/HOA-108) |
| Fastmail Email/Calendar/Contacts | [HOA-102](https://linear.app/cascadia-ai/issue/HOA-102) | [HOA-109](https://linear.app/cascadia-ai/issue/HOA-109)–[HOA-113](https://linear.app/cascadia-ai/issue/HOA-113) |
| OpenRouter AI Routing | [HOA-103](https://linear.app/cascadia-ai/issue/HOA-103) | [HOA-114](https://linear.app/cascadia-ai/issue/HOA-114)–[HOA-118](https://linear.app/cascadia-ai/issue/HOA-118) |

---

## Required Evidence on Every Ticket

Each completion comment must include:

- **Acceptance criteria checklist** — every AC marked pass/fail/N/A with evidence
- **Tests and commands** — exact command(s), result, timestamp
- **Visual assets** — screenshots/recordings for UI-bearing work; N/A for backend-only
- **Website revision URLs** — N/A (no marketing site for this fork)
- **Linear project link:** `https://linear.app/cascadia-ai/project/twenty-crm-0355d0e78453`
- **Repo path:** `/Users/doronkatz/Development/Apps/twenty`
- **PR/commit link** — GitHub PR when code changed
- **Risk notes** — limitations, rollback/pause criteria, follow-up issues
- **Review approvals** — QA, Product, Architect sign-off lines

---

## Sign-off Block Template

```
## Completion Evidence

- Linear: [HOA-XXX](https://linear.app/cascadia-ai/issue/HOA-XXX)
- Repo: /Users/doronkatz/Development/Apps/twenty

### Acceptance Criteria
- [ ] AC1: Pass — <evidence>
- [ ] AC2: Pass — <evidence>

### Verification
- Command: <exact command>
- Result: <pass/fail> — <output excerpt>

### QA Review: ✅ Approved / ❌ Not Approved
### Product Review: ✅ Approved / ❌ Not Approved  
### Architect Review: ✅ Approved / ❌ Not Approved

### PR: <link>
### Risks: <notes>
```
