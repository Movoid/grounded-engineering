# grounded-engineering

A unified, role-oriented engineering delivery skill that merges **clean software design** (`clean-engineering`) with **externally grounded iterative execution** (`grounded-loops`).

## Why One Unified Skill Organized by Role?

Even the exact same engineering law applies differently depending on the hat an agent wears:
- **`Passing Checks ≠ Meeting Requirements`**: for `Architect`, it means cutting strongly typed public boundaries so bad internals stay contained; for `Implementer`, it means fixing real invariants rather than test-fitting hacks; for `Verifier`, it means staying blind in Stage 1 and auditing contract semantics, runtime mechanics, and structural hygiene in Stage 2 after Stage 1 passes.
- **`Valid External Verifier First`**: for `Verifier`, it drives independent oracle design and anti-hacking guards; for `Implementer`, it drives fast, valid local TDD loops with build-cache reuse and per-test runtime isolation; for `Architect`, it drives verifiable slicing and explicit stopping conditions.

To prevent triple-maintenance drift while keeping every session's context lean and sharp, `grounded-engineering` separates **two clean layers**:
1. **Shared Single-Source-of-Truth (`SKILL.md` + `shared/`)**: universal laws, engineering & code-quality standards, and the multi-agent coordination protocol (edited once, inherited by all roles).
2. **Role Entrypoints & Role References (`roles/{architect,verifier,implementer}/`)**: each role loads only its own entrypoint and role-specific references, and reads `shared/` standards through its own operational lens. Single-agent (`Solo` / Tier B) tasks use `SKILL.md` directly without multi-agent overhead.

## Structure

- [skills/grounded-engineering/SKILL.md](skills/grounded-engineering/SKILL.md) — Universal core laws, role router (`Architect` / `Verifier` / `Implementer` / `Solo`), and compact solo flow.
- `skills/grounded-engineering/shared/` — Cross-role Single Source of Truth:
  - [protocol.md](skills/grounded-engineering/shared/protocol.md) — Three-role separation, peer consensus, risk-driven tiering, freeze gate, `Spec-Dispute`, isomorphic per-role workspaces with symlinked single Consensus Board, anti-ping-pong rule, and session rotation.
  - [architecture-and-occam.md](skills/grounded-engineering/shared/architecture-and-occam.md) — Functional layer ownership, acyclic tree layout, Occam's Razor, preparatory refactoring, and resource budgets.
  - [api-state-and-lifecycle.md](skills/grounded-engineering/shared/api-state-and-lifecycle.md) — Blind-writable public APIs, single state ownership, orthogonal cursors, async cancellation/retry, and fail-fast boundaries.
  - [boundary-parsing-and-config.md](skills/grounded-engineering/shared/boundary-parsing-and-config.md) — Strong typing at external edges, fail-fast decoders, orthogonal/hierarchical config, and safety/config isolation.
  - [library-and-upstream-decisions.md](skills/grounded-engineering/shared/library-and-upstream-decisions.md) — Mature library adoption, upstream bug handling, and primary-source external limits.
- `skills/grounded-engineering/roles/` — Role-specific entrypoints and progressive references:
  - [architect/architect.md](skills/grounded-engineering/roles/architect/architect.md) + [slicing-and-steering.md](skills/grounded-engineering/roles/architect/references/slicing-and-steering.md) + [trajectory-risk-assessment.md](skills/grounded-engineering/roles/architect/references/trajectory-risk-assessment.md)
  - [verifier/verifier.md](skills/grounded-engineering/roles/verifier/verifier.md) + [verifier-priors.md](skills/grounded-engineering/roles/verifier/references/verifier-priors.md) + [spec-and-audit-discipline.md](skills/grounded-engineering/roles/verifier/references/spec-and-audit-discipline.md)
  - [implementer/implementer.md](skills/grounded-engineering/roles/implementer/implementer.md) + [loop-and-build-patterns.md](skills/grounded-engineering/roles/implementer/references/loop-and-build-patterns.md)
