# redteam-blue-gate

A sandboxed red-team / blue-team loop that only logs findings the Evaluator accepts as real.

**Status:** Scaffolding – Phase 0 — **last in the build sequence** (family paused 2026-08-19; do not start)

Built on Meridian’s gate + independent Evaluator contracts. Hallucinated “vulnerabilities” must not become tickets or PRs.

## Relation to Meridian

Crew or graph agents propose unit-test-style cases. The honesty gate is the publication boundary. Execution is Docker-restricted with least-privilege tools.

## Shared contracts

- [GATE_CONTRACT.md](https://github.com/PCSchmidt/portfolio-kit/blob/main/docs/GATE_CONTRACT.md)
- [EVAL_RUBRIC_TEMPLATE.md](https://github.com/PCSchmidt/portfolio-kit/blob/main/docs/EVAL_RUBRIC_TEMPLATE.md)
- [MEMORY_SCHEMA.md](https://github.com/PCSchmidt/portfolio-kit/blob/main/docs/MEMORY_SCHEMA.md)
- [DATA_POLICY.md](https://github.com/PCSchmidt/portfolio-kit/blob/main/docs/DATA_POLICY.md)
- [THREAT_MODEL.md](https://github.com/PCSchmidt/portfolio-kit/blob/main/docs/THREAT_MODEL.md)

## Architecture

```mermaid
flowchart TB
    Target[Own public repo or educational sample]
    Red[Red team: tests / edge cases]
    Blue[Blue team: proposed patch]
    Gate[Evaluator / honesty gate]
    Target --> Red
    Red --> Gate
    Gate -->|verified| Blue
    Blue --> Target
```

## Scope rules (non-negotiable)

- Targets: **your own public repos** or known **educational** vulnerable apps
- No unauthorized systems, no live employer apps, no exploit-against-the-world framing
- Prefer failing unit tests over exploit development
- Zero sandbox-escape attempts should succeed; treat an escape as a release blocker
- Do not start this project until the gate layer is mature

## Planned phases

1. Choose a small owned / educational target
2. Red roles that emit unit-test-style cases
3. Blue role that proposes patches
4. Evaluator drops unverified findings
5. Optional nightly CI report on the chosen target

## Public / unclassified data only

No production credentials, no internal network maps.

## Current tree

Phase 0 is documentation only.
