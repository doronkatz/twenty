# Twenty Symphony Setup

**Status:** active
**Repo path:** `/Users/doronkatz/Development/Apps/twenty`
**Git remote:** `git@github.com:doronkatz/twenty.git`
**Linear project:** [Twenty-CRM](https://linear.app/cascadia-ai/project/twenty-crm-0355d0e78453)
**Upstream:** `https://github.com/twentyhq/twenty`

**Source architecture docs:**
- [Twenty PRD](obsidian://open?vault=Doron%20Katz's&file=10%20Projects%2F10%20Current%20Projects%2FTwenty%2F01%20Strategy%2FPRD%2FTwenty%20PRD%20—%20Fastmail%20Integration%20&%20OpenRouter)
- [Twenty Hub](obsidian://open?vault=Doron%20Katz's&file=10%20Projects%2F10%20Current%20Projects%2FTwenty%2F00%20Project%20Hub%2FTwenty%20Hub)
- [ADR-001 Fastmail OAuth SSO](obsidian://open?vault=Doron%20Katz's&file=10%20Projects%2F10%20Current%20Projects%2FTwenty%2F04%20Architecture%20Decisions%2FADR-001%20—%20Fastmail%20OAuth%20SSO)
- [ADR-002 Fastmail JMAP/CalDAV/CardDAV](obsidian://open?vault=Doron%20Katz's&file=10%20Projects%2F10%20Current%20Projects%2FTwenty%2F04%20Architecture%20Decisions%2FADR-002%20—%20Fastmail%20JMAP%20CalDAV%20CardDAV)
- [ADR-003 OpenRouter LLM Routing](obsidian://open?vault=Doron%20Katz's&file=10%20Projects%2F10%20Current%20Projects%2FTwenty%2F04%20Architecture%20Decisions%2FADR-003%20—%20OpenRouter%20LLM%20Routing)
- [Twenty Comprehensive Plan](obsidian://open?vault=Doron%20Katz's&file=10%20Projects%2F10%20Current%20Projects%2FTwenty%2F02%20Engineering%2FTwenty%20Comprehensive%20Plan)

---

## Architecture Baseline for All Symphony Work

Symphony agents must implement Twenty fork features against these rules:

### Integration Boundaries
- **Fastmail OAuth:** `packages/twenty-server/src/modules/connected-account/oauth2-client-manager/` — follow existing OAuth2 client pattern
- **Fastmail JMAP email:** `packages/twenty-server/src/modules/emailing/` — new Fastmail JMAP service
- **Fastmail CalDAV calendar:** `packages/twenty-server/src/modules/calendar/` — new CalDAV driver
- **Fastmail CardDAV contacts:** `packages/twenty-server/src/modules/person/` or new contacts module
- **OpenRouter LLM:** new module under `packages/twenty-server/src/modules/` or `packages/twenty-llm/`

### Upstream Sync Rule
- Always work on a branch rebased on `twentyhq/twenty main`
- Keep fork changes isolated to integration modules; do not modify upstream architecture
- Rebase from upstream `main` before opening PR to avoid merge conflicts

### Optional-Key Pattern
- Every integration follows optional-key gating: if `FASTMARK_*` / `OPENROUTER_*` env vars are absent, the capability is silently omitted — no errors, no throws
- Never break existing Google/Microsoft/ upstream integrations

### LLM Integration Note
- **Upstream Twenty has no LLM integration module** — this is a net-new addition
- Design the OpenRouter LLM client as a standalone injectable service that can be used by the agent layer
- Follow the OpenAI-compatible interface pattern; do not assume a specific agent framework

---

## Symphony Execution Model

All implementation tickets must be executed from the repository root:

```bash
cd /Users/doronkatz/Development/Apps/twenty
```

Before implementation, create a git worktree:

```bash
cd /Users/doronkatz/Development/Apps/twenty
git worktree add ../twenty-worktrees/HOA-XXX -b hoa-XXX-<slug>
cd ../twenty-worktrees/HOA-XXX
```

Each Symphony run must start from the assigned Linear ticket and include:

1. Linear issue URL and ID (e.g. `https://linear.app/cascadia-ai/issue/HOA-104`)
2. PRD/ADR/epic source references from Obsidian
3. Target files and expected app surfaces
4. Acceptance criteria from Linear
5. Test/verification commands from the repo root
6. Evidence required before Done

---

## Required Review and Approval Gate

No ticket may be considered complete until three independent agent approvals:

1. **QA Review** — validates acceptance criteria, test evidence, visual assets
2. **Product Review** — validates user story, PRD alignment, MVP scope, Phase 2 exclusions
3. **Architect Review** — validates architecture, security posture, platform boundaries, integration constraints

A ticket must not move to Done unless all three approval lines are present.

---

## Completion Evidence Required on Every Ticket

Each completion comment must include:

- **Acceptance criteria checklist** — every AC marked pass/fail/N/A with evidence
- **Tests and commands** — exact command(s), result, timestamp
- **Visual assets** — screenshots or recordings for UI-bearing work; N/A for backend-only
- **Website revision URLs** — N/A (no marketing site for this fork)
- **Linear project link:** `https://linear.app/cascadia-ai/project/twenty-crm-0355d0e78453`
- **Repo path:** `/Users/doronkatz/Development/Apps/twenty`
- **PR/commit link** — GitHub PR when code changed
- **Risk notes** — limitations, rollback/pause criteria, follow-up issues
- **Review approvals** — QA, Product, and Architect approvals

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

---

## Upstream Sync Protocol

```bash
# Add upstream as a remote (one-time)
git remote add upstream https://github.com/twentyhq/twenty.git

# Fetch upstream
git fetch upstream main

# Rebase your branch onto upstream main before opening PR
git rebase upstream/main
git push --force-with-lease origin hoa-XXX-<slug>
```
