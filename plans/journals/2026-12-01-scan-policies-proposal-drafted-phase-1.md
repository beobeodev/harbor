---
title: Scan policies proposal drafted (phase 1)
date: 2026-12-01
summary: Wrote the Harbor scan-policies community proposal with mockups and pushed it to the fork; upstream PR pending user confirmation
---

# Scan policies proposal drafted (phase 1)

## What happened
I wrote `proposals/new/scan-policies.md` in the beobeodev/community fork, on branch `proposal/scan-policies` (commit 2ada8fd, DCO signed). It follows the repo template and covers:
- filters (fail closed on deleted references)
- triggers and executions (per-policy lock, report-aware sweep)
- a draft API with an ownership check
- a new admin-only `scan-policy` RBAC resource
- audit logging, the UI, coverage gaps, compatibility including downgrade cleanup SQL, and 7 open issues for maintainers

The mockups are hand-written SVGs, checked by rendering with headless Chrome. That caught a column overlap and a missing D legend, both fixed. Claims were verified against harbor main: the `pull_time_update_disable` key, `setAccessoryQuery` skipping a nil query, and `ValidateCronString` requiring seconds to be 0.

## Next steps
Open the PR against goharbor/community and comment on harbor#15652 once the user confirms. Phases 2-6 stay blocked until maintainers approve.

> Historical work record — not durable authority. Prefer docs/specs/ADRs for current decisions.
