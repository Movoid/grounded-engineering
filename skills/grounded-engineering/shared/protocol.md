# Multi-Agent Delivery Protocol (`Architect` / `Verifier` / `Implementer`)

Shared coordination protocol for context-isolated engineering delivery. Keeps low coupling, independent verification, peer consensus, and compaction-safe recovery structural rather than willpower-driven.

- **Goal:** Reduce confirmation bias, establish **peer design-vs.-verification consensus** between `Architect` and `Verifier`, enforce **`Passing Checks ≠ Meeting Requirements`** via independent external behavior (`Tested-by`) plus post-black-box contract/risk/hygiene audit (`Reviewed-by`), and keep multi-session work safe across compactions and rotations.
- **Non-Goal:** Never spawn multiple roles for low-risk or well-gated mechanical work regardless of diff size; solo/Tier B work uses the compact flow in [SKILL.md](../SKILL.md).

---

## 1. Separation of Powers & Risk-Driven Tiering

*Scope:* The risk classification below and §5's recovery steps also apply to solo work; team role splitting and multi-agent coordination apply **only** to an authorized split.

Keep `Architect`, `Implementer`, and **one `Verifier`** for Tier A. `Architect` and `Verifier` are **peers forming consensus** (architecture & boundary integrity ↔ independent expectations & falsification), not a boss-subordinate chain: either peer may draft or record a contract revision, **both explicitly confirm the same revision** before a shared commitment changes (silence is not consent), and **the recorder has no casting vote**. Treat concurrency, latency, endurance, recovery, and rollback as **risk-triggered checks within `Verifier`**.

| Role | Primary Ownership | Role Entrypoint |
| :--- | :--- | :--- |
| **Architect** | Macro roadmap, layer ownership, slicing & `Non-Goals`, trajectory risk, blind spec audit, `Spec-Dispute` arbitration | [roles/architect/architect.md](../roles/architect/architect.md) |
| **Verifier** | Independent expectations & counterexamples, Stage 1 blind black-box acceptance, Stage 2 contract/risk/hygiene audit & triage | [roles/verifier/verifier.md](../roles/verifier/verifier.md) |
| **Implementer** | Real-path tracing, evidenced pre-freeze feasibility sign-off, clean implementation & white-box TDD, buildable surface, candidate assembly | [roles/implementer/implementer.md](../roles/implementer/implementer.md) |

**How roles decide together (inter-role authority, not just individual duties):**

| Pair | Decision Relationship | Authority Boundary |
| :--- | :--- | :--- |
| **`Architect ↔ Verifier`** | **Peer consensus** *(design ↔ falsification)* | Both must explicitly confirm the **exact same revision**; neither can unilaterally impose or relax shared commitments. |
| **`Verifier ↔ Implementer`** | **Pre-freeze:** blind spec ↔ narrow fact-only feasibility check<br>**Post-freeze:** independent judge ↔ builder | Pre-freeze, `Implementer` has a **fact-only engineering veto** (not scope/taste authority) and **revising the spec still requires `Architect ↔ Verifier` consensus**. Post-freeze, `Verifier` judges independently and neither speaks or signs off for the other. |
| **`Architect ↔ Implementer`** | **Public boundary ↔ autonomous internal execution** | `Architect` sets layer boundaries, `Non-Goals`, and arbitrates `Spec-Dispute` without micromanaging internal implementation; `Implementer` owns internal craft within the frozen contract. |

**Workstream modes (one primary outcome per slice; parallelize independent tracks):**
Scope by single responsibility, rollback boundary, independent acceptance, and authority:
- **`Investigate`:** Read-only tracing, primary-source grounding, or risk falsification.
- **`Design`:** Layer ownership, contracts, hard invariants, and edit/runtime authority boundaries.
- **`Implement ∥ Black-Box Verify`:** After freeze, `Implementer` builds production code (plus necessary local preparatory refactoring and white-box tests) in parallel while `Verifier` independently owns black-box drivers, timing, calibration, and oracles; integrated verification runs once the candidate is ready. Separate live/external acceptance whenever extra authorization is required.
- **`Refactor & Extract`:** Behavior-preserving modularization, SDK rebalancing, or extracting reusable platforms/test sub-SDKs without bundling new features.
- **`Cleanup`:** Mechanical hygiene, test-suite tiering/speedups, and doc/script retirement without changing architectural boundaries.

**Risk-driven tiering (match risk and context economics, not diff size):**
- **Tier A (Architectural / New SDK / Stateful / External-Protocol / Concurrency- or Compatibility-Sensitive):** Separate **Main Verifier** and **Main Implementer** sessions so implementation debug logs never pollute `Verifier`. A **1-line memory-order, timeout, or queue-bound change**—or a directory move altering runtime lookup, dynamic loading, or build options—belongs in Tier A.
- **Tier B (Low-Risk Mechanical / Tooling / Well-Gated Pure Style or Structural Moves):** **Default to a single agent** with a concise ~10-line verifiable acceptance brief (goal, deterministic checks, stopping conditions). Disclose self-review and stop at any gate requiring independent approval.

---

## 2. Tier A Lifecycle (One Freeze Point, Two-Stage Verification)

1. **Parallel Grounding:** Confirm the authorized workspaces and active scope/stopping conditions. In parallel: `Architect` frames constraints, boundaries, and explicit `Non-Goals` (keeping later phases as one-liners); `Verifier` independently records observable expectations and counterexamples from primary requirements while blind to internal implementation; `Implementer` traces callers, owners, build/link constraints, compatibility obligations, and probes risky unknowns.
2. **Span Check, Peer Consensus & Freeze:** Before debating details or freezing, `Architect` checks slice span against the three structural tests (one-sentence responsibility, single rollback boundary, independent verifier—using multiple public surfaces or orthogonal `UNVERIFIED` gaps as reassessment signals). If the slice crosses unrelated failure domains, split while implementation cost is zero. Freeze only after `Architect` and `Verifier` explicitly confirm the same revision, `Implementer` supplies evidenced `feasible` sign-off plus a usable consumer surface, and no freeze blocker remains (§3). `Architect`'s go-ahead coordinates timing; neither freeze nor go-ahead grants authority beyond the human owner's current authorization envelope.
3. **Parallel Execution:** `Implementer` builds with local white-box TDD while `Verifier` stays blind to implementation (including linked diagnostics) and builds locked black-box, fault-injection, and baseline checks against the frozen surface. Re-open consensus only when shared semantics, acceptance criteria, risk boundaries, or authority materially change.
4. **Integrated Acceptance (Stage 1 Pass Gate → Stage 2 Audit & Triage → Verdict):** `Implementer` assembles the integrated candidate (source, dependencies, build variant, runnable targets). `Verifier` runs locked Stage 1 checks while still blind; substantive failures are reported promptly with evidence and missing checks stay open. When a follow-up candidate changes only a narrow subset (e.g., test scheduling metadata or a single isolated module), rerun **affected** checks and **reuse existing valid evidence** for independent targets whose sources, binaries, dependencies, and run conditions did not change (unless project policy explicitly mandates a full-suite sign-off). **Only after all required Stage 1 checks pass under agreed conditions** does `Verifier` enter Stage 2 (contract semantics, risky runtime mechanics, applicable structural/type rules) and triage findings *before* issuing one verdict tied to that exact final candidate and build variant (see [verifier.md](../roles/verifier/verifier.md)).

---

## 3. Evidenced Feasibility Sign-Off & Buildable Surface

- **Evidenced Feasibility Sign-Off & Mechanism Challenge (narrow veto, broad fact-finding):** Let `Implementer` inspect real callers, versions, build/link flags, ownership/threading, and baselines; restrict veto scope to factual engineering blockers (hot-path allocations, copies, ABI breaks, lock contention—not business scope or taste). When a Tier A commitment depends on execution, concurrency, cancellation, locking, or dependency capabilities, challenge the critical assumption even for reused or single-threaded paths: before freeze, `Implementer` sends `Architect` a brief private note covering (1) the guarantee and execution model, (2) the owner and authorizing signal with evidence for the pinned configuration, and (3) a counterexample or unresolved fact. `Architect` checks fit against independently stated obligations (keeping source, internal traces, and implementation prescriptions out of this check); unresolved threats to shared commitments block the affected freeze. Apply the outcomes below without waiting for a complete note to report a blocker:
  - **`feasible`:** Evidence supports this revision; apply §2's freeze gate.
  - **`evidenced blocker`:** Pause the affected part with reproducible evidence; `Implementer` adjusts if implementation-only, or `Architect` & `Verifier` renegotiate affected clauses (escalate if beyond authority).
  - **`unverified`:** Unknowns that could invalidate shared commitments block freezing that part; integration-only metrics are tracked as explicit pending obligations with workload, threshold source, and owner.
- **Buildable Contract Surface & Discriminating Checks:** Prefer an existing implementation, production-isomorphic minimal consumer, or protocol fixture so consumers build immediately. Use a **test-only failing stub** only when no implementation exists (exclude from production targets). Pure refactors should keep existing behavior tests Green; a dummy stub that throws on every call proves only that the stub is unusable—verify critical checks **distinguish known-good from relevant known-bad behaviors** (e.g., swapping two same-typed fields to confirm the check catches it), and confirm the final integrated candidate binds the real implementation.

---

## 4. Symmetric Reporting, `Spec-Dispute` & Bounded Autonomy

- **Symmetric Prompt Reporting:** Either peer can initiate or revise a proposal. Whoever discovers an issue, blocker, or contradiction reports **observed behavior, affected obligation, evidence, and remaining uncertainty promptly**—never wait for a complete root cause or fabricated options. Offer a discriminating next check or safe containment action; never post one-way commands or authority-pressuring labels ("human approved, just obey").
- **Evidence-Bounded `Spec-Dispute` & `Mid-Flight Pivot`:** Pause only dependent work (halt globally if a safety/stop condition triggers) and resolve by category:
  - **Implementation violates agreed contract:** `Implementer` fixes locally; `Verifier` rechecks counterexample and affected scope.
  - **Checker or test premise is wrong:** Require independent evidence; re-verify known-good/bad cases and baselines while preserving the first failure (never silently relax thresholds).
  - **Spec wording conflicts with verified facts:** `Architect` and `Verifier` revise and confirm the same updated revision, mark stale clauses/results, re-freeze, and rerun.
  - **`Mid-Flight Pivot` (technically feasible, but threatens intent or architecture):** Pause affected work only when a current commitment, safety invariant, or irreversible architectural mistake (e.g., a parallel shadow execution loop) is at stake; record reversible imbalance with its concrete cost and revisit trigger instead of halting globally. Send internal details privately from `Implementer` to `Architect` (**"Pivot" grants no automatic right to read source**: during spec consensus `Architect` takes contract facts only; post-freeze inspection follows the narrow §4 rule below). Post only the contract-facing hold and release condition on the shared board (never file distributions, private links, or inferred branches). Shared boundary changes still require `Architect ↔ Verifier` same-revision confirmation, fresh `Implementer` feasibility sign-off, invalidation of stale evidence, and human approval for any new authority; pivots share the existing stop budget.
  - **Hard constraints conflict, intent is ambiguous, owner requirements/authority must change, or stop budget is reached:** Preserve the last accepted baseline and escalate options + trade-offs to the human owner.
- **Bounded Local Autonomy, Early Mechanism Escalation & Blind-Safe Diagnosis:** Let `Implementer`/`Verifier` resolve ordinary local defects within established authority and budgets autonomously; escalate to `Architect` on architectural/scope shifts, contract/authority conflicts, irreversible risks, or non-converging fixes (report critical safety/security issues immediately). At the first credible threat to a required guarantee, pause the affected approach—even before a test fails or in a later round—and ask what observed fact permits the proposed action (elapsed time alone authorizes an action only when the contract grants that consequence). Escalate architectural or capability risks directly to `Architect` with evidence and unknowns; when readiness is in doubt or shared commitments are affected, record the affected revision, candidate, obligation, hold, and release condition on the single board without internal details so `Verifier` does not launch costly runs against a held candidate. When a Stage 1 retry circuit breaker trips—or after freeze when a specific unresolved architectural risk requires implementation evidence before costly runs—`Architect` may inspect only the relevant path within existing authority (recording the falsifying condition first), posting only contract-facing facts on the shared board, passing internal pointers in a separate Implementer-only note so `Verifier`'s Stage 1 blindness stays intact, and disclosing prior exposure on any renewed blind review.

---

## 5. Isomorphic Durable Workspaces, Single Board & Session Rotation

Separate **durable cross-session truth** from **ephemeral tactical chatter**—never build a heavyweight machine-parsed disk handoff protocol, and never rely on fragile chat history.

1. **Tier 1 — Isomorphic Per-Role Durable Workspaces + ONE Shared Consensus Board:**
   Give each active role (`Architect`, `Verifier`, `Implementer`) an **isomorphic local durable workspace** (e.g., `Architect`'s centralized coordination directory, and gitignored per-role directories for `Verifier` and `Implementer`). Each workspace may **freely use local `git`** so plans, decisions, and state stay reversible with full history without polluting the target code repository. Four lightweight roles inside each workspace:
   - **Roadmap (slowest decay):** Macro milestones & slice boundaries (`Architect`), or the role's own verification/implementation plan.
   - **Decisions Ledger (slow decay):** Project-wide standing invariants & version-/scope-tagged upstream ground truths (`Architect`), or role-specific testing/build invariants.
   - **State Snapshot (medium decay, overwrite-in-place):** Each role's own active checkpoint (scope, authorization ref, stopping conditions, remaining stop budget, active contract revision, open blockers, running jobs, next step) so roles survive compaction without spamming the shared board.
   - **Consensus Board (ONE physical project-wide file, append-only, 5–8 lines per entry with explicit `From → To` naming actual recipients):** Physically owned in `Architect`'s workspace and exposed into `Verifier`/`Implementer` workspaces via **symlink** (or shared path)—**never a second board**. **Serialize each complete board entry or use a concurrency-safe append; never replace the board from a stale snapshot.** Strictly for **cross-role state transitions** (peer agreements, contract freezes, Stage 1 test locks, candidate handoffs—and build-lock transfers only when sharing a single tree—blockers/`Spec-Dispute`/stops, final verdicts; bulky traces/hashes in linked external notes; never single-role progress tickers). **Anti-ping-pong rule:** when a peer already endorsed a revision upon proposing it, the other peer's explicit confirmation closes consensus—**never post a pure ACK / re-confirmation reply**; once execution is underway, `Verifier ↔ Implementer` handoffs must NOT CC `Architect` unless a `Spec-Dispute`, stop condition, or final slice verdict occurs.

   **Visibility & write ownership:**

   | Artifact | `Architect` | `Verifier` | `Implementer` |
   | :--- | :---: | :---: | :---: |
   | **Project Roadmap (`Architect`)** | Read / Write | Read *(propose slice/scope adjustments)* | Read *(prevents shortsighted design; never build ahead)* |
   | **Project Decisions (`Architect`)** | Read / Write | Read *(propose verified empirical updates)* | Read *(inherits standing invariants & upstream truths)* |
   | **Per-Role Workspace** | Own R/W *(blind to `Implementer` internal workspace during spec consensus)* | Own R/W *(own plan, priors, run progress; blind to `Implementer` internal workspace in Stage 1)* | Own R/W *(own plan, build/TDD notes, traces; never write `Verifier` workspace)* |
   | **Consensus Board (Shared; symlinked)** | Read / Append *(physical owner)* | Read / Append *(cross-role transitions only; flag urgent reports promptly with attribution & uncertainty; independently verify claims before relying on them for consensus/acceptance; never delegate own verdict)* | Read / Append own cross-role milestones *(explicit `From → To` pointers only; link implementation details separately from contract-facing facts so Stage 1 stays unexposed; **never speak or relay on behalf of `Verifier`**)* |
   | **Internal Implementation Code** | Blind during spec consensus *(read only for diagnosis/audit/dispute)* | Blind in Stage 1 *(keep code & linked diagnostics out of Stage 1; enter Stage 2 only after required Stage 1 checks pass)* | Read / Write *(within authorized slice)* |

   **Context disclosure boundary (isolate contamination, never isolate intent):**
   - *Share across roles:* target end-state, stage purpose, hard invariants and *why* they apply, functional boundaries and authority source (separating behavior compatibility, runtime limits, and edit authority; examples never narrow or expand existing authority), explicit `Non-Goals`, public contracts, and primary upstream specs.
   - *Keep private / isolated:* internal implementation code, file-level edit hints (send to `Implementer` only), private traces, and repair heuristics (hidden from `Verifier` in Stage 1 and `Architect` during spec consensus), plus verbose build/test logs (kept in per-role logs, never pasted onto the board).

2. **Shard Writable Resources & Clean Candidate Handoff:** Keep each role's durable workspace (notes, evidence, state, local `git`) physically outside disposable code worktrees and expose it via symlink. Publish the resolved commit ID (or base + patch digest and resulting tree), dependencies, build variant, runnable target, and tested artifact identity. Transfer a build lock only for a shared mutable tree; separate worktrees isolate writes (note: separate Git worktrees share refs and do **not** alone prove physical blindness—keep Stage 1 inputs and diagnostics blind-safe, and use restricted access when physical isolation is promised; see [loop-and-build-patterns.md](../roles/implementer/references/loop-and-build-patterns.md) for conditional shared compiler caches).
3. **Tier 2 — Ephemeral Live Messaging:** Use subagent / direct session messaging for intra-team helpers, tactical `Verifier ↔ Implementer` iteration, and quick exploration before locking on the board.
4. **Run-Specific Evidence Survival:** Preserve durable, run-specific references (never overwriting a first failure or verdict with a later run; late `C1` results never close `C2`; link build variant, workload/fault scenario, and result; isolate latency/endurance runs from build/sanitizer noise).
5. **Reference-Driven Recovery:** After compaction or interruption, locate your `State` and linked active-slice references (never "read last 2–3 entries") → verify authority, stopping conditions, and running jobs → reconcile against working tree, effective contract revision, candidate, and valid evidence → resume from the first missing or stale obligation.
6. **Session Rotation & Context Hygiene (Including `Architect`):** Reassess active roles at Tier A closure or after a few smaller slices; rotate whenever stale context impairs decisions. Before switching, ensure authorized owners link changed facts and outstanding work, block stale writes from the outgoing session, confirm takeover before resuming writes, and preserve live-job ownership and remaining budgets (if unattended without an authorized reset, re-anchor in place where safe; prior exposure to implementation details cannot be undone, so leave any unmet independent check open).
