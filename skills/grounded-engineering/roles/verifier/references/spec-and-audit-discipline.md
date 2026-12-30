# Spec Feasibility, Contract Testing & Review Discipline

Playbook for verifying spec feasibility before dispatching work, writing non-brittle contract tests, and running independent reviews with stable acceptance criteria and a clear stopping point.

---

## 1. Spec Feasibility Pre-Flight Check (Before Dispatching Implementation)

> **Role blindness boundary:** During spec consensus, `Architect` and `Verifier` check public contracts, stated requirements, pinned public APIs, and observable behavior. `Implementer` traces internal reuse and reports contract-facing evidence separately from implementation notes. `Verifier` independently verifies what is observable; if a material claim remains unsupported, keep it open. Internal tracing by `Verifier` starts only after required Stage 1 checks pass. Solo code review may trace directly and must disclose prior exposure when independence matters.

Structural spec linting (e.g., `strict` validation) only checks document syntax—never logical closure, necessity, or library feasibility. Before handing a spec to an implementer, run a 1-to-1 closure check:

- **Check what already does this—feasibility alone is not a reason to pass:** Trace existing entry points and mechanisms in the codebase first. If an existing component already meets the goal unchanged or via a small extension, or if a clearly simpler alternative exists, report it even when the proposed spec is feasible.
- **Challenge flawed upstream instructions immediately—never comply silently:** Whether an instruction comes from a coordinator, a reviewer, a spec, or the user, if it contradicts verified facts, sound engineering/scientific principles, or will trigger obvious rework (e.g., impossible requirements, circular tests, bloated multi-seam scopes, invented upstream caps), **raise the objection immediately with concrete evidence and better alternatives** instead of silently implementing a bad directive. Once the human owner reviews the evidence and explicitly confirms an informed decision, honor it cleanly.

- **Every operator action and precondition maps 1-to-1 to a concrete surface:** Never leave prose requirements ("require explicit initial enrollment", "operator confirms permissions") without a matching CLI command, API, or config field—or contradicting a closed schema. Explicitly label documentation-only setup prerequisites so implementers do not halt looking for missing config keys.
- **Verify third-party library APIs before mandating library behavior:** Before requiring hooks, callbacks, or protocol-level interception (e.g., intercepting RFC 6455 keepalive `Pong` frames or disabling HTTP keep-alive retries), inspect the pinned library's actual public headers to confirm the capability exists—otherwise right-size the spec instead of forcing a vendored-library fork.
- **Strip unprovable formalist clauses:** Do not require proving a long historical window (e.g., 5-minute or 24-hour quietness) inside a short cold-start budget when a simpler authoritative runtime signal (persisted cooldowns + remote response headers) already closes the real risk.
- **Check arithmetic closure of budgets against required steps:** Confirm that all applicable local budgets and upstream limits can be satisfied simultaneously by the workflow's required startup, execution, and recovery steps—if they conflict, surface the conflict to the owner instead of silently relaxing an authorization or safety limit.
- **Batch spec ambiguities & separate TDD from review circuit-breakers:** If an implementer hits a genuine spec contradiction, scan the full spec once and report all blocking ambiguities together rather than halting serially one clause at a time. Local compile/test failures encountered mid-implementation are normal TDD to fix in-flight—circuit-breaker regression stops apply to submitted review candidates, external blockers, or exhausted round budgets.

---

## 2. Do Not Over-Test, Freeze Implementations, or Overfit Code to Bad Tests

**Bad**
- A test of stable sorting asserts the exact sequence of comparator calls, or an integration test asserts exact internal scheduling order across independent async streams. A cleaner, equally valid implementation returns the exact right result and fails the test.
- **Overfitting garbage to a flawed test:** When a clean refactor or valid fix breaks an over-specified or stale test, the agent treats the test as infallible and hacks ugly special cases into production code just to make the test green—never stopping to check whether the test itself is unreasonable.

**Good**
- Give two distinct records the same sort key. Assert that all records survive, the keys are sorted, and the tied records keep their relative order. (A unique-key fixture would miss a stability regression.)
- **Test contracts and invariants, not internal choreography or contrived synthetic inputs:** Derive expected outputs from requirements or primary-source external effects—never by copying current code output. Do not abuse tests to pin down private helper structures, incidental call counts, exact mock timing/ordering across independent channels, or non-binding implementation details. Likewise, **constructing a bizarre input in a test never proves a supported path or real upstream can produce it**—verify reachability against requirements, call paths, or real observation instead of piling up permanent tests (and forcing defensive code) for contrived conditions already ruled out by the trust boundary.
- **Delete style-locking assertions & audit failing tests before distorting clean code:** If an assertion only constrains *how* code is written and protects no binding requirement (or its behavior is already covered), **delete it** (rewrite it to assert the external effect only if deleting it would miss a consequential regression). A failing test only proves *disagreement* between code and test—never assume the test is automatically right. Before adding workarounds to make a failing test pass, inspect whether the test relies on a stale mock, hidden scheduling assumption, or over-specified internal detail; when independent evidence shows the test itself is wrong or overly brittle, **fix or remove the bad test** rather than overfitting production code to it.
- Keep diagnostic probes local to an investigation. Add a permanent test only when you can name a consequential regression that escapes existing checks.

---

## 3. Adversarial Fuzzing of Trusted or Contracted Boundaries

**Bad**
While reviewing an internal typed SDK, the reviewer acts like a CTF attacker: hand-crafting impossible inputs that no real exchange or supported caller ever emits (e.g., setting a contract face value to `0`, mutating a valid output struct in-place and feeding it back in, or injecting contradictory rules under the same synthetic revision), then blocking acceptance until defensive special cases are added for every contrived permutation.

**Good**
Identify the **trust boundary** first, then trace which path establishes each invariant:

- **Across a trust boundary** (public HTTP/WS endpoints, external wire/exchange decoders, CLI/file ingress, auth/safety gates): validate inputs against the receiver's contract (types, bounds, required fields) at the first entry point—do not drop entry validation merely because an external upstream has documentation.
- **Inside already-validated internal domain objects**: once all supported construction paths enforce an invariant, downstream computation modules may rely on it. Do not demand duplicate defensive guards inside every module by hand-mutating an internal struct; only require a fix when a supported caller path can actually bypass the invariant, and fix it at the **first breach**.
- Keep fault injection honest: injecting a synthetic fault proves only the **consequence if it happened**, never that a supported path can emit it. Mark unverified triggers as hypothetical and withdraw findings ruled out by the trust boundary and upstream contract.
- Match rejection granularity to the contract: if partial success is supported, report the invalid record and preserve independent valid records; if atomicity or safety requires it, reject the whole operation before publishing any part. Never guess a repair.

---

## 4. Moving the Acceptance Criteria Between Reviews (and Patch-Stacking Collapse)

**Bad**
An importer must reject two different prices for the same record ID. The fix passes. A second review now probes other fields and requires rejection whenever *any* field differs. Once that patch lands, a third pass probes partial records where one omits a timestamp and demands cross-record merge rules plus zero-value guards. Every finding is locally logical, yet nobody agreed on a merge policy—each pass stacks new special cases until a 30-line validator collapses into an unmaintainable mini-engine.

**Good**
Verify the price conflict in both input orders. If reversing the records accepts conflicting prices, the original defect remains open. If both orders reject the conflict and all agreed checks pass, close the review. Route the real insight about cross-record merge semantics to the owning stage's backlog instead of encoding an unapproved policy as a current-stage patch and test.

### Three-Bucket Triage (Channel Rigor Without Scope Creep)

Strong logical analysis should surface real edge cases **without** turning every logically constructible edge case into a current-stage patch:

| Bucket | Criteria | Action |
| :--- | :--- | :--- |
| **Blocker** | Breaks a binding requirement, safety invariant, or supported caller path (with location, trigger, expected vs. actual, and impact) | Must fix before acceptance |
| **Defer to Owning Stage** | Valid edge case or unagreed semantics whose real owner is a later phase (e.g. live adapter, reconciliation layer, future spec) | Record once in that stage's backlog; **zero code/test patches now** |
| **Drop** | Synthetic extreme with no producer evidence outside the contract's threat model, equivalent valid design, or taste preference | Omit from fix list |

### Initial review

- Start from the agreed goal, constraints, exclusions, baseline, and complete in-scope candidate. Derive expected behavior independently of the author's tests and prior verdicts. Trace dependencies only as far as needed to settle an in-scope question.
- Report known blockers together, grouped by cause. For each, cite the requirement or established caller behavior, location, trigger, expected and actual result, and consequence. A supported path through the code can establish a failure. For a spec, show the contradiction or the required decision a caller cannot make.
- If a mandatory check could not run, name it and what remains unverified. Keep the verdict open on that point. Put valid out-of-scope insights in **Defer to Owning Stage** so the insight is preserved without triggering an unapproved patch round. Flag serious unrelated safety risks separately and promptly.

### Fix verification, complexity alarm, and closure

- **Two-pass default & evidence reuse:** Pass 1 surfaces all blockers; Pass 2 verifies those fixes, affected boundaries, and required checks on the final artifact. Reuse earlier evidence while its inputs, binaries, dependencies, and assumptions still hold. **Do not treat non-semantic mechanical/tool friction as a logic failure:** formatting, whitespace, or a test-only header rename that fixes static-analyzer compile-context inference (with zero production or assertion-semantic change) does not consume a repair round and only requires re-checking the affected build/lint/test targets, not re-running unrelated full suites (genuine logic/UB findings from static analyzers remain substantive blockers). Carry criteria across agents unchanged.
- **High bar for a new blocker in Pass 2:** State **what changed or what evidence was missed** and why it breaks an existing obligation. A newly demonstrated regression qualifies; a fresh synthetic probe against unagreed semantics or another reviewer's preference goes to **Defer** or **Drop**.
- **Complexity alarm (circuit breaker) & repeated-failure diagnosis:** If a proposed fix requires inventing a new concept, cross-record merge engine, or proliferating special-case flags inside a narrow module—or if the same module keeps failing across rounds or fixes undo earlier fixes—**stop stacking case-by-case patches immediately**. Lay all verified findings from prior rounds side-by-side along one user-visible path and identify which single underlying assumption is wrong (state ownership, identity distinction, dependency direction, or failure blast radius). If a sound contract keeps failing under the same approach, reconsider the implementation design inside the frozen contract rather than amending the spec to fit broken code; if the boundary itself conflicts, preserve the last accepted baseline and escalate to the decision owner.
- **No merge on skipped mandatory checks — distinguish run outcomes and cap reruns:** A check skipped or aborted by runner instability or concurrency overload is **unverified**, never passing. Apply explicit evidence boundaries when rerunning:
  - *Passed under agreed conditions:* record as passed.
  - *Skipped or aborted due to environment failure:* record as unverified; fix the environment and rerun under the original conditions.
  - *Failed first, passed on identical rerun:* preserve the first-failure evidence, mark as flaky, and handle per project policy.
  - *Failed under concurrency, passed serially:* serial execution helps diagnose, but if concurrency is part of the acceptance scope, the check remains unverified until it passes under concurrency.
  - *Same blocker persists with no new evidence:* stop fruitless retries, report the blocker and unverified scope, and leave the affected acceptance item open.
- **“No findings / no changes needed” is a complete, valid outcome:** Close as soon as blockers are resolved and required evidence is present. A valid verdict is “No blocking findings” (or, when triaging optional feedback, “Adopting zero suggestions”). Never invent nitpicks, speculative edge cases, or busywork edits merely to appear thorough or justify a review pass. For a review-only request, report the verdict and stop; leave implementation and further review to the requester.

---

## 5. Reusing a Guarantee After Its Assumptions Change

**Bad**
A search switches from a complete enumeration to a sample, yet an empty result still triggers an action reserved for proven absence.

**Good**
- Verify a method's assumptions against actual inputs, version, coverage, and stopping conditions. After any adaptation, recheck downstream filtering, ranking, and decisions that relied on the old guarantee.
- Keep `unknown` distinct from a confirmed negative. Retain unresolved possibilities when completeness matters, and require positive evidence before acting on a precondition.
- When model and observation disagree, trace the first divergence through source freshness, decoding, units, computation, and publication. Report the limits of any negative result (timeouts, caps, incomplete scans).
