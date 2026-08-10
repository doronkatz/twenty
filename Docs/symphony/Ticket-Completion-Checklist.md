# Symphony Ticket Completion Checklist

Use this checklist before any Twenty Symphony ticket is moved to Done.

## Required Context

- [ ] Linear project is linked: https://linear.app/cascadia-ai/project/twenty-crm-0355d0e78453
- [ ] Repo path is stated: `/Users/doronkatz/Development/Apps/twenty`
- [ ] Linear ticket ID and URL are included
- [ ] PRD/ADR/epic sources are named
- [ ] Phase 2 exclusions are called out where relevant

## Acceptance Criteria Evidence

For every acceptance criterion:

- [ ] Mark as Pass / Fail / N/A
- [ ] Link evidence: test result, screenshot, preview URL, PR, commit, log
- [ ] Explain any N/A
- [ ] Create follow-up Linear issue for any failed/non-blocking gap

## Visual and Website Evidence

- [ ] UI-bearing change includes screenshots or recording
- [ ] Visual evidence covers desktop and mobile/responsive state when relevant
- [ ] Non-visual backend/spec work marks visual assets as N/A with reason

## PR, Risk, and Follow-up Evidence

- [ ] PR, branch, or commit link is included when code changed
- [ ] Risks and limitations are documented
- [ ] Rollback or pause criteria are documented when applicable
- [ ] Follow-up issues are linked for any deferred work

## Verification Commands

- [ ] Record exact commands from repo root (`/Users/doronkatz/Development/Apps/twenty`)
- [ ] Record pass/fail result
- [ ] Include timestamp or CI run link
- [ ] If command cannot run, document blocker and fallback evidence

## GitHub CI Gate

- [ ] Link the PR's current-head GitHub Actions run(s)
- [ ] Confirm every required GitHub CI workflow/check is passing on the current PR head SHA
- [ ] If any GitHub CI workflow/check fails, keep QA as not approved, diagnose the failing logs, fix the issue or document the exact external blocker, and rerun CI until green

## Required Symphony Agent Approvals

- [ ] **QA Review** approved only after acceptance criteria evidence is complete and all required GitHub CI workflows/checks are green on the current PR head SHA
- [ ] **Product Review** approved (Sam Whitfield is authorised Product Owner)
- [ ] **Architect Review** approved

## Done Rule

A ticket is not Done unless this checklist is complete, including current-head GitHub CI green status plus QA, Product, and Architect approvals. There is no skip path for Symphony/Linear ticket completion.
