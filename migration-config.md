# Migration Config

Ground truth for all agents. Update as answers arrive.

## Source
- Legacy repos: <paths of cloned repos — Phase 0 narrows to the relevant set>
- Legacy language: Java (version: <fill after triage>)
- Build tool: <fill after triage>

## Target
- Java 21, Maven, company internal Spring wrapper framework, JUnit 5
- Wrapper reference material (REQUIRED before any /migrate):
  - Wrapper docs location: <fill>
  - Golden example repo (an existing service using the wrapper
    idiomatically): <fill — the migrator patterns its code on this>
- Repo/module layout conventions: <your LOB standards>
- Libraries to standardize on: <e.g., MapStruct, Lombok policy>
- Banned: <e.g., legacy internal frameworks, java.util.Date in new code>

## Oracle data (CSV)
- Location: <path to CSV files>
- Nature: full copy of legacy DB — inputs AND app-computed outputs
- File → table mapping: <fill; data-cartographer verifies>
- Known output tables (computed allocations/results): <fill if known>
- Snapshot consistency: <data-cartographer grades this>

## Parity target
- The thing that must match: computed rows in tables (allocations/results)
- Numeric tolerance: <e.g., exact for BigDecimal currency; abs <= 0.005 for
  derived percentages> — REQUIRED before Gate C
- Rounding rule of record: <e.g., HALF_EVEN, scale 2>
- Test clock: <fixed instant + timezone>
- Row ordering: <significant? tie-break/sort-before-compare rules>

## External data risk (UNRESOLVED — top priority)
- Does the backend call external services whose responses feed
  calculations? UNKNOWN. Archaeologist resolves at Phase 1.
- If yes: where are those values captured? (often snapshotted into the
  app's own tables — check the dump first)

## UI handoff
- UI is rebuilt separately by other agents. This backend owns
  `contract/openapi.yaml`. Business rules found in the legacy UI layer are
  specced into BACKEND modules.

## LOB scope changes
- Behavior that must change for this LOB: <each = DIVERGENCE_LOG entry>
- Features to drop: <fill at Gate A from dead-code findings>

## Communication
- Legacy team access: limited/slow. Batch questions via
  QUESTIONS_FOR_LEGACY_TEAM.md. Early asks worth making: existing docs/
  runbooks; confirm which repo is the app.

## Domain invariants (for property-based tests)
Properties that must hold for ANY input, not just dump rows. Fill with the
business; the harness-builder encodes them in jqwik. Examples to adapt:
- Allocation weights per proposal sum to 100% within <tolerance>
- No negative units/quantities in outputs
- Output totals reconcile to input totals within <tolerance>
- Every output row traces to at least one input row (no orphans)

## CTO rubric
The cto-grader uses EXACTLY these categories if filled; else its defaults.
Get the real categories/tool the CTO uses and paste them here — grading
against the actual rubric beats guessing it.
- Categories: <fill>
- Minimum grade: A- in every category (hard rule)
- Known automated checkers the CTO runs (linters, SAST, etc.): <fill —
  the code-reviewer should run the same ones locally>
