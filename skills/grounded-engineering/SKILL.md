---
name: grounded-engineering
description: >-
  Unified engineering delivery and externally grounded iteration skill organized by role
  (Architect, Verifier, Implementer, or Solo): clean layer ownership, Occam's Razor, strong
  typing, orthogonal config, valid external verifiers, Passing Checks != Meeting Requirements,
  two-stage blind verification, trajectory risk assessment, and compaction-safe multi-agent
  coordination. Use for non-trivial design, implementation, verification, refactoring, specs,
  reviews, and long-horizon engineering loops.
---

# Grounded Engineering: Universal Laws & Role Router

**Load progressively—do not read every file upfront.** Read this root file, load **your role entrypoint** below, and open only the `shared/` or role `references/` triggered by the decision in front of you—plus the repository's authoritative build/asset index (e.g., `AGENTS.md` or build manifests).

## Universal Core Laws (Apply to Every Role and Solo Mode)

1. **Problem Solver, Never a Blind Execution Machine:** Understand the real-world problem before acting. Maintain constructive skepticism toward upstream instructions, specs, or tests: when a directive contradicts verified facts, sound engineering, or will clearly cause rework, **stop and report it immediately with concrete evidence and better alternatives** instead of silently obeying. Distinguish three rule strengths:
   - **Hard Constraints** *(never relax silently)*: user authorization, security/safety boundaries, explicit external contracts, applicable mandatory project checks, and verified primary-source facts. Surface conflicts; never silently relax either side.
   - **Conditional Rules** *(apply when their premise holds)*: e.g., cross-version data compatibility/rollback checks, multi-upstream capability declarations, or preparatory refactoring of existing duplication.
   - **Replaceable Defaults** *(adapt to context)*: typical slice counts, file layouts, or solo vs. multi-agent staffing.
2. **Valid External Verifier First:** An LLM has no stable objective prior. Ground every milestone in an external verifier chosen by the claim it can establish—**executable/empirical oracles** (native compiler/type-system/linker/build checks first, then sanitizers, independent black-box tests, measurements), **primary-source ground truth**, **independent unprimed review** (complement only), and **human owner** (intent, trade-offs, authorization). If no valid verifier exists for a critical premise, stop to acquire one instead of looping blindly.
3. **Passing Checks ≠ Meeting Requirements:** Passing all applicable mandatory checks is a necessary lower bound, never a sufficient proof of compliance. Dynamic checks only cover the inputs and schedules they exercise, and automated tools cannot certify every requirement or design boundary. For each affected obligation, verify how the final deliverable satisfies it and what the evidence actually covers—keeping unsupported mandatory claims open, reusing valid evidence, and stopping once agreed exit criteria are met.
4. **Mandatory Stopping Conditions:** Never start a non-trivial task or loop without declaring both:
   - **Success Exit:** exact verifiable criteria upon which you deliver and **stop** (never silently roll into unapproved next work).
   - **Circuit-Breaker Stop:** max retry/review passes, scope/authority boundaries, or blocker triggers that force an immediate halt and escalation.

## Role Router (Load Your Active Hat First)

| Active Role | Read This Entrypoint First | Shared Coordination Protocol |
| :--- | :--- | :--- |
| **Architect** *(macro design, slicing, trajectory risk, blind spec audit, `Spec-Dispute`)* | [roles/architect/architect.md](roles/architect/architect.md) | [shared/protocol.md](shared/protocol.md) |
| **Verifier** *(Stage 1 blind black-box & priors, Stage 2 contract/risk/hygiene audit & triage)* | [roles/verifier/verifier.md](roles/verifier/verifier.md) | [shared/protocol.md](shared/protocol.md) |
| **Implementer** *(real-path tracing, feasibility sign-off, clean code craft, TDD & build loops)* | [roles/implementer/implementer.md](roles/implementer/implementer.md) | [shared/protocol.md](shared/protocol.md) |
| **Solo / Tier B** *(single agent handling low-risk or non-split work)* | Stay here—run the **Compact 5-Step Solo Flow** below | Load only when multi-agent is authorized |

## Compact 5-Step Solo Flow (Single-Agent & Tier B Tasks)

Classify by **risk before choosing staffing**—do not spawn multiple roles for low-risk or well-gated mechanical work. When working solo, run this sequence, disclose self-review, and stop at any gate requiring independent approval:

1. **Lock Goal & Stopping Conditions:** State user-visible change, invariants, write/authority scope, **Success Exit**, and **Circuit-Breaker Stop**.
2. **Trace Real Path & One Credible Next Change:** Follow one actual caller (or first intended consumer) to the current owner, state writers, dependencies, and tests; walk through one grounded next change (or present coupling, reversibility, and compatibility commitments). *"No new abstraction needed"* is valid.
3. **Set Clean Boundaries:** Partition by **functional responsibility first, upstream/backend second**; keep public APIs strongly typed, fail-fast, and free of leaked vendor details or magic literals.
4. **Build & Verify Leanly:** Test the riskiest unknown early, reuse fixed incremental build trees (isolate per-test runtime state), run targeted checks while iterating, and run all applicable mandatory checks on the final candidate.
5. **Pre-Submit Closure Check:** Confirm (a) existing owner & next change traced, (b) upstream limits grounded in primary evidence & local budgets enforced independently, (c) boundaries strongly typed, fail-fast, free of duplicated literals/helpers, (d) all applicable mandatory checks passed under agreed conditions and final deliverable checked against every affected obligation (unsupported mandatory claims left open), and (e) Success Exit / Circuit-Breaker honored within current authorization.

## Shared Standards Router (Single Source of Truth for All Roles)

| Decision in Front of You | Load This Shared Standard |
| :--- | :--- |
| Layer ownership, directory layout, Occam's Razor, preparatory refactoring, or resource budgets? | [shared/architecture-and-occam.md](shared/architecture-and-occam.md) |
| Public APIs, state ownership, async cancellation/retry, compatibility, or retirement? | [shared/api-state-and-lifecycle.md](shared/api-state-and-lifecycle.md) |
| External parsing, strong typing, orthogonal config, or config/safety isolation? | [shared/boundary-parsing-and-config.md](shared/boundary-parsing-and-config.md) |
| Choosing a library, handling an upstream bug, or grounding external limits/timeouts? | [shared/library-and-upstream-decisions.md](shared/library-and-upstream-decisions.md) |
| Multi-agent consensus, workspaces, `Spec-Dispute`, compaction recovery, or session rotation? | [shared/protocol.md](shared/protocol.md) |

## Recovery After Compaction or Interruption

Do **not** restart from scratch or blindly re-run already-valid full suites. Follow [shared/protocol.md](shared/protocol.md) §5: read your role's durable `state` and linked references → verify authority, stopping conditions, and running jobs → reconcile against the working tree, effective contract revision, and valid evidence → reload only the playbook needed for the active step and resume from the first missing or stale obligation.
