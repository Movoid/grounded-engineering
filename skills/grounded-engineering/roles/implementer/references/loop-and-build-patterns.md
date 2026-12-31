# Loop Patterns

Keep loop structure as light as the task allows. A direct, low-risk change needs no loop.

## Slice by External Verifiability

Long-horizon work stalls when verification is deferred to the end. Structure work around fast, grounded feedback:

1. **Match slice scope to the primary risk**: When risk lives inside an isolated module or algorithm behind a stable contract, verify it fast with module contract tests and sanitizers while keeping the planned integration seam explicit; when risk lives in a cross-layer seam (e.g., cancellation releasing host capacity), hit the minimal end-to-end boundary immediately. Project-mandatory full checks still apply at delivery.
2. **Explicit acceptance criteria per milestone**: Define the milestone's required conditions before acting and name the concrete check or primary source for each critical claim (a milestone passes only when all required checks pass—e.g., speedup cannot excuse output regression or a blown memory budget).
3. **Freeze boundaries, keep internals reversible**: Lock down shared interfaces and data contracts first; let local implementation details evolve against the verifier.
4. **Drive next steps from observed output**: Do not pre-plan speculative branches five steps ahead; let actual verifier results pick the next move.

## Composable Moves

Use only the moves needed right now:

- **Investigate**: Gather primary-source facts or run a discriminating experiment to resolve a material unknown.
- **Plan**: Define observable outcomes, interface boundaries, per-milestone verifiers, and **mandatory stopping conditions** (both Success Exit and Circuit-Breaker Stop) before acting.
- **Act**: Make the smallest coherent change that advances the milestone and yields observable feedback.
- **Verify**: Run the external verifier and read raw outputs (never paraphrase away errors or edge failures). Before closing a milestone, check the final deliverable against each affected obligation, confirm all applicable mandatory checks passed under agreed conditions, and name any remaining gaps.
- **Review** *(optional, for high-stakes designs or final integration)*: Start in a fresh, unprimed context with authoritative inputs and the complete subject; separate concrete defects from preferences; return fixes to the same reviewer rather than shopping for a pass.

## Build Efficiency, Cache Reuse & Test Isolation

Keep iteration loops fast **without compromising acceptance validity**—separate build-cache lifecycle from per-test runtime isolation:

- **Reuse incremental build trees & shard across parallel roles (never `mktemp`-copy repos):** Build and test inside fixed named build directories (`build/dev`, `build/asan`, `build/tsan`). When roles or tracks run concurrently, prefer separate persistent `git worktree` checkouts (each with its own fixed build directories) to isolate writes without serial lock handoffs. As a conditional optimization, a shared compiler cache (e.g., `ccache`/`sccache` with path normalization) may speed cross-worktree builds—verify cross-tree hits, header-change rebuilds, and debug-path fidelity before relying on it (cache hits never prove two tested artifacts are equivalent). Never `mktemp`-copy the repo for routine checks, and never let concurrent jobs write the same mutable build directory.
- **Isolate per-test runtime state cleanly:** Test databases, sockets, ports, and temporary outputs have a different lifecycle from build caches—isolate them per test case or worker using framework-managed unique temp directories (e.g., `pytest tmp_path`), never sharing mutable runtime state across tests.
- **Tier test suites by measured cost, parallelize within shared host budgets, and verify required-set coverage:** Keep routine fast suites limited to lightweight unit/contract checks and move multi-process, real-clock, heavy-I/O, or endurance checks into `heavy`/`soak` tiers based on measured wall time and contention (rather than masking misclassified slow tests with scheduler `COST` tweaks). Size parallelism to the host's **shared** CPU/RAM budget across concurrent roles, reserving serial execution for tests contending on exclusive timing or resources. **Coverage guard on tier/filter changes:** before and after changing labels, filters, or concurrency, list all required checks and compare the actual selected test sets (e.g., `ctest --show-only=json-v1` with the same filter) against executed runs or valid reused evidence—`--no-tests=error` catches only empty selections, not silently dropped required tests. Explicitly record which job executes every required `heavy` check; missing, skipped, or stale required checks never close acceptance, and changing acceptance scope requires peer consensus/owner approval. If parallelism exposes hidden port/temp-dir/state collisions, fix isolation or stop and report.
- **Targeted checks during iteration; valid evidence on the final candidate (no blind full reruns):** Use targeted/filtered checks (affected build target + test filter) while iterating. On the final candidate, ensure all mandatory checks have valid evidence—re-run **affected** checks when a later edit, dependency update, or environment change invalidates an earlier result, and **reuse valid evidence** for independent targets whose inputs, binaries, and conditions did not change rather than blindly re-running unrelated suites on every minor edit (run the full suite when required by project policy or when shared foundations changed). Never overwrite first-failure evidence with a passing rerun; redirect verbose build/test logs to a file and print only the summary or first failure so tool output does not trigger compaction thrashing.

## Parallel vs. Sequential Iteration

- **Parallelize** independent work: separate modules behind frozen interfaces, or parallel candidate hypotheses evaluated against the same read-only benchmark/dataset.
- **Serialize** coupled state changes: shared schemas, overlapping file edits, or steps where step 2 depends on step 1's empirical result.
- **Join explicitly**: Always run an integrated verifier after parallel branches merge.

## Pivoting and Stopping

- **Mandatory stopping conditions (never start without them)**: Before executing any task or loop, write down both:
  1. **Success Exit**: the exact verifiable criteria that end the task—once met, deliver/report and **stop** (never silently roll into the next unapproved phase).
  2. **Circuit-Breaker Stop**: max retry/review passes, scope/dependency boundaries, or blocker triggers that force an immediate halt and escalation.
  Context compaction can silently erase an unwritten task boundary; explicit stopping conditions are the safeguard against unbounded drift that damages the original goal.
- **Pivot on refuted premises (and count informative negative results as progress)**: An experiment makes progress when it improves the target, rules out a credible hypothesis, narrows the failure scope, or resolves an unknown that changes the next choice. When repeated local fixes fail the same verifier, step back and question the upstream layer (premise, interface boundary, algorithm, environment, or the verifier itself) instead of patching symptoms; when a verdict gives little direction, seek a discriminating observation or test a different approach.
- **Keep history lightweight**: Plain Git commits and brief notes of what failed (and what each negative result ruled out) are enough to avoid repeating dead ends — no custom trace engine needed.
- **Stop and escalate**: Stop repeating attempts that improve neither the outcome nor the evidence. Halt the loop and report concise evidence + options to the human when feasibility is refuted, authority is missing, irreversible external side effects are at stake, or no justified next step remains within scope and budget.
