---
phase: 4
title: "REST API and RBAC"
status: pending
priority: P1
effort: "3d"
dependencies: [3]
---

# Phase 4: REST API and RBAC

## Goal
Expose scan policies and their executions through the v2.0 API. Policies are admin-only, and existing robot permissions do not change. This completes the backend PR (Phases 2-4).

## Files to Create / Modify
- Modify: `api/v2.0/swagger.yaml`. Add a new tag `scanPolicy` and definitions `ScanPolicy`, `ScanPolicyFilters` and `ScanPolicyTrigger`. Paths are tentative and get finalized in Phase 1:
  - `GET|POST /system/scanPolicies`
  - `GET|PUT|DELETE /system/scanPolicies/{policy_id}` (DELETE takes optional `force`)
  - `POST|GET /system/scanPolicies/{policy_id}/executions` (run now, list)
  - `GET|PATCH /system/scanPolicies/{policy_id}/executions/{execution_id}` (detail; stop via PATCH `{status: Stopped}`, mirroring preheat `StopExecution` at swagger.yaml:2429-2461)
- Run `make gen_apis`. Then create `src/server/v2.0/handler/scan_policy.go` and `scan_policy_test.go`, and register them in `src/server/v2.0/handler/handler.go`.
- Modify: `src/common/rbac/const.go`. Add a system resource `ResourceScanPolicy = Resource("scan-policy")`, granted to system admins in `src/common/rbac/system/policies.go` (next to lines 70-74). Do **not** add it to the robot-assignable list (`const.go:201-204`), and do not change the existing `scan-all` robot actions. The final resource choice is recorded in the Phase 1 proposal.
<!-- Red Team: RBAC privilege widening — 2026-12-01 -->
- Create: an audit-log resolver for `scan_policy` create, update and delete. Follow the `src/pkg/auditext/event/` pattern (`RegisterResolver`, `src/controller/event/metadata/commonevent/model.go:41`).
<!-- Red Team: audit trail — 2026-12-01 -->

## Tasks & Steps
1. Access checks: every handler calls `RequireSystemAccess(ctx, rbac.ResourceScanPolicy, action)`.
   - The default-scanner check (`requireScanEnabled` logic, `scan_all.go:291-309`, re-implemented as a shared helper) applies only to run-now and to create or update calls that set `enabled=true` with a scheduled trigger.
   - List, get, disable and delete work without a scanner.
<!-- Red Team: scanner check blocks recovery — 2026-12-01 -->
2. Status codes:
   - Name conflict → 409. Validation or cap exceeded → 400. Missing policy → 404.
   - Execution not owned by the policy → 404.
   - Run-now while the policy lock is held → 409.
   - Delete with an active run and no `force` → 409.
3. Pagination and `q` query support on the list endpoints (fuzzy name match), using `BuildQuery` (`src/server/v2.0/handler/base.go:164`).
4. Pass the operator from the security context into the controller and the audit event.
5. Handler unit tests use generated mocks (pattern: `src/server/v2.0/handler/scan_all_test.go`). They include:
   - a negative test that uses an execution ID from another vendor or policy
   - a non-admin robot denied
   - list and delete working with no default scanner

## Verification
- `make gen_apis` produces no diff after the commit.
- `cd src && go test ./server/v2.0/handler/... ./common/rbac/... ./pkg/auditext/...`
- A manual curl smoke test against a local dev Harbor: create, list, run, stop, foreign-execution 404, and delete.

## Risks
- API names may churn in review. Mitigation: freeze names in the Phase 1 proposal.
- A new RBAC resource can affect the permission UI and `tests/apitests/python/test_system_permission.py:353`. Because the resource is not robot-assignable, the robot matrix is unchanged; confirm this in review.
