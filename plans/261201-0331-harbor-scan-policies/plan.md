---
title: "Harbor scan policies: selective scheduled vulnerability scanning"
description: "Add system-level scan policies (project/repo/tag/label/time filters + cron) to Harbor as a policy-driven, backward-compatible alternative to the global scheduled Scan All."
status: pending
priority: P2
effort: 20d
issue: 15652
branch: plan/issue-15652-scan-policies
tags: [feature, backend, frontend, api, database]
blockedBy: []
blocks: []
created: 2026-12-01
---

# Harbor scan policies

## Overview

Add system-level scan policies to Harbor. Each policy selects artifacts with filters (projects, repository pattern, tag pattern, labels, pushed or pulled within N days) and runs on a cron schedule or manually. The policies are a policy-driven, backward-compatible alternative to the global scheduled "Scan All". Upstream target: goharbor/harbor#15652. #22266 was closed as a duplicate of it.

This is a fresh contribution from the `beobeodev` forks. It does not revive goharbor/community#267 or goharbor/harbor#22392, which use the `X-Scan-All-Scope` header approach a maintainer rejected on 2026-01-09: "Let's do it right in policy fashion, with backwards compatibility". Phase 1 credits those as prior art.

HTML plan: [plan.html](./plan.html) (authoritative presentation). AgentWiki: not published (no AgentWiki CLI/MCP available).

## Gate decision (issue-to-plan)

Proceed with a decision-oriented plan. Maintainer acceptance of the Phase 1 proposal blocks Phases 2-6. Any change maintainers request to the design is applied to this plan before coding.

## Phases

| # | Phase | Status |
|---|-------|--------|
| 1 | [Community proposal and maintainer alignment](./phase-01-community-proposal.md) | In progress |
| 2 | [Data model and DB migration](./phase-02-data-model-and-migration.md) | In progress |
| 3 | [Controller, scheduler and policy enforcement](./phase-03-controller-scheduler-and-enforcement.md) | Pending |
| 4 | [REST API and RBAC](./phase-04-rest-api-and-rbac.md) | Pending |
| 5 | [Portal UI](./phase-05-portal-ui.md) | Pending |
| 6 | [E2E tests and docs](./phase-06-e2e-tests-and-docs.md) | Pending |

PR mapping, revised by the red team: Phases 2-4 ship as **one backend PR**, so no merged code is unreachable. Phase 5 is the portal PR, and Phase 6 is the e2e and docs PR plus a goharbor/website docs PR. CONTRIBUTING.md asks for small incremental PRs that keep `main` working, so each phase lands as its own reviewable commit series inside the backend PR.

## Key design decisions (recommended defaults; confirm in validation and the proposal)

- **D1 Scope level and RBAC:** system-level policies, managed by system admins through a new admin-only `scan-policy` system resource. It is not robot-assignable, and existing `scan-all` grants are unchanged (`src/common/rbac/const.go:79,201-204`).
- **D2 Backward compatibility:** `/system/scanAll/*` APIs, the existing `SCAN_ALL` schedule and execution, and its metrics stay unchanged. Policies are additive. Deprecating or folding the legacy schedule into a "default policy" is left as an open question for maintainers.
- **D3 Vendor type:** a new `SCAN_POLICY` vendor type with `vendor_id = policy.id` for both schedules and executions. This avoids `UNIQUE(vendor_type, vendor_id)` on `schedule` (`make/migrations/postgresql/0050_2.2.0_schema.up.sql:296`) and keeps `getScanAllSchedule`'s single-row assumption (`src/server/v2.0/handler/scan_all.go:219`) intact.
- **D4 Filters:** a pure matcher in leaf package `pkg/scan/policy`.
  - Doublestar `Match` is called directly, so untagged artifacts are excluded when a tag filter is set.
  - Projects, labels, push and pull time, and the resolved repository IDs are pushed down to SQL (`src/lib/orm/query.go:205`).
  - Filters fail closed: a non-empty filter whose references were all deleted never widens to "all".
- **D6 Execution safety:**
  - ownership-checked execution endpoints
  - one run per policy at a time (Redis lock)
  - report-aware sweeping with retention 1
  - transactional reschedule
- **D5 Triggers:** cron (`scheduler.Schedule`) plus manual "run now". There is no event trigger, because per-project scan-on-push already exists (`src/controller/event/handler/internal/util.go:29`).

## Dependencies and coordination

- Open upstream PR goharbor/harbor#24197 ("Scan all bulk queue") rewrites `startScanAll` in `src/controller/scan/base_controller.go`. It is a **gate for Phase 3**: wait until it is merged or closed, or build on its branch in coordination with its author.
- goharbor/community#212 (continuous scanning based on last scan time) is related but orthogonal. Phase 1 links it.
- DCO sign-off on every commit (`git commit -s`, CONTRIBUTING.md:341). Every PR needs one `release-note/*` label (maintainers apply it).
- Do not commit the `plans/` directory to upstream PR branches. It lives only on `plan/issue-15652-scan-policies` in the fork.

## Success criteria

- [ ] Maintainers approve the proposal, either merged in goharbor/community or explicitly approved on its PR.
- [ ] Admins can create, update, delete, enable, disable, run and stop scan policies through the API and portal.
- [ ] A scheduled policy run scans only the artifacts its filters match. Legacy Scan All behavior and APIs are unchanged (regression tests pass).
- [ ] Executions are listed per policy with submit, conflict and unsupported counts. Old executions are swept per policy without flipping any artifact's report status to Error.
- [ ] Policies never scan outside their filters, even after referenced projects or labels are deleted. Robots that hold `scan-all` permissions cannot manage policies.
- [ ] The migration is idempotent (`IF NOT EXISTS`). Unit, API (python apitests) and portal tests pass in CI.

## Unresolved questions

1. Should the legacy global schedule eventually become a built-in policy, as the maintainer's "replace scan all" wording suggests? The user chose to keep it separate for this contribution. The proposal still asks maintainers about the long-term end state.
2. Final API path naming (`/system/scanPolicies` is tentative), to be decided in proposal review. RBAC: the user chose a new admin-only `scan-policy` resource; maintainers may still override this in review.
4. Should report-aware sweeping also apply to the legacy `SCAN_ALL` vendor? It has the same latent issue, masked because it rescans everything. The user chose policies-only for this contribution; the proposal raises `SCAN_ALL` as an open issue.
3. Which release to target (migration file number `0200_2.17.0` assumes v2.17.0, from `VERSION`).

## Red Team Review

### Session — 2026-12-01
**Findings:** 15 (15 accepted, 0 rejected), merged and deduplicated from 4 reviewers (Security, Failure Mode, Assumption, Scope/Complexity). The user chose "Apply all accepted".
**Severity breakdown:** 2 Critical, 7 High, 6 Medium

| # | Finding | Severity | Disposition | Applied To |
|---|---------|----------|-------------|------------|
| 1 | Deleted projects/labels widen the policy to the whole registry | Critical | Accept | Phases 1, 2, 3, 5, 6 |
| 2 | Import cycle `controller/scan` and `controller/scan/policy` | Critical | Accept | Phases 2, 3 |
| 3 | Execution GET/stop lacks an ownership check (IDOR) | High | Accept | Phases 3, 4, 6 |
| 4 | Reusing `scan-all` RBAC widens robot privileges | High | Accept | plan D1, Phases 1, 4, 6 |
| 5 | Sweeping executions flips reports to Error (`base_controller.go:1077-1082`) | High | Accept | Phases 1, 3 |
| 6 | Policy delete leaks executions and the in-flight run | High | Accept | Phases 3, 4, 5 |
| 7 | Doublestar decoration includes untagged artifacts by default | High | Accept | Phase 2 |
| 8 | In-memory filters walk the full registry with per-artifact tag queries | High | Accept | Phases 2, 3 |
| 9 | Interrupted zero-task executions block run-now for 7 days | High | Accept | Phase 3 |
| 10 | Overlapping cron/manual runs (check-then-act) | Medium | Accept | Phases 3, 4 |
| 11 | Shared loop finalization unclear; iterator errors recorded as Success | Medium | Accept | Phase 3 |
| 12 | Required default scanner blocks list/disable/delete | Medium | Accept | Phases 4, 5 |
| 13 | Scheduler/DB drift on reschedule; `UnScheduleByVendor(...,0)` wipes all | Medium | Accept | Phase 3 |
| 14 | No audit trail, no caps, undocumented coverage gaps | Medium | Accept | Phases 1, 2, 4, 5, 6 |
| 15 | Dead-code PR order, stop-key rename churn, #24197 coupling | Medium | Accept | plan.md, Phases 2, 3 |

Fact-check fixes: the test harness is `htesting.Suite` (`src/testing/suite.go:48`), and preheat's doublestar use is at `filter.go:179-181`. Reviewer fact checks: 34 claims checked, 28 verified, 2 failed (both fixed), 4 unverified (external GitHub state).

### Whole-Plan Consistency Sweep
- Files reread: plan.md and phase-01 through phase-06
- Decision deltas checked: 9 (matcher package, RBAC resource, retention 1, PR mapping, stop key kept, scanner check scope, fail-closed semantics, untagged handling, #24197 gate)
- Reconciled stale references: 5 (PR numbering in Phases 5 and 6, effort total, D1/D4 text, the #24197 dependency line)
- Unresolved contradictions: 0

## Validation Log

### Session 1 — 2026-12-01
**Verification results.** Tier: Full (6 phases). The red-team reviewers checked 34 claims: 28 verified, 2 failed (both fixed), 4 unverified because they concern external GitHub state. Spot-checked again in session: `base_controller.go:1077-1082` (a missing task gives Error status), `sweep_manager.go:122-173` (no report awareness), `known_jobs.go:62` (SCAN_ALL retention 1), `VERSION` v2.17.0, latest migration `0190_2.16.0`. Failed: 0 outstanding.

**Questions asked:** 4

| # | Decision | Answer | Propagated to |
|---|----------|--------|---------------|
| 1 | Legacy Scan All end state | Keep separate; ask maintainers about the long term | plan D2, Phase 1 open issues (already consistent) |
| 2 | RBAC for the policy API | New admin-only `scan-policy` resource, not robot-assignable | plan D1, Phase 4 (already consistent) |
| 3 | Execution sweeping | Report-aware, `SCAN_POLICY` only, retention 1; `SCAN_ALL` raised as an open issue | Phase 3 (already consistent), Phase 1 open issues |
| 4 | Publishing | Push the plan branch to fork `beobeodev/harbor` only; nothing posted upstream | Handoff |

### Whole-Plan Consistency Sweep
- Files reread: plan.md and phase-01 through phase-06
- Decision deltas checked: 4. Reconciled stale references: 3 (unresolved questions 1, 2 and 4 now record the user's decisions). Unresolved contradictions: 0.

**Recommendation:** proceed. Start with Phase 1 (proposal). Phases 2-6 stay blocked on maintainer approval.

