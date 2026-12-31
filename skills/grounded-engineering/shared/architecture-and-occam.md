# Architecture, Occam's Razor & End-to-End Measurement

Practical playbook for structuring decoupled systems and directories for progressive disclosure, applying Occam's Razor to architecture/security/operational mechanisms, right-sizing change scope, and optimizing strictly from end-to-end measurements.

---

## 1. Layered Decomposition, Directory Layout & Context-Budget Economics

**Bad (Monolithic Single-Pass Delivery & Flat/Prefix-Grouped Directories)**
- Asking one agent to design and deliver an entire 5-subsystem application in one shot. Context limits and compaction dilute a ~100-unit attention budget to ~20 units per subsystem, producing shallow, tangled code.
- Coupling domain logic, transport/HTTP, persistence, and UI in the same modules so a small feature change requires reading the whole repo and editing 20 files, triggering cross-cutting regressions.
- Blindly forcing a single architectural template onto every problem (e.g., adding a daemon/server to a pure local CLI tool like `grep`, or forcing a single-host server pattern onto a distributed consensus system).
- Dumping dozens of files into a single flat directory, or simulating module boundaries with filename prefixes (`mod1_a.cpp`, `mod1_b.cpp`, `mod1_c.cpp`, `mod2_a.cpp`) instead of organizing by real architectural boundaries.
- **Low coupling without high cohesion (fragmented scatter):** Satisfying "decoupling" by shattering one functional domain across multiple peer top-level directories, leaving orphan utility files floating in the source root outside any owning module, or dumping multiple vendors' wire logic flatly into one generic folder—so a single domain change forces hunting across 4+ scattered locations even though dependencies are acyclic.

**Good**
- **Prefer contract-decoupled layers (`SDK / Libraries → Server / Host → API / Event Stream → Client`):** For stateful or interactive systems, separate reusable domain logic and typed models (SDK/libraries) from runtime lifecycle and state ownership (Server/host, replaceable by third-party servers), expose a narrow versioned API/event contract, and keep Clients thin and decoupled.
- **Apply recursively, never dogmatically:** Choose the topology that fits the problem (a local CLI needs no server; a distributed system uses its own topology). Inside a large system, apply layering recursively—each subsystem may use its own right-sized internal architecture as long as the boundary between subsystems is a narrow, typed, blind-writable contract.
- **Invest full depth per decoupled subsystem (5 × 100 > 1 × 100) and reassess oversized changes:** Deliver and verify one decoupled layer at a time so each subsystem receives full engineering depth. Treat sizing numbers (e.g., `~10–15` core scenarios, `1–2` owning modules) as **reassessment signals**, not mechanical gates: when a proposal bundles 4+ specs or dozens of scenarios across multiple seams, check whether distinct responsibilities can be split cleanly into independently verifiable slices; if a cohesive single-contract change legitimately has 18 scenarios, keep it intact rather than splitting into interdependent fragments. Pair this with the binding **Integration Alarm** in [../roles/architect/references/slicing-and-steering.md](../roles/architect/references/slicing-and-steering.md) so decoupled layers still wire into a working end-to-end slice regularly.
- **Design for high cohesion AND low coupling (balanced tree ownership + shallow acyclic DAG):** Never trade cohesion for shallow decoupling, and keep both width and depth balanced.
  - *Goal:* Organize ownership and directories as a **strict tree** (unique owner per file/state) and module dependencies as a **shallow, layered acyclic DAG** (thin stable value core → parallel cohesive domain SDKs → thin host/app composition), with 1–2 internal subdirectory levels inside SDKs for progressive disclosure.
  - *Non-Goal:* Avoid **too wide** (flattening into dozens of peer top-level directories or floating root utilities → low cohesion / scattered edits) AND **too deep** (long multi-layer wrapper chains `A → B → C → D → E` → high transitive coupling and ripple edits).
  - *Litmus test:* A change to one domain rule stays inside **one owning SDK** (high cohesion); swapping an upstream or unrelated domain touches **zero sibling domains** (low coupling), and continuing work never requires reading the whole codebase.
- **Mirror architecture in recursive directory structure — classify by function/layer, never by implementation detail:** Let the project's directory tree reflect functional responsibilities and architectural layers rather than flattening dozens of files into one folder or grouping modules via filename prefixes (`mod1_a.cpp`, `mod1_b.cpp`, `mod2_a.cpp`).
  - **Group and merge by functional role & architectural layer, NOT by implementation detail:** Do not group unrelated domains together just because they share a library (e.g., putting every SQLite caller into one `sqlite/` bucket), and do not scatter sibling implementations of the same functional domain across unrelated hosts just because their internal details differ.
  - **Use recursive acyclic subdirectories inside every SDK/subsystem:** Subdividing inside an SDK (`src/<sdk>/<component>/` or `src/<sdk>/<backend_or_emphasis>/`) is actively encouraged whenever a single SDK houses distinct sub-responsibilities, backends, or emphases (e.g., `trading/binance/orders/`, `storage/duckdb/` vs. `storage/sqlite/`, `execution/reconciliation/` vs. `execution/admission/`)—keep directory dependencies strictly **acyclic**.
  - **Create a new focused SDK when no existing SDK fits:** When decomposing a bloated host/app, first extract reusable capabilities into the existing SDK that owns that function/layer (distinguished by subdirectories if needed); if no existing SDK owns that functional layer, introduce a new focused SDK rather than forcing a mismatch or leaving the capability trapped in the host.

---

## 2. Layer Ownership: Avoid the "Anemic SDK + Bloated Host Monolith"

**Bad (Misapplied YAGNI, Scope Dumping & Fused Verification Harnesses)**
- **Misapplying "wait for a second caller" to architectural ownership:** Leaving real-world protocol transport, vendor rate-limit header/rule parsing, standard credential/PEM loaders, or venue-agnostic reconciliation inside the calling application/host because "only this host uses it today." The result is an **anemic SDK** (tiny pure-offline struct codecs) paired with a **bloated host monolith** that directly links raw HTTP/TLS/crypto libraries and hardcodes vendor wire details.
- **Path-of-least-resistance scope dumping:** Treating a previously delivered SDK as untouchable during an integration phase, so every real-world runtime capability discovered during integration gets piled into the host/app directory instead of extending the owning SDK cleanly.
- **Fusing one-off trial harnesses or offline forensic auditors into production runtime libraries:** Compiling a hardcoded single-symbol trial script or a 1,000+ line offline forensic log auditor directly into the live host library, bloating runtime dependencies, cognitive load, and blast radius.
- **Growing parallel runtime universes side-by-side:** Building a second SQLite ledger, runner, evidence writer, and probe binary next to an existing one inside the same host without an explicit consolidation or retirement boundary.

**Good**
- **Assign ownership by domain cohesion and dependency direction, NOT caller count:** YAGNI ("wait for a second caller") applies to *speculative business generalizations*, never to *domain-owned infrastructure*. Even with a single caller today, protocol transport implementations, vendor rate-limit/error parsing, standard credential importers, and venue-agnostic execution/reconciliation engines belong in the **SDK / reusable core layer**, not in the calling host.
- **Run the dependency-direction litmus test:** If a host/application target must link directly against raw low-level transport or crypto libraries (e.g., `httplib`, `MbedTLS`) or parse vendor-specific wire headers (`X-MBX-USED-WEIGHT-*`) that its SDK was supposed to encapsulate, the boundary is broken—push that capability down into the SDK/adapter layer.
- **Keep verification harnesses and offline auditors outside the runtime — and separate reusable transport utilities from the oracle chain:** Place trial drivers, fault injectors, and offline forensic auditors in `test/` or `tools/` (separate build targets) driving the **single real production runtime**—never fused into the production library and never re-implementing a parallel production loop. Reusable **lossless transport/plumbing utilities** (process launchers, namespace isolation, raw I/O capture) may be shared by responsibility as focused test-support sub-SDKs once real duplication exists (§3.3). Any component that can alter sample inclusion, deduplication, time windows, units, baselines, or expected values belongs to the **oracle chain**: `Verifier` must independently select, verify, pin, and calibrate the whole chain with a known-bad and a legal boundary sample (see [verifier-priors.md](../roles/verifier/references/verifier-priors.md)) rather than inheriting `Implementer`-authored helpers.
- **Treat SDK size imbalance as an investigation signal:** Avoid polarization where tiny shell SDKs sit next to overgrown monolith hubs. Extend the owning SDK cleanly when integration reveals missing domain capabilities; when granularity drifts out of balance, schedule a dedicated `Refactor & Extract` stage rather than piling workarounds around it, and retire superseded parallel stacks once no caller or rollback obligation remains.

---

## 3. Multi-Upstream Adapter Architecture (Functional-First, Conditional Mechanisms & Preparatory Refactoring)

When part of a system depends on external upstreams (vendors, storage engines, APIs, hardware), **always partition boundaries by functional responsibility FIRST and by upstream/backend SECOND**—because *which upstream or backend* is ultimately an implementation detail. However, **add adapter mechanisms conditionally** based on verified facts rather than building empty ceremony on Day 1:

- **Goal:** Keep core domain logic, algorithms, and hosts upstream-agnostic and composable, while allowing specialized callers to access upstream-native capabilities with full type safety and minimal churn when new upstreams arrive.
- **Non-Goal:** Do NOT build one giant per-vendor "God-Adapter" stuffing unrelated functions together (a vendor may only provide one capability, e.g., history without execution); do NOT build unused capability tables, write endpoints, or generic extension dispatchers for a single read-only upstream with no consumer; do NOT implement unscheduled upstreams early; do NOT copy literal analogy names like `ioctl` into domain APIs.

**Bad ("Vendor-First God-Adapter", "Hardcoded Monolith", or "Premature Empty Framework")**
- Organizing directories or interfaces by vendor first (`vendor_a/{history,stream,execution}`) or forcing every vendor to implement one monolithic adapter interface even when Vendor B only supports one function.
- Hardcoding Upstream A's wire fields, units, rate-limit headers, or quirks directly into core business logic, ledgers, or the runtime host—so changing Upstream A's unit or field name forces edits in strategies or ledgers.
- Over-building unused capability matrices and extension dispatchers for a single read-only upstream when a single concrete adapter module behind a narrow typed function signature already isolates Upstream A cleanly.
- Coupling domain logic/plugins to a single loading mechanism (e.g., forcing every module through out-of-process dynamic plugin IPC even when trusted built-in modules need in-process optimization).

**Good (Functional-First Boundary + Upgrade Mechanisms on Evidence)**
1. **Partition by function first, upstream second:** Define a narrow, cohesive boundary per functional domain (e.g., historical source vs. live stream vs. execution), and place concrete upstream implementations underneath each function.
2. **Scale the adapter mechanism to verified facts:**
   - **Single read-only upstream today:** Give Upstream A's adapter full ownership of wire fields, pagination, units, and error mapping, returning clean typed domain data behind a narrow signature. *Litmus test:* if Upstream A changes milliseconds to microseconds while domain time semantics stay unchanged, edits stay strictly inside A's adapter and contract tests. (Conversely, if business semantics change—e.g., trade time to visible time—review the domain contract explicitly rather than hiding it as a unit conversion.)
   - **Actual capability differences needed by callers:** Two equivalent backends that implement the same contract (e.g., chosen at build time) need only a shared narrow interface—no unused runtime capability table. Expose explicit **`capabilities`** and verify unsupported-path errors **when callers must select sources, validate requests, or choose fallbacks based on actual support differences**; keep the **common isomorphic core** compact and value-oriented with zero vendor leakage.
   - **Verified need for upstream-unique operations or fine-grained events:** Add a **domain-named, strongly-typed escape hatch** (e.g., `invoke`/`control`/`extension`, never literal `ioctl` or untyped JSON bags), failing fast on unsupported upstreams.
   - **Recursive adapter composition:** When multiple adapters must combine (e.g., merging two streams into one adapter), keep the cold composition/I/O boundary open-set (thin interface / type erasure) so new upstreams or combinators require zero core recompilation, while keeping hot-path data compact.
3. **Preparatory refactoring when duplication already exists:** If two active paths (e.g., live and replay) already duplicate the same policy or rounding rule, extract the single shared rule *before* adding a new branch—preserving observable behavior first, verifying the new rule second, and retiring the old duplicate path—without building a speculative generic rule engine.
4. **Decouple domain logic from execution/loading mode:** Keep extensible business logic (e.g., strategies, transforms) pure behind a narrow contract so the host can bind trusted built-ins in-process for full compiler optimization OR isolate untrusted extensions in a plugin/sandbox without rewriting the logic.

---

## 4. Occam's Razor: Right-Sizing Architecture, Security & Operations

**Bad (Over-Engineering, Security Ceremony & Patch-Stacking)**
- Designing an 80 KB grand-unified SDK covering 15 unscheduled product families, multi-tenant in-process ACLs, or relocatable package-distribution pipelines before a single real vertical slice runs.
- Adding security or operational ceremony (e.g., forcing `/etc/` root-owned paths, `sudo`, or dedicated daemon accounts for a single-user local tool; or forcing users to manually extract 32-byte raw binary seeds from standard PEM files) that adds real friction without actually closing the threat model.
- Introducing lock-free queues, custom memory arenas, vendored-library patches, or distributed message brokers without profiling or primary-source evidence that existing mechanisms are inadequate.
- Letting each review round add another locally logical defensive guard for synthetic edge cases until a clean, single-purpose module swells into a brittle mini-engine that collapses under its own special cases.

**Good**
- **Apply Occam's Razor to every mechanism:** Do not multiply privilege boundaries, config files, library patches, or deployment ceremony beyond what genuinely closes a concrete threat or requirement under the actual execution identity. If a safeguard adds setup or runtime friction (e.g., requiring `sudo` or `/etc/` edits for a single-user local process) without materially strengthening the real boundary over a simpler native primitive (e.g., a fixed XDG user path that ignores `--config` plus enforced `0700`/`0600` permissions), choose the simpler mechanism and defer OS-level multi-user isolation to the production deployment layer (e.g., `systemd`) when hosting actually demands it.
- **Accept standard user-native formats at boundaries:** Never push RFC byte-slicing or format conversion onto users just to save 25 lines of strict, fail-closed parsing code inside a venue-specific importer.
- **Keep the first vertical slice minimal and route future edge cases cleanly:** Prototype the smallest uncertain piece to settle feasibility before committing to a large abstraction. When an edge case genuinely belongs to a later layer, route it to that layer's backlog instead of stacking defensive complexity onto the current layer. Gate every major generalization behind an explicit current requirement or verified downstream need.

---

## 5. Performance Optimization & Resource Budgets: Measure End-to-End First

**Bad**
- Assuming a compact on-disk index fits in RAM without counting decoded state, temporary copies, or old/new overlap during swaps.
- Running a warm microbenchmark that excludes index construction and cache misses, then reporting its speedup as the speedup of the whole workflow.

**Good**
- **Estimate peak resource cost honestly** at supported size and density—including decoded state, temporary copies, and swap overlap; count shared allocations once and check downstream operations at that scale.
- **Profile the end-to-end workflow first.** Eliminate duplicate work, excess copies, or missing bulk operations before adding parallelism or swapping data structures, and recheck the bottleneck after integration.
- **Define the primary metric and hard limits up front.** Compare versions on paired inputs under the same budget, verify outputs, retain failures, separate cold and warm runs, and reserve unseen cases when tuning on feedback.
- **Report the exact measured scope.** An average throughput gain never excuses a violated hard latency, memory, or correctness limit. Stop tuning as soon as plausible gains fall within measurement noise.
