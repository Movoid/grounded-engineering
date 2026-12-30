# Verifier Priors & Grounding

In an autonomous agent loop, the verifier plays the role of the RL reward function. **If the verifier is noisy, circular, or gameable, more iterations degrade the result instead of converging.**

## Why LLM-Only Verifiers Fail

1. **Unstable prior**: Without external ground truth, an LLM's judgment drifts across turns — praising a design in one pass and nitpicking it in the next.
2. **Circular self-confirmation**: When the agent writes both the code and tests from the same assumptions (e.g., wrong units, invented mock payloads, substring checks instead of real parsing), green tests merely certify the wrong assumption.
3. **Closed-loop collapse**: Two LLMs reviewing each other without an external oracle either converge on hallucinated consensus or oscillate endlessly without progressing toward the real goal.

## Evidence Types by Claim

Choose evidence by the claim it can establish. Define the milestone's acceptance criteria before acting, then match each critical claim to its check or source. Distinguish **specified behavior**, **observed behavior**, and **decisions reserved for the owner**—a milestone passes only when all required conditions are met:

1. **Executable / Empirical Oracle (observed behavior)**
   - Compilers, type checkers, linters, sanitizers.
   - Black-box contract tests derived from independent specifications or real fixtures.
   - Reproducible runtime measurements, benchmarks, or deterministic simulators (with real costs/constraints included).
2. **Primary Source Ground Truth (specified behavior & authoritative facts)**
   - Official docs, protocol specs, upstream source code, live system state, or raw data.
   - Inspect primary sources directly; summaries and memory do not count.
3. **Independent Unprimed Review (complement only)**
   - A fresh reviewer inspecting the complete deliverable against authoritative inputs and concrete invariants.
   - Useful for catching spec gaps and edge cases; **never** proof of runtime correctness or a substitute for #1 or #2.
4. **Human Owner (reserved decisions)**
   - Required whenever correctness depends on human intent, risk tolerance, priorities, requirement changes, or authorization.

### Dynamic & Runtime Verifiers (Beyond Functional Tests)

**Shift verification left into deterministic tools first:** Anything provable by a compiler, strong type system, static analyzer, or sanitizer must be enforced by those deterministic tools—never by LLM eyeballing or ad-hoc runtime checks. Invest early in **fast, one-command local verifier scripts** (e.g., incremental `ASan`/`TSan` build-and-test presets) because building a deterministic verifier costs a fraction of debugging subtle memory/concurrency bugs by hand. Likewise, **be cautious with untyped glue scripts (e.g., untyped Python)** for non-trivial verification or build harnesses: prefer typed/compiled tools where practical, and when Python is used, add full type annotations and run strict `mypy`/`pyright`.

Passing normal unit or integration tests only proves one happy-path schedule. Whenever memory safety, concurrency, resource lifetimes, or long-running stability matter, pair functional tests with **runtime/dynamic verifiers** suited to the stack:

- **Language-specific sanitizers & runtime detectors**:
  - *C / C++*: `ASan` / `LSan` (memory & leaks), `TSan` (data races), `UBSan` (undefined behavior).
  - *Go*: `go test -race` (data races), `pprof` heap & goroutine leak checks.
  - *Rust*: `Miri` (UB/aliasing in `unsafe`), nightly `-Z sanitizer=address|thread`, `Loom` (concurrency interleavings).
  - *Python*: `-W error::ResourceWarning` (unclosed files/sockets), `tracemalloc`, `faulthandler`, strict `mypy`/`pyright`.
  - *JS / TS*: heap snapshot & handle-leak soak across repeated cycles, strict `tsc --noEmit`.
  - *JVM*: JFR / heap & thread-dump leak checks, `JCStress` for concurrency.
- **OS-level long-run probes (language-agnostic)**: Sample open file descriptors (`/proc/<pid>/fd`), RSS / cgroup memory across repeated session lifecycles (catches reachable-but-unbounded growth that exit-time leak detectors miss), and verify zero orphan child processes after shutdown or cancellation.
- **Calibrate the detector & match check scope to the property**:
  - Confirm with a tiny positive probe (a small known violation) that a static/build check or dynamic detector actually enforces the intended property at the required scope—for example, a build-system cycle check may only check inter-target graphs and miss intra-target directory cycles.
  - Distinguish **compile-time proofs** from **dynamic runtime checks**: race/memory detectors (`TSan`, `ASan`, `go test -race`) only inspect paths actually executed. When reporting a passing dynamic check, state the exercised workload, paths, and conditions, and separate third-party/tool artifacts from own-code defects without silently suppressing real bugs.

## Anti-Hacking & Overfitting Guards

Even a strong executable verifier can be gamed—or leave blind spots outside what it observes (**passing checks ≠ meeting requirements**):

- **Unobserved requirements (beyond green tests)**: Automated tests and linters only prove the properties they can observe. A candidate that passes every check can still fail real requirements via unexercised concurrency/lifetime hazards or non-behavioral engineering regressions (stringly-typed/positional shortcuts, duplicated domain literals, brittle casts, leaky boundaries). Close the gap with requirement-grounded inspection of the actual deliverable after independent behavioral checks pass.

- **Hold-out separation**: For search/optimization loops (strategy discovery, hyperparameter search, prompt/code tuning), split evaluation into an iterative dev/validation set and a **sealed hold-out set** that never feeds back into the loop.
- **Check the oracle's own defeaters — and protect acceptance criteria**:
  - *Over-specified*: rejects an equally valid conforming implementation.
  - *Vacuous*: still passes when core logic is deliberately broken.
  - *Mock drift*: tests a mock whose behavior diverges from the real system.
  - *Rule for modifying a verifier*: A candidate failure only proves disagreement between candidate and check. Before changing a test, threshold, data scope, or timing boundary, cite the **independent evidence** showing the old check misjudges the agreed requirement; obtain owner approval before changing an owner-defined requirement. After editing a verifier, recheck known-good and known-bad cases, and rerun comparative baselines under the revised check (or explicitly note that old and new measurements are not directly comparable).
- **Whole-system verification**: Passing isolated unit checks on components A and B does not prove A + B works end-to-end. Verify the integrated boundary separately.
- **Modality-matched verification (avoid proxy-only checks)**: When acceptance depends on perceptual, visual, or interactive quality, structural or API-level assertions alone are weak proxies. Pair them with direct observation of the actual rendered or live user-facing outcome so green proxies cannot certify a broken or degraded experience.
- **Verify each slice before batching**: Merging multiple parallel streams into one large batch before hitting the external verifier hides cross-stream regressions and widens the blast radius. Gate each thin increment against the real verifier before advancing to the next.

## Reliable Priors

Keep four epistemic categories distinct so defaults never masquerade as facts:

1. **Binding constraint** — explicit user or contract requirement.
2. **Verified fact** — directly observed in primary sources, code, or execution output.
3. **Engineering default** — sensible baseline that yields to contrary evidence.
4. **Hypothesis** — unverified assumption that must be tested against an external verifier.

For every consequential prior, know its **Basis** (primary source or measurement), **Applicability** (scope and premises), and **Defeater** (what observation would overturn it). Leave missing or conflicting evidence explicitly `Unknown` rather than voting it into certainty.
