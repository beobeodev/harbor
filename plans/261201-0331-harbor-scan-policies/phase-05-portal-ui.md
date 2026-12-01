---
phase: 5
title: "Portal UI"
status: pending
priority: P2
effort: "5d"
dependencies: [4]
---

# Phase 5: Portal UI

## Goal
Let admins manage scan policies and watch their executions under Interrogation Services > Vulnerability (upstream PR 2, after the backend PR for Phases 2-4 merges).

## Files to Create / Modify
- Modify: `src/portal/src/app/base/left-side-nav/interrogation-services/vulnerability/vulnerability-config.component.{html,ts}`: keep the legacy "Scan all" schedule block unchanged and add a "Scan policies" section below it.
- Create: `src/portal/src/app/base/left-side-nav/interrogation-services/vulnerability/scan-policy/`
  - `scan-policy-list.component.*`: Clarity datagrid with name, filter summary, trigger, enabled toggle, last execution status, and actions (edit, run now, stop, delete)
  - `scan-policy-modal.component.*`: form with name, description, a project multi-select (existing project list API), repository pattern, tag pattern, a label multi-select (global labels), pushed/pulled within days, trigger type, a cron editor (reuse `src/portal/src/app/shared/components/cron-schedule/`), and enabled
  - `scan-policy-executions.component.*`: execution list with status, trigger, start/end, and summary counts; stop button
- Modify: `src/portal/src/app/base/left-side-nav/interrogation-services/interrogation-services.module.ts`: declare the components.
- Modify: `src/portal/src/i18n/lang/*.json` (10 files): new `SCAN_POLICY.*` keys. English text in all non-English files is acceptable for a first pass, following Harbor practice.
- Uses the generated `ng-swagger-gen` client from Phase 4's swagger (no hand-written HTTP service).

## Tasks & Steps
1. Follow the Phase 1 mockups. Reuse existing confirmation dialogs and error handling (`MessageHandlerService`).
2. When no default scanner is configured, show a hint and disable "run now" and enabling. List, disable and delete must stay usable so admins can clean up.
3. Validate the form client-side, mirroring the backend caps: required name, days between 0 and 3650, at most 100 projects and 20 labels, valid cron (from the shared component).
4. Show inline warnings when:
   - a tag filter is set ("untagged artifacts are not scanned"), or
   - `pulled_within_days` is set while pull-time updates are disabled in system config.
5. Show `missing_refs` and the auto-disabled state in the policy list and the execution detail.
6. Delete while running shows a confirmation for stop-and-delete (`force`).
<!-- Red Team: UI reflects scanner-check, caps, coverage gaps, fail-closed — 2026-12-01 -->
7. Specs: `*.spec.ts` for each component (create, edit, validation, run, stop, delete flows) with mocked services.

## Verification
- `cd src/portal && npm ci && npm run lint && npm run test -- --watch=false && npm run build` (confirm exact script names in `package.json` at implementation time)
- Manual check against a local Harbor: create a policy scoped to one project, run it, and confirm that only that project's artifacts get scanned.

## Risks
- The i18n key sweep across 10 files is easy to miss. Mitigation: a quick script to diff key sets before the PR.
- Large project or label lists. Mitigation: use a server-side search for the project picker, as other Harbor pickers do.
