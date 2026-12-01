---
phase: 2
title: "Data model and DB migration"
status: in-progress
priority: P1
effort: "2d"
dependencies: [1]
---

# Phase 2: Data model and DB migration

## Goal
Persist scan policies with a model, DAO, manager and a pure filter matcher in one leaf package. This is the first commit series of the backend PR; Phases 2-4 ship together so that no merged code is unreachable.
<!-- Red Team: PR sequencing (Phases 2-4 = one backend PR) — 2026-12-01 -->

## Files to Create / Modify
- Create: `make/migrations/postgresql/0200_2.17.0_schema.up.sql`. Check `main` at implementation time: if a v2.17 file already exists, append to it, and rebase the number at merge.
- Create: `src/pkg/scan/policy/model/policy.go`: the `Policy` struct (orm table `scan_policy`), `Filters`, `Trigger`, `Validate()`, and JSON encode/decode for `filters`/`trigger` (mirror `src/pkg/p2p/preheat/models/policy/policy.go:60-135`).
- Create: `src/pkg/scan/policy/matcher.go`, `matcher_test.go`: build the artifact `*q.Query` (SQL pushdown) and the in-memory predicate from `Filters`. This is a leaf package that imports only `pkg/*` and `lib/*`, never `controller/*`.
<!-- Red Team: import cycle fix (matcher moved out of controller/scan/policy) — 2026-12-01 -->
- Create: `src/pkg/scan/policy/dao/dao.go`, `dao_test.go`: Create, Get, GetByName, Update, Delete, List, Count.
- Create: `src/pkg/scan/policy/manager.go`, `manager_test.go`: `Mgr` default instance.
- Modify: `src/.mockery.yaml`, then run `make gen_mocks` for the manager mock.

## Tasks & Steps
1. Migration:
   ```sql
   CREATE TABLE IF NOT EXISTS scan_policy (
     id SERIAL PRIMARY KEY,
     name varchar(255) NOT NULL UNIQUE,
     description text,
     enabled boolean NOT NULL DEFAULT true,
     filters varchar(4096),
     trigger varchar(1024),
     creator varchar(255),
     creation_time timestamp DEFAULT CURRENT_TIMESTAMP,
     update_time timestamp DEFAULT CURRENT_TIMESTAMP
   );
   ```
2. The `Filters` struct has `ProjectIDs []int64`, `Repository string`, `Tag string`, `LabelIDs []int64`, `PushedWithinDays int` and `PulledWithinDays int`.
   - A nil or empty list, or a zero value, means "no constraint".
   - A list that was non-empty when saved must never fail open at run time (see Phase 3 step 3).
3. The `Trigger` struct has `Type` (`manual` or `scheduled`) and `Cron string`.
4. `Validate()` rejects:
   - an empty name
   - negative day values, or day values above 3650
   - invalid doublestar patterns
   - more than 100 `ProjectIDs` or more than 20 `LabelIDs`
   - `scheduled` without a valid cron (`utils.ValidateCronString`, `src/common/utils/utils.go:351`)
   - a `Type` outside the enum
5. The controller enforces a cap on the number of policies (for example 100) in Phase 3. Proposal open issue: a minimum cron interval.
<!-- Red Team: resource caps — 2026-12-01 -->
6. Matcher semantics:
   - The tag filter uses `github.com/bmatcuk/doublestar` `Match` directly, not the selector decoration whose default is `untagged=true` (`src/lib/selector/selectors/doublestar/selector.go:104-117`).
   - With a tag filter set, untagged artifacts are excluded.
   - `PushTime` and `PullTime` are pushed down to SQL with `q.NewRange` (`src/lib/q/query.go:109`; the ORM handles it at `src/lib/orm/query.go:205`).
   - `ProjectIDs` is pushed down as an OR-list, and `LabelIDs` as an AndList (`src/pkg/artifact/dao/dao.go:438-470`).
   - Unit-test each filter and combinations: tagged vs untagged, time edges, and doublestar edge cases.
<!-- Red Team: untagged default + pull_time pushdown — 2026-12-01 -->
7. Register the model with the ORM (`orm.RegisterModel`) in `init`.
8. DAO tests use the `htesting.Suite` DB harness (`src/testing/suite.go:48`).
<!-- Red Team: fact-check fix (test harness pattern) — 2026-12-01 -->

## Verification
- `cd src && go test ./pkg/scan/policy/...` (DAO tests need the Postgres test environment).
- The migration applies twice on a fresh DB without error. `make go_check` passes.

## Risks
- The migration number may conflict with other in-flight PRs. Mitigation: rebase just before merge and use whatever file the maintainers choose.
- Downgrade: Harbor ships no down migrations. After a downgrade, `SCAN_POLICY` schedule rows would keep firing an unregistered callback. Document the cleanup SQL (`DELETE FROM schedule WHERE vendor_type='SCAN_POLICY'`) in the proposal and the docs.
- DB rule: back up before applying the migration on any non-ephemeral DB.

## Progress (2026-12-01)
- [x] Implemented on `beobeodev/harbor:feat/scan-policy-backend` (commit `4c404ac0e`, DCO signed, author Duc Nguyen):
  - migration `0200_2.17.0_schema.up.sql`
  - `pkg/scan/policy/model` (validation, caps, encode/decode)
  - `pkg/scan/policy/matcher.go` (SQL pushdown, untagged excluded, fail closed)
  - DAO and manager
- [x] `go test ./pkg/scan/policy/ ./pkg/scan/policy/model/` passes, `go vet` passes, and `golangci-lint` v2.14.0 reports 0 issues.
- [ ] DAO DB tests (`pkg/scan/policy/dao`) have not run locally: there is no Postgres, because OrbStack is not running. They compile, and will run in CI or after the test DB is started.
- [ ] Mockery mock for `Manager`: add with the Phase 3 controller, which consumes it.

