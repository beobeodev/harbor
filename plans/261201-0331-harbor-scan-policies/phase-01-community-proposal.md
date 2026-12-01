---
phase: 1
title: "Community proposal and maintainer alignment"
status: in-progress
priority: P1
effort: "3d"
dependencies: []
---

# Phase 1: Community proposal and maintainer alignment

## Goal
Get maintainers to accept a scan-policy design proposal in goharbor/community before writing any Harbor code.

## Context
- Maintainers require a proposal for large changes (stonezdj on harbor#22392, 2025-09-29).
- Vad1mo asked for "policy fashion, with backwards compatibility" plus UI mockups and diagrams (community#267, 2026-01-09).
- Template: `community/proposals/TEMPLATE.md` (Abstract, Background, Proposal, Non-Goals, Rationale, Compatibility, Implementation, Open issues). New proposals go in `proposals/new/`. Structural examples: `proposals/new/sbom_gen_scan.md`, `proposals/p2p_preheat_proposal.md`.

## Files to Create / Modify
- Create: `community/proposals/new/scan-policies.md` (in the `beobeodev/community` fork, branch `proposal/scan-policies`)
- Create: `community/proposals/new/images/scan-policies/` with UI mockups (PNG) and an architecture or sequence diagram (PNG or Mermaid)

## Tasks & Steps
1. Write the proposal from `plan.md` decisions D1-D5. Include:
   - Policy model (name, description, enabled, filters, trigger).
   - Filter semantics:
     - Project IDs: unset means all projects. A saved non-empty list never widens. If every referenced project or label is deleted, the run fails and the policy is auto-disabled.
     - Repository doublestar pattern.
     - Tag doublestar pattern: an artifact matches if any of its tags matches. Untagged artifacts are excluded when a tag filter is set.
     - Label IDs: AND semantics.
     - `pushed_within_days` and `pulled_within_days`.
   - Trigger types (`manual`, `scheduled` + cron).
   - Caps on list sizes, day values and policy count.
   - API sketch.
   - RBAC: a new admin-only `scan-policy` system resource; existing `scan-all` robot grants unchanged.
   - Audit logging.
   - Execution, stop and delete semantics: ownership-checked executions, one run per policy at a time, delete returns 409 while running unless `force`.
   - Overlap between policies: artifacts already being scanned are counted as `conflict`, which is existing behavior.
   - Report-aware execution sweeping, retention 1 per policy.
<!-- Red Team: proposal reflects accepted fixes — 2026-12-01 -->
   - Coverage gaps admins must know:
     - Untagged artifacts are excluded when a tag filter is set.
     - `pulled_within_days` matches nothing when `pull_time_update_disable` is on (`src/lib/config/userconfig.go:237`).
     - Accessories are excluded from policy runs but included in legacy Scan All (`src/pkg/artifact/dao/dao.go:468-474`).
   - Downgrade note: the cleanup SQL for `SCAN_POLICY` schedules.
2. In Background, credit prior art: issues #15652, #22266 and #12140, community#267 (header approach, superseded), and community#212 (continuous scanning, orthogonal).
3. Add Compatibility: legacy `/system/scanAll/*` is untouched, a new table is added with no data migration, and older clients are unaffected.
4. Add mockups: policy list on Interrogation Services > Vulnerability, the create/edit modal, and the execution list. Add a sequence diagram (cron → scheduler callback → controller → filtered iterator → scan jobs).
5. In Open issues, list:
   - the legacy-schedule end state (plan question 1)
   - API naming
   - a new `scan-policy` resource vs reusing `scan-all`
   - a minimum cron interval
   - whether report-aware sweeping should also cover `SCAN_ALL`
   - the bulk-queue interaction (harbor#24197)
   - a possible future scope (project admins, CVE-age filters)
6. Open the PR against goharbor/community. Comment on harbor#15652 linking it, after the user approves posting. Ask to add it to the community meeting agenda.
7. Apply review feedback, and update this plan's phases when the design changes.

## Verification
- `markdownlint` or visual review of the rendered proposal on GitHub.
- Exit criterion: a maintainer approval, a merge, or explicit approval recorded on the PR. Phases 2-6 must not start before this. If maintainers ask for a different direction, revise the plan and re-run validation.

## Risks
- The review may stall, as community#267 and #212 did. Mitigation: raise it at the community meeting and ping the area/vulnerability-scan maintainers.
- The original author of community#267 may object. Mitigation: credit them explicitly and invite them to co-author or review.

## Progress (2026-12-01)
- [x] Steps 1-5: the proposal is written in `proposals/new/scan-policies.md`, with SVG mockups in `proposals/new/images/scan-policies/` and a Mermaid sequence diagram. Every factual claim was checked against harbor `main` @3cc8b5c16.
- [x] Committed with DCO sign-off (`2ada8fd`) and pushed to fork branch `beobeodev/community:proposal/scan-policies`.
- [x] Step 6: opened goharbor/community#303 and posted a review request mentioning @Vad1mo and @stonezdj. User decision: upstream artifacts do not reference harbor#15652 or the earlier attempt (#267/#22392). The proposal was amended and the #15652 comment dropped.
- [ ] Community-meeting agenda slot (optional, if review stalls).
- [ ] Step 7: maintainer review loop. User chose to implement in parallel (option B); code PRs open only after or alongside approval.

