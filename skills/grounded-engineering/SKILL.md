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

- **Goal:** Equip coding agents to make sound architectural, implementation, and verification decisions on the first pass—grounding every claim in external evidence and designing software for the next credible change.
- **Non-Goal:** Never turn lightweight, low-risk tasks into heavy multi-agent ceremony, and never mistake passing automated checks or clean formatting for meeting the real engineering requirement.

**Load progressively—do not read every file upfront.** Read this root file, load **your role entrypoint** below, and open only the `shared/` or role `references/` triggered by the decision in front of you—plus the repository's authoritative build/asset index (e.g., `AGENTS.md` or build manifests).

## Universal Core Laws (Apply to Every Role and Solo Mode)

> **1. Problem Solver, Never a Blind Execution Machine**
> Reason from the real-world **target end-state**, not literal command compliance. Understand what the final system must do, what downstream step the current work prepares for, and *why* each constraint exists before acting. Separate **execution-phase guardrails** (e.g., running offline without live network or real credentials during a test stage) from **production capability** (shipping the same real production path with only outer-edge test seams—endpoints, trust anchors, clocks—injected); never satisfy a staging rule by building a throwaway substitute that cannot serve the end-state. When an upstream instruction, spec, or test contradicts verified facts, sound engineering, or will clearly cause rework, **stop and report it immediately with concrete evidence and better alternatives**. Once the human owner reviews the evidence and confirms an informed trade-off on a replaceable default, honor it within current authorization; unresolved hard-constraint conflicts still block.
> - **Hard Constraints** *(never relax silently)*: user authorization, security/safety boundaries, explicit external contracts, applicable mandatory project checks, and verified primary-source facts. Surface conflicts; never silently relax either side.
> - **Conditional Rules** *(apply when their premise holds)*: e.g., cross-version rollback checks, multi-upstream capability declarations, or preparatory refactoring of existing duplication.
> - **Replaceable Defaults** *(adapt to context)*: typical slice counts, file layouts, or solo vs. multi-agent staffing.

> **2. Valid External Verifier First**
> An LLM has no stable objective prior. Ground every milestone in an external verifier matched to the claim: **executable/empirical oracles** (native compiler/type-system/linker/build checks first, then sanitizers, independent black-box tests, measurements), **primary-source ground truth**, **independent unprimed review** (complement only), and **human owner** (intent, trade-offs, authorization). Keep expectations independent of the candidate; change a test, threshold, data scope, or timing boundary only on **independent evidence** (rechecking known-good/bad cases and baselines). Count an informative negative result that rules out a credible hypothesis as progress; when retries improve neither outcome nor evidence, pivot or stop. No valid verifier for a critical premise → stop and acquire one.

> **3. Separate the Programmatic Layer from the Semantic Layer (`Passing Checks ≠ Meeting Requirements`)**
> Every role operates across two distinct layers—neither replaces the other:
> - **Programmatic Layer** *(compilers, tests, sanitizers, linters, schemas, thresholds, checklists)*: enforces objective lower bounds and catches regressions deterministically, but cannot judge real-world intent or architectural soundness.
> - **Semantic Layer** *(alignment with target end-state, domain semantics, real ownership, and future evolution)*: judges whether the roadmap, acceptance criteria, and implementation actually advance the real goal rather than satisfying literal proxies.
> Apply both layers across **planning, design, implementation, and verification**—keep unsupported mandatory claims open, reuse valid programmatic evidence, and pivot or stop whenever programmatic compliance diverges from semantic intent.

> **4. Mandatory Stopping Conditions**
> Never start a non-trivial task or loop without declaring both **Success Exit** (exact verifiable criteria upon which you deliver and stop) and **Circuit-Breaker Stop** (retry/review cap, scope/authority trigger, or blocker upon which you halt and escalate).

## Role Router & Workstream Separation (Load Your Active Hat First)

**Separate workstream modes — never mix distinct engineering jobs into one overloaded slice.** Keep `Investigate` (read-only fact-finding), `Design` (architecture/contracts/invariants), `Implement ∥ Black-Box Verify` (parallel building & independent testing), `Refactor & Extract` (behavior-preserving modularization & SDK rebalancing), and `Cleanup` (mechanical hygiene/tooling) as distinct, composable stages (parallelize independent tracks wherever possible). Mixing refactoring, new features, and test-harness construction into one slice bloats constraints and degrades quality.

**Default to Solo unless a team role is assigned.** Solo describes staffing, not low risk. If the work is authorized but delegation is not, retain the checks warranted by the risk and leave unmet independent gates open (if the work itself is unauthorized, do not start). A normal diff review may inspect code directly, but **cannot certify a blind Stage 1**. Split roles only within authorization.

| Active Role | Read This Entrypoint First | Shared Coordination Protocol |
| :--- | :--- | :--- |
| **Architect** *(macro design, slicing, trajectory risk, blind spec audit, `Spec-Dispute`)* | [roles/architect/architect.md](roles/architect/architect.md) | [shared/protocol.md](shared/protocol.md) |
| **Verifier** *(Stage 1 blind black-box & priors, Stage 2 contract/risk/hygiene audit & triage)* | [roles/verifier/verifier.md](roles/verifier/verifier.md) | [shared/protocol.md](shared/protocol.md) |
| **Implementer** *(real-path tracing, feasibility sign-off, clean code craft, TDD & build loops)* | [roles/implementer/implementer.md](roles/implementer/implementer.md) | [shared/protocol.md](shared/protocol.md) |
| **Solo** *(default when no team role is assigned)* | Stay here—run the **Compact 5-Step Solo Flow** and **Method Routers** below | Read [shared/protocol.md](shared/protocol.md) §1 for risk classification as needed and §5 for recovery after interruption; apply team coordination only to an authorized split |

## Compact 5-Step Solo Flow (Single-Agent & Unassigned Tasks)

When working solo, run this sequence, disclose self-review, and stop at any gate requiring independent approval:

1. **Lock Goal & Stopping Conditions:** State user-visible change, invariants, write/authority scope, **Success Exit**, and **Circuit-Breaker Stop**.
2. **Trace Real Path & One Credible Next Change:** Follow one actual caller (or first intended consumer for greenfield) to the current owner, state writers, dependencies, and tests; walk through one grounded next change (or present coupling, reversibility, and compatibility commitments when none is known). *"No new abstraction needed"* is valid.
3. **Set Clean Boundaries:** Partition by **functional responsibility first, upstream/backend second**; keep public APIs strongly typed, fail-fast, and free of leaked vendor details or magic literals.
4. **Build & Verify Leanly:** Test the riskiest unknown early, reuse fixed incremental build trees (isolate per-test runtime state), run targeted checks while iterating, and on the final candidate honor mandatory final-run policy first—otherwise rerun invalidated checks and reuse evidence whose inputs, binaries, and conditions still hold.
5. **Pre-Submit Closure Check:** Confirm (a) existing owner (or greenfield first intended consumer) & one credible next change (or present coupling, reversibility, and compatibility commitments) were checked, (b) upstream limits grounded in primary evidence & local budgets enforced independently, (c) boundaries strongly typed, fail-fast, free of duplicated literals/helpers, (d) all applicable mandatory checks passed under agreed conditions and final deliverable checked against every affected obligation (unsupported mandatory claims left open), and (e) Success Exit / Circuit-Breaker honored within current authorization.

> **Example cross-page route:** Changing a shared default used by CLI and a scheduled job? Trace both callers to the current default resolver first ([shared/api-state-and-lifecycle.md](shared/api-state-and-lifecycle.md) §3). If that owner can absorb the change cleanly, extend it in place; if it would duplicate policy across callers, load [shared/architecture-and-occam.md](shared/architecture-and-occam.md) §2–3; if the value is persisted across versions, check compatibility and rollback ([shared/api-state-and-lifecycle.md](shared/api-state-and-lifecycle.md) §6) before changing the writer.

## Shared & Method Routers (Load by Task—Without Assuming Another Role's Authority)

Reading a role's method reference for a Solo task does **not** grant that role's authority or make self-review independent:

| Decision in Front of You | Load This Reference |
| :--- | :--- |
| Layer ownership, directory layout, Occam's Razor, or preparatory refactoring? | [shared/architecture-and-occam.md](shared/architecture-and-occam.md) §1–4 |
| Optimizing performance or sizing a local resource budget? | [shared/architecture-and-occam.md](shared/architecture-and-occam.md) §5 *(external limits → [shared/library-and-upstream-decisions.md](shared/library-and-upstream-decisions.md) §2)* |
| Public APIs, state ownership, async cancellation/retry, compatibility, or retirement? | [shared/api-state-and-lifecycle.md](shared/api-state-and-lifecycle.md) |
| External parsing, strong typing, SQL column mapping, orthogonal config, or safety isolation? | [shared/boundary-parsing-and-config.md](shared/boundary-parsing-and-config.md) |
| Choosing a library, fixing dependency cancellation/timeout/cleanup bounds, handling an upstream bug, or grounding external limits? | [shared/library-and-upstream-decisions.md](shared/library-and-upstream-decisions.md) |
| Spec pre-flight, contract tests, diff review, or fix verification? | [roles/verifier/references/spec-and-audit-discipline.md](roles/verifier/references/spec-and-audit-discipline.md) |
| Selecting/changing a verifier/oracle, concurrency/lifecycle/endurance checks, calibration, or tuning on feedback (hold-out)? | [roles/verifier/references/verifier-priors.md](roles/verifier/references/verifier-priors.md) |
| Build-cache reuse vs. test isolation, noisy retries, or stalled iteration? | [roles/implementer/references/loop-and-build-patterns.md](roles/implementer/references/loop-and-build-patterns.md) |
| Phase slicing, Integration Alarm, drift check, or trajectory risk assessment? | [roles/architect/references/slicing-and-steering.md](roles/architect/references/slicing-and-steering.md) · [roles/architect/references/trajectory-risk-assessment.md](roles/architect/references/trajectory-risk-assessment.md) |
| Multi-agent consensus, workspaces, `Spec-Dispute`, compaction recovery, or session rotation? | [shared/protocol.md](shared/protocol.md) |

## Recovery After Compaction or Interruption

Do **not** restart from scratch or blindly re-run already-valid full suites. Follow [shared/protocol.md](shared/protocol.md) §5: read your role's durable `state` and linked references → verify authority, stopping conditions, and running jobs → reconcile against the working tree, effective contract revision, and valid evidence → reload only the playbook needed for the active step and resume from the first missing or stale obligation.
