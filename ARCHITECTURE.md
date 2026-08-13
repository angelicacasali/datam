# Architecture Standards (new backend)

The code-reviewer enforces this file. Fill it once; every module is judged
against it. Generating it: point an architect-persona agent at the wrapper
golden example repo + your LOB standards and have it draft; you approve.

## Module layout
- <package structure convention, e.g., api / application / domain / infra>

## DDD rules
- DOMAIN_MODEL.md is authoritative: code lives in the bounded context that
  owns its behavior per the traceability table — no cross-context reach-ins
- Aggregates enforce their own invariants; no invariant enforcement in
  services that bypasses the aggregate
- Cross-context communication only via the context map's declared
  contracts (events/ACL), never shared persistence
- Ubiquitous language in code: class/method names use DOMAIN_MODEL.md
  glossary terms, not legacy jargon (legacy term maps live in the ACL)

## Layering rules (dependency direction)
- <e.g., domain depends on nothing; application depends on domain;
  infra implements ports; controllers thin — no business logic>

## Wrapper conventions
- Golden example repo: <path>
- <config, error handling, logging, lifecycle idioms to follow>

## Domain modeling
- Money: BigDecimal value objects; rounding rule of record from
  migration-config.md
- <value types required for: account ids, percentages, bps, dates>

## Testing standards
- JUnit 5; unit tests per module; PIT mutation testing on calculation
  packages with minimum mutation score: <e.g., 85%>
- Property-based tests (jqwik) for every module with invariants defined
  in migration-config.md

## Forbidden
- java.util.Date/Calendar in new code; float/double for money (unless
  LEGACY-PARITY marked); string-concatenated SQL; vanilla Spring idioms
  the wrapper replaces: <list>
