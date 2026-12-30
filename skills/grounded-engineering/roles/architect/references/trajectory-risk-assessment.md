# Project Trajectory Risk Assessment

Lightweight, risk-driven methodology for spotting structural, scaling, integration, and operational failure modes **before** they become expensive rewrites—grounded in George Fairbanks' *Risk-Driven Architecture*, Gary Klein's *Pre-Mortem*, SEI *ATAM / LASR* lightweight evaluations, and *One-Way vs. Two-Way Door* decision framing.

---

## 1. Why Risk Assessment and Review Must Stay Separate

Reviews and risk assessments look similar—both inspect code and design to find problems—but merging them breaks both:

| Dimension | Review (Acceptance / Audit) | Project Risk Assessment (Trajectory / Pre-Mortem) |
| :--- | :--- | :--- |
| **Time horizon** | Present: does *this* change meet *current* commitments? | Future: what breaks when scope, scale, or uptime grows? |
| **Hypothetical inputs** | **Forbidden** to invent impossible/out-of-contract data to hack internal boundaries | **Required** to project plausible future scenarios (100× volume, new assets, 7×24 uptime, system merge) |
| **Burden of proof** | Reproducible violation of a binding requirement, safety invariant, or real upstream contract | Grounded extrapolation from current code structure, measurements, or known operational realities |
| **Output & authority** | Pass / Block verdict on the current deliverable | Prioritized risk register routed to **future-phase design prerequisites** (never blocks an already-compliant delivery) |

- **Never use a future-trajectory risk to block a compliant current milestone**, unless it is an irreversible **One-Way Door** being locked in *right now* (e.g., publishing a broken public ABI or permanent data format).
- **Never apply Review's "no hypotheticals" rule to Risk Assessment**, or you will stay blind to scaling cliffs, parallel-system drift, and 7×24 operational gaps until they explode.

---

## 2. The Four-Step Lightweight Risk Assessment

Run this at phase boundaries, before major integrations, or after several subsystems land independently. It should take minutes to an hour—not a multi-week formal audit.

### Step 1: Ground in Current Reality
Before imagining failures, inspect the actual codebase and measurements:
- Module layout, line counts, dependency graph, and which new modules are actually wired into the main application vs. isolated behind test targets.
- Real measured numbers from existing runs (throughput, message rate, peak RAM, file growth, build time).
- Which external boundaries have been tested against real upstream producers vs. offline fixtures only.

### Step 2: Run a Bounded Pre-Mortem Across Five Lenses
Ask: *"Assume this architecture ships into the next phase or production workload and collapses—what caused it?"* Constrain speculation to **five concrete lenses**:

1. **Scale & Resource Cliffs (Quantitative Extrapolation)**
   - Extrapolate real measurements to target workloads (e.g., 20 s capture = 7,579 msgs → 24 h ≈ 33 M msgs; does an in-memory loader OOM? Does a single log file grow unbounded?).
   - Distinguish **architectural cliffs** (O(N) memory, full-file DOM parsing, single-threaded bottleneck) from micro-optimizations (STL vs. custom hash map).
2. **Evolution & Coupling Traps (Sensitivity Points)**
   - Where will the *next* 5 features force cross-cutting edits? (e.g., hardcoding concrete asset names into a global `enum class` instead of separating dimension from asset identity; splitting one domain concept into incompatible types across sibling libraries).
3. **Parallel-System & Integration Drift**
   - Are old and new implementations growing side-by-side without a retirement plan? The longer two parallel universes coexist, the higher the merge seam and dual-maintenance tax.
4. **Operational & Lifecycle Gaps**
   - What works in a 20-second offline test that fails in a 4-week 7×24 run? (forced 24 h exchange disconnects, unbounded retry/backoff, log/recording rotation, crash recovery, process supervision).
5. **Unverified External Boundary Debt**
   - Which protocols or feeds are still fixture-only (e.g., private order/account streams vs. public market streams) and carry hidden schema, precision, or ordering surprises when first hit with real traffic?

### Step 3: Classify by Reversibility and Timing
Every risk must be classified before recommending action:

- **One-Way Door (Hard to reverse later):** Public ABI/wire format, persistent storage schema, core type hierarchy shared by many downstream modules. → *Act before the next dependent phase locks it in.*
- **Two-Way Door (Easy to swap later):** Internal container choice (`std::map` vs. `absl::flat_hash_map`), internal JSON parser behind a clean interface, local helper implementation. → *Defer until measured under real load.*

### Step 4: Route Each Risk to an Owning Phase and Minimal Action
Never emit an undifferentiated list of worries. Every risk entry must state:
1. **Current fact / measurement** (file, architecture seam, or measured number).
2. **Future trigger** (at what scale, feature, or uptime it breaks).
3. **Severity & Reversibility** (High/Med/Low · One-Way vs. Two-Way Door).
4. **Owning phase & minimal action** (what to do *now*—usually "nothing; keep current milestone moving"—vs. what prerequisite to lock into the *next* phase's spec).

---

## 3. Anti-Patterns in Risk Assessment

### Bad 1: Weaponizing Future Risks as Current Review Blockers
- **Bad:** A short-window offline replay library passes all specs. The assessor extrapolates that 24 hours of live traffic would OOM and blocks acceptance of the current milestone until a streaming engine is built.
- **Good:** Accept the short-window milestone as-is; record "streaming cursor interface required before long-horizon backtesting" as a **prerequisite for the next phase's spec**.

### Bad 2: Anxiety-Driven Over-Engineering (No Extrapolation, No Trigger)
- **Bad:** "STL containers might be slow someday—let's pull in Folly, lock-free ring buffers, and custom arenas right now."
- **Good:** Compare the real bottleneck order (storage format / streaming > parser > container), keep public headers dependency-free, and tie internal optimization to a measured workload and explicit trigger.

### Bad 3: Confusing Plausible Future Scenarios with Impossible CTF Hacks
- **Bad:** Claiming a "future risk" by inventing inputs that violate the upstream contract itself (e.g., an exchange emitting `contractValue = 0` or mutating an immutable in-memory struct).
- **Good:** Ground every hypothetical scenario in **plausible future reality**: 100× message volume, 50 new trading pairs, 24-hour WebSocket drops, merging legacy and new pipelines, or first contact with live private streams.
