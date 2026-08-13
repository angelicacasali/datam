# Migration State Board

THE authoritative record of where this migration is. Every command reads
this file FIRST and updates it at every checkpoint. If Claude crashes,
/resume rebuilds position from this file + git log. Keep entries terse —
pointers to artifacts, never content.

## Phase status
| Phase | Status | Gate | Artifact |
|-------|--------|------|----------|
| 0 triage   | NOT_STARTED | Gate 0: pending | migration-artifacts/REPO_TRIAGE.md |
| 1 map      | NOT_STARTED | Gate A: pending | migration-artifacts/SYSTEM_MAP.md |
| 2 specs    | NOT_STARTED | Gate B: per module below | specs/ |
| 2.5 design | NOT_STARTED | Gate B2: pending | DOMAIN_MODEL.md |
| 3 oracle   | NOT_STARTED | Gate C: pending | DATA_MAP.md, golden/, harness/ |
| 4 modules  | NOT_STARTED | Gate D: per module below | per-module reports |
| 5 e2e      | NOT_STARTED | Final: pending | E2E report |

## Module board
(One row per module once Gate A defines the list.)
| Module | Spec | GateB | Migrate | Audit | Review | Attack | Grade | GateD |
|--------|------|-------|---------|-------|--------|--------|-------|-------|

Statuses: NOT_STARTED / IN_PROGRESS(step) / BLOCKED(reason) / DONE

## In flight right now
- Command:
- Step within it:
- Next action if interrupted:

## Waiting on human
- (gate decisions pending, with what's needed)

## Waiting on legacy team
- (question batch sent date, what it blocks)

## Log (newest first, one line each)
- <date> init
