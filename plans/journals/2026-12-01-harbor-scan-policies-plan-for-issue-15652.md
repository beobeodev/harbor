---
title: Harbor scan policies plan for issue 15652
date: 2026-12-01
summary: Planned policy-based selective scanning for Harbor; red team caught an import cycle and fail-open scope widening
---

# Harbor scan policies plan for issue 15652

## What happened
The inputs were goharbor/community#267 and goharbor/harbor#22392, which tried to add an `X-Scan-All-Scope` header. A maintainer rejected that approach ("do it right in policy fashion, with backwards compatibility"), and #22392 was closed as stale. The underlying issue, #22266, is a duplicate of #15652. The user has read-only access upstream, so I forked and cloned harbor and community to beobeodev and planned a fresh contribution against #15652.

The plan is at `plans/261201-0331-harbor-scan-policies/`: 6 phases, about 20 days. Phase 1 is a community proposal, and it gates all implementation. Phases 2-4 ship as one backend PR, Phase 5 is the portal PR, and Phase 6 is e2e tests and docs.

## Red team (15 accepted)
- Critical: the planned `controller/scan` ↔ `controller/scan/policy` layout is an import cycle. Fixed with a leaf matcher in `pkg/scan/policy`.
- Critical: pruning deleted project IDs turned an empty list into "all projects". Filters now fail closed and the policy is auto-disabled.
- High, verified: the sweeper deletes tasks that still own a report, and `assembleReports` then sets the status to Error (`src/controller/scan/base_controller.go:1077-1082`; `src/pkg/task/sweep_manager.go:122-173` has no report awareness). Fix: a report-aware sweep with retention 1.
- Also: the execution IDOR, RBAC widening, the doublestar `untagged=true` default, and the #24197 overlap, which is now a gate for Phase 3.

## Decisions (user)
- Keep legacy Scan All separate.
- A new admin-only `scan-policy` RBAC resource.
- Report-aware sweeping for `SCAN_POLICY` only.
- Push only to the fork branch `plan/issue-15652-scan-policies`; nothing posted upstream.

## Next steps
Draft `community/proposals/new/scan-policies.md` with mockups and a diagram, then open the proposal PR after the user reviews it.

> Historical work record — not durable authority. Prefer docs/specs/ADRs for current decisions.
