---
phase: 3
title: "Controller, scheduler and policy enforcement"
status: pending
priority: P1
effort: "5d"
dependencies: [2]
---

# Phase 3: Controller, scheduler and policy enforcement

## Goal
Run scan policies safely. That means:
- scheduling them with cron
- enumerating only matching artifacts, failing closed
- tracking executions per policy
- guarding against overlapping runs
- supporting stop and delete without corrupting report status

This is part of the backend PR (Phases 2-4).

## Gate
Check goharbor/harbor#24197 ("Scan all bulk queue"), which rewrites `startScanAll` (`src/controller/scan/base_controller.go:464-572`). Phase 3 starts only after that PR is merged or closed. If it is still open when Phase 1 is approved, coordinate with its author and build on its branch.
<!-- Red Team: #24197 gate — 2026-12-01 -->

## Package ownership (avoids import cycles)
- `pkg/scan/policy` (Phase 2) holds the model, DAO, manager and matcher. It is a leaf package.
- `controller/scan` gains a generic `ScanArtifacts(ctx, vendorType string, vendorID int64, trigger string, query *q.Query, match func(*ar.Artifact) bool, extra map[string]any) (int64, error)`. It never imports policy packages.
- `controller/scan/policy` (new) is the single owner of policy CRUD, scheduling, the callback (`ScanPolicyCallback = "scanPolicy"`, registered in its own `init`), execute, list/get/stop executions, and delete. It imports `controller/scan` and `pkg/scan/policy`, and nothing imports it except handlers.
<!-- Red Team: import cycle fix — 2026-12-01 -->

## Files to Create / Modify
- Modify: `src/jobservice/job/known_jobs.go`: add `ScanPolicyVendorType = "SCAN_POLICY"`, and a sweeper entry `SCAN_POLICY_EXECUTION_RETENTION_COUNT` with default 1 (same as `SCAN_ALL`, line 62).
- Modify: `src/controller/scan/base_controller.go`:
  - Extract the body of `startScanAll` into `scanArtifacts(ctx, executionID, query, match)`, with one iterator, one summary and one finalization.
  - Legacy `startScanAll` calls it with `query=nil` and `match=nil`, so behavior is unchanged: the nil query keeps accessories included (`src/pkg/artifact/dao/dao.go:468-474`).
  - Keep `scanAllStoppedKey` as is; it is reused for policy executions, since execution IDs are globally unique.
  - Add `ScanArtifacts`, which creates the execution with the given vendor and extra attrs.
<!-- Red Team: stop-key rename dropped; accessory parity — 2026-12-01 -->
- Modify: `src/controller/artifact/helper.go`: add an iterator variant that reports list errors (for example `IteratorWithErr` returning `(<-chan *Artifact, <-chan error)`). `scanArtifacts` marks the execution Error on any list error instead of "no artifact found" Success. The legacy path switches to it too; this is the only intended behavior change, and the PR calls it out.
<!-- Red Team: iterator error swallowed (helper.go:36-39) — 2026-12-01 -->
- Modify: `src/controller/scan/controller.go`: add `ScanArtifacts` to the interface, and regenerate `src/testing/controller/scan/controller.go` (mockery, `src/.mockery.yaml:43-47`).
- Modify: `src/controller/scan/callback.go`: add `RegisterTaskStatusChangePostFunc(job.ScanPolicyVendorType, scanTaskStatusChange)` next to line 53.
- Create: `src/controller/scan/policy/controller.go`, `callback.go` and tests.
- Modify: `src/pkg/task/sweep_manager.go`: report-aware sweeping for `SCAN_POLICY`, and for `SCAN_ALL` if the maintainers agree. Exclude tasks whose report UUIDs (task `extra_attrs`) still exist in `scan_report` or `sbom_report`. Then old executions can be deleted without flipping report status to Error (`base_controller.go:1077-1082`).
<!-- Red Team: sweeper corrupts report status — 2026-12-01 -->

## Tasks & Steps
1. **Matcher application.** `controller/scan/policy` builds `query` and `match` from `pkg/scan/policy`.
   - Resolve the repository pattern to a repository ID list first (repositories are far fewer than artifacts), then push it down as an OR-list.
   - Tag matching loads tags per page in batch, not per artifact. If tag loading fails, the run is marked Error rather than the artifact being skipped silently (`src/controller/artifact/controller.go:772-782`).
<!-- Red Team: scale — 2026-12-01 -->
2. **Scheduling.**
   - Create or enable: `scheduler.Schedule(ctx, ScanPolicyVendorType, policy.ID, "", cron, ScanPolicyCallback, {policy_id, operator}, nil)`.
   - Delete, disable or switch to manual: `UnScheduleByVendor(ctx, ScanPolicyVendorType, policy.ID)`, asserting `policy.ID > 0` first. An ID of 0 would wipe every policy's schedule (`src/pkg/scheduler/scheduler.go:234-251`).
   - Cron change: run the DB update and the unschedule/reschedule in one ORM transaction, and roll back the policy row if `Schedule` fails. Do not copy preheat's "no rollback" behavior (`src/controller/p2p/preheat/controller.go:419-441`).
<!-- Red Team: scheduler/DB drift — 2026-12-01 -->
3. **Fail closed on missing references.**
   - Before each run, resolve `ProjectIDs` and `LabelIDs`.
   - If some IDs are gone, scan the remaining ones and record a warning and `missing_refs` in the summary.
   - If every ID in a non-empty list is gone, mark the execution Error ("all referenced projects/labels deleted") and set `enabled=false`, so the policy is disabled and its schedule removed. Never fall back to "all projects".
<!-- Red Team: scope widening (Critical) — 2026-12-01 -->
4. **Callback guards.** The callback no-ops (with a log line) when:
   - the policy is missing,
   - `enabled=false`,
   - `trigger.type != scheduled`, or
   - a run of this policy is already in progress.
5. **Concurrency.**
   - A per-policy Redis lock (`SETNX scan_policy:%d:running`, TTL refreshed while running) covers both cron and manual runs.
   - Run-now returns 409 while the lock is held.
   - The 409 check ignores `Running` executions that have zero tasks and are older than 30 minutes. These are left over from a core restart (`src/pkg/task/dao/execution.go:266-269`). Stop can force-finish them.
<!-- Red Team: overlap + interrupted runs — 2026-12-01 -->
6. **Delete and disable.**
   - If a run is active, delete returns 409 unless `?force=true`, which sets the stop flag and calls `execMgr.Stop` first.
   - Executions of deleted policies are left to the report-aware sweeper. Do not call preheat-style `deleteExecs` (`src/controller/p2p/preheat/controller.go:459`).
<!-- Red Team: delete lifecycle leak — 2026-12-01 -->
7. **Execution ownership.** `GetExecution` and `StopExecution` take `(policyID, executionID)` and return NotFound unless `exec.VendorType == SCAN_POLICY && exec.VendorID == policyID`. This mirrors preheat (`src/server/v2.0/handler/preheat.go:848-868`).
<!-- Red Team: IDOR — 2026-12-01 -->
8. **Unit tests:**
   - fail-closed references
   - scheduling lifecycle: create, update cron, update cron with a failing `Schedule` (verify rollback), disable, delete, and the `ID=0` guard
   - callback guards
   - the concurrency lock and the stale-execution rule
   - an ownership mismatch returns NotFound
   - the report-aware sweeper keeps tasks that still own a report
   - an iterator error marks the execution Error
   - legacy `ScanAll` regression: same summary for the same data

## Verification
- `cd src && go test ./controller/scan/... ./pkg/scan/... ./pkg/task/... ./controller/artifact/... ./jobservice/job/...`
- The existing tests in `src/controller/scan/base_controller_test.go` (including those using `scanAllStoppedKey` at lines 642, 682 and 687) pass unchanged.
- `make go_check` passes.

## Risks
- The extraction could regress legacy scan-all. Mitigation: a behavior-preserving extraction commit first, keeping the existing tests green, then the policy code.
- Changing the report-aware sweeper affects every scan vendor. Mitigation: scope it to `SCAN_POLICY` by default, and ask maintainers before applying it to `SCAN_ALL`.
