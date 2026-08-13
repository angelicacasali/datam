# Backend Migration Workflow

Porting a legacy Java monolith (from another LOB) into a modern Spring Boot
backend, with behavioral parity proven against a CSV oracle (a full copy of
the legacy app's database, including its computed outputs).

Scope: BACKEND ONLY. The UI is being rebuilt separately. This project must
publish/maintain the API contract (`contract/openapi.yaml`) that the UI
effort consumes.

## Non-negotiable principles

1. **No oracle, no done.** Nothing passes without a parity check against
   golden data derived from the CSV dump.
2. **Spec-driven.** The migrator implements from approved specs, never by
   translating legacy source. Spec gaps become questions, not guesses.
3. **Separation of duties.** The migrator never judges its own diffs. The
   parity-auditor runs independently and re-runs everything itself.
4. **Citations or it didn't happen.** Every business rule in a spec cites
   legacy `File.java:lines`. Uncited rules are treated as hallucinated.
5. **Preserve now, fix later.** Legacy quirks are reproduced by default.
   Intentional changes exist ONLY as human-approved DIVERGENCE_LOG.md
   entries.
6. **Unexplained diff = blocked module.** Every parity diff gets classified
   before a module can pass.
7. **Protected artifacts.** Approved specs, `golden/`, and
   `harness/parity-policy/` are read-only during migration (enforced via
   .claude/settings.json deny rules). Never weaken a tolerance or edit a
   golden file to get green.
8. **Questions are expensive.** The legacy team responds slowly. Exhaust
   code evidence first; open questions go into
   QUESTIONS_FOR_LEGACY_TEAM.md and are sent in batches, never one-off.

## Phases and commands

| Phase | Command            | Agent(s)                      | Gate |
|-------|--------------------|-------------------------------|------|
| 0     | /triage            | repo-triage                   | Gate 0: human approves repo set |
| 1     | /map               | archaeologist                 | Gate A: module list, dead code, order, EXTERNAL_DATA_RISK resolved |
| 2     | /spec <module>     | spec-writer ×2 ⇄ domain-skeptic | Gate B: human resolves SUSPICIOUS items |
| 2.5   | /design            | domain-modeler                | Gate B2: bounded contexts + traceability approved |
| 3     | /oracle            | data-cartographer → harness-builder | Gate C: table classes, tolerances, SYNTHETIC cases |
| 4     | /migrate → /audit → /review → /attack → /grade (per module) | migrator, parity-auditor, code-reviewer + test-critic, bug-hunter + red-team, cto-grader | Gate D: human signs full package (parity, reviews, NO_BREACH, A- grades) |
| 5     | /e2e               | parity-auditor                | Final sign-off |

Phase 4 order per module is strict: migrate → audit (behavior) →
review (architecture + tests, both blocking) → attack (bug-hunter +
red-team adversaries, findings need reproducing tests, any breach blocks)
→ grade (CTO rubric, A- minimum every category). Any rework re-enters at
/audit and repeats the full sequence. attack-tests/ are kept permanently
as regression suites. No reviewer or
grader can override the auditor on behavior. /design runs once, after all
specs are approved and before the first /migrate — the migrator builds
inside DOMAIN_MODEL.md's bounded contexts, and the legacy→context
traceability table is what keeps parity diffs diagnosable across the new
shape.

Run phases 0–3 once; run phase 4 per module in the order SYSTEM_MAP.md
recommends; run /e2e when all modules pass. /questions at any time compiles
the outbound question batch.

## Context & durability protocol (mandatory, all commands)

Smart-zone rules — the orchestrator (this session) stays small:
1. The orchestrator NEVER reads legacy source, CSV data, or full
   artifacts. All heavy reading happens inside subagents with fresh
   contexts. Subagents write complete output to disk and return only a
   <=30-line summary + artifact path to the orchestrator.
2. One module (or one chunk) per command invocation. If a subagent
   estimates its input exceeds a comfortable single pass (large module,
   many files), it FIRST writes a chunk plan to migration-artifacts/,
   then processes chunk-by-chunk across separate invocations, merging on
   disk — never by holding everything in one context.
3. Long-running work (full-population replay, PIT, builds) runs via Bash
   with output redirected to files; only summaries enter context.
4. Never rely on conversation memory for anything a later step needs —
   if it matters, it's in a file. Sessions should be disposable.

Durability rules — crashes must cost minutes, not days:
5. STATE.md is the authoritative position record. Every command: read it
   first; update "In flight" when starting a step; update the boards +
   Log when finishing one.
6. Checkpoint commit after EVERY completed step and every STATE.md
   change: `git add -A && git commit -m "checkpoint: <phase/module/step>"`.
   Uncommitted work is work that can vanish.
7. Subagent steps must be small enough that losing one in-flight step is
   cheap (target: each subagent invocation completes one bounded
   deliverable).
8. After any crash or new session: run /resume. It rebuilds position from
   STATE.md + git and continues from the last checkpoint. Never restart a
   phase because the session died.

## Priority risk (from project owner)

Whether legacy calculations consume EXTERNAL data (market data, pricing,
other services) is UNKNOWN. If they do, dump-derived goldens may be
uncomputable. The archaeologist's EXTERNAL_DATA_RISK section is therefore
the first deliverable anyone looks at, and Gate A cannot pass without it
resolved (found in dump / needs recorded stubs / no external inputs).

## Accuracy stack (why "same results" is a measured claim)

1. Sampled characterization suite — fast iteration for the migrator.
2. FULL-POPULATION REPLAY — every input row in the dump through the new
   code, every output row compared. Required for any PASS. Compute cost is
   explicitly not a concern on this project.
3. Property-based invariants (jqwik) — the only layer covering inputs the
   dump doesn't contain.
4. Mutation testing (PIT) on calculation packages — proves the test suite
   itself has teeth.
5. Dual spec extraction — two independent spec-writers per module, diffed
   and merged; divergences measured and resolved against source.
6. Independent audit + architectural review, separated duties throughout.

Honest limit: this proves the new system reproduces legacy behavior on all
observed data and holds stated invariants on generated data. Behavior on
future input shapes neither the dump nor the invariants describe is
covered only by spec fidelity — which is why dual extraction and the
skeptic exist.

## Target stack

Java 21, Maven, company internal Spring wrapper (see config for docs + golden example repo), JUnit 5. Money = BigDecimal with the
rounding rule of record in migration-config.md (unless a spec explicitly
preserves a legacy deviation, marked `// LEGACY-PARITY: <spec ref>`).

## Layout

- `migration-config.md` — parameters for this migration (ground truth)
- `migration-artifacts/` — all agent outputs (auditable trail)
- `specs/`, `reviews/` — behavioral specs and skeptic reviews
- `golden/`, `harness/` — oracle fixtures and characterization tests
- `contract/` — API contract shared with the UI effort
- `DIVERGENCE_LOG.md`, `QUESTIONS_FOR_LEGACY_TEAM.md`
