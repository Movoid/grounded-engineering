# Slicing & Long-Horizon Steering

Playbook for breaking large phases into independently verifiable, committable slices while preventing goal drift, endless offline micro-slicing, and premature operational hardening.

---

## 1. Slice by Structural Boundaries (Not Gameable Numbers)

Two opposite mistakes stall complex delivery:
1. **Oversized multi-seam proposals:** Bundling unrelated wire protocols, storage schemas, auth/CLI boundaries, and crash recovery into one mega-spec dilutes attention and multiplies cross-clause contradictions.
2. **Horizontal uncompiled fragments:** Splitting sibling modules across parallel workers *before* freezing shared headers causes field-name drift and painful big-bang merges.

**Choose the right slice shape:**
- **Per-SDK / Module Slice:** Deliver or refactor one decoupled library behind its narrow contract, verified by module contract tests + sanitizers—do not churn the top-level host on every isolated library change.
- **Vertical Integration Slice:** Wire completed SDKs into the real host/end-to-end flow and verify live/system boundaries (bounded by the **Integration Alarm** below).

**Judge every slice by three non-gameable structural tests** (numeric caps alone fail under Goodhart's Law):
1. **One-Sentence Responsibility Test:** Can you state what this slice owns in one plain sentence without *"and also..."* across unrelated domains?
2. **Single Failure-Domain & Rollback Test:** If this slice fails or reverts, does it isolate *one* subsystem/contract without discarding unrelated layers?
3. **Independent Verifier Test:** Can one focused verifier check it cleanly without pulling multiple unrelated subsystems into a giant mega-harness?

**High-Risk Seam Check:** Reassess splitting whenever one proposal crosses **2+ high-risk seams** simultaneously: (1) new external wire/exchange protocol, (2) new persistent storage schema or migration boundary, (3) new auth/credential/CLI/security-policy surface, (4) new concurrency, cancellation, or crash-recovery state machine.

**When NOT to split:** If a change passes all three structural tests—one cohesive responsibility, one rollback boundary, one verifier—keep it intact even if scenario count is higher than usual.

**Serial merge & header freeze:** Every slice must be independently buildable, verifiable, and merge-ready within current write authority before the next builds on top. Freeze and compile shared typed headers before fanning out parallel implementations.

---

## 2. Five Long-Horizon Anti-Drift Guardrails

1. **Goal Anchor & Mandatory Stopping Conditions:** Before every slice, state four lines: **End-to-End North Star**, **Direct Link** (how this moves the live application closer), **Success Exit** (exact stop criteria), and **Circuit-Breaker Stop** (retry/scope/blocker halt trigger).
2. **Integration Alarm (≤3 Unintegrated Libraries):** Let the **largest current uncertainty** dictate when to integrate (module risk → verify module fast; cross-layer seam risk → hit minimal end-to-end boundary immediately). After **3 consecutive bottom-up libraries** not yet wired into the main application, trigger a hard **Integration Alarm**: stop spawning more offline micro-libraries and wire what exists into the real host next.
3. **Fixed Remaining-Steps Countdown:** In the final half of a phase, list the fixed remaining steps to Definition of Done. Do not quietly add new feature requests mid-countdown (route new features to later phases)—while keeping any **broken existing commitment** as a current blocker rather than deferring it.
4. **Match Ops Complexity to the Owning Layer:**
   - *Offline / pure computation libraries:* verify determinism, exactness, and single-operation invariants—do not build OS-level orphan-reaper or crash-recovery harnesses for offline runs that simply rerun.
   - *Live Server / daemon layer:* verify supervision, graceful shutdown, crash recovery, reconnect loops, and legacy retirement **once**, on the real service that owns those lifecycles.
5. **Periodic Drift Check (Every 3 Milestones or After Compaction):** Before drafting the next spec, answer:
   - Did the main application / user-visible surface advance, or did we only add isolated offline code?
   - Is the gap between legacy and new parallel code shrinking or growing? (If growing, schedule retirement immediately.)
   - Is the next step the shortest path to a working end-to-end slice, or are we polishing an offline detail that can wait?
