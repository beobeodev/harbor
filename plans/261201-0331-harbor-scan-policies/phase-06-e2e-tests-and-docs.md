---
phase: 6
title: "E2E tests and docs"
status: pending
priority: P2
effort: "2d"
dependencies: [4, 5]
---

# Phase 6: E2E tests and docs

## Goal
Prove end-to-end behavior in Harbor's API test suite and document the feature for admins (upstream PR 3, plus a goharbor/website docs PR).

## Files to Create / Modify
- Create: `tests/apitests/python/test_system_level_scan_policy.py`. Model it on `test_system_level_scan_all.py` and `test_system_level_stop_scan_all.py`.
- Create or modify: `tests/apitests/python/library/scan_policy.py` (client helper, generated from the v2 python client)
- Modify: the CI test lists that enumerate apitests (find the runner that references `test_system_level_scan_all`)
- Docs: a PR to goharbor/website (`docs/administration/vulnerability-scanning/`) describing scan policies, filters, the cron trigger and how they relate to legacy Scan All. Fork goharbor/website at that time.

## Tasks & Steps
1. API e2e:
   - Push images to two projects.
   - Create a policy scoped to project A with a tag pattern.
   - Run it, wait for the execution, and assert that A's matching artifacts have reports while project B's are unscanned.
   - Stop-execution test.
   - Disable test: run-now still works and the schedule is removed.
   - Fail-closed test: delete project A, run the policy, and assert the execution is Error, the policy is auto-disabled, and project B is still unscanned.
   - Ownership test: stopping a foreign execution ID through the policy path returns 404.
   - Permission test: a system robot holding `scan-all` permissions gets 403 on the policy endpoints.
<!-- Red Team: e2e covers fail-closed, IDOR, RBAC — 2026-12-01 -->
2. Regression: the existing scan-all apitests and `tests/apitests/python/test_system_permission.py` pass unchanged.
3. Optional, only if maintainers ask: a Playwright UI test, following the ongoing migration (harbor#22791).
4. Docs:
   - Add screenshots from Phase 5 and an API example for the policy JSON.
   - Document the coverage gaps (untagged artifacts, pull time disabled, accessories), the fail-closed behavior, and the downgrade cleanup SQL.

## Verification
- Run the new apitest against a local Harbor with Trivy enabled (`make install` dev stack) and confirm it passes.
- The docs PR renders correctly in the website preview.

## Risks
- E2E flakiness from scan timing. Mitigation: poll execution status with a timeout, as existing scan-all tests do.
