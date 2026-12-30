# Public Interfaces, State Ownership & Async Lifecycle

Concrete Bad vs. Good patterns for designing blind-writable contracts, preserving single-writer state integrity, and handling cancellation, retries, and invalidation cleanly.

---

## 1. Blind-Writable Interfaces vs. Leaky Implementations

**Bad**
- Header declares `double observe(void *state, double close);` without stating:
  - What units or range the return value must be in (`[0, 1]`? `[-1, 1]`? shares?).
  - Whether returning `0` means "do nothing" or "liquidate position".
  - Whether `NaN` is ignored or fatal.
  - Whether a missing field is encoded as `0.0` or has an explicit presence flag.

**Good**
- Use explicit tagged decisions (`NoChange` vs. `SetTarget(weight)`), explicit presence bitmasks or `std::optional<T>` for optional fields, fixed-width integer types at C ABI boundaries, and concise doc comments covering ownership, lifetime, units, and error semantics directly in the public header.
- Never promise guarantees an interface cannot actually verify (e.g., claiming `create(config)` validates upstream stream keys it never receives).

---

## 2. Duplicate State Owners & Overloaded Cursors

**Bad**
- `Venue` tracks its own cash/position balance while `Ledger` also tracks cash/position, and the HTTP handler computes equity from raw fills.
- One `seq` column represents both "request admitted" and "step committed", so a crash between admission and commit corrupts recovery or replays side effects.
- Long-lived SSE connections share the same 8-thread pool as `GET /status` and `POST /sync`, so 8 browser tabs lock up the entire server.

**Good**
- **Single Writer**: `Ledger` is the sole account calculator; `Venue` emits execution reports; HTTP handlers read committed snapshots.
- **Distinct Cursors**: `input_seq` (admitted) vs. `commit_seq` (committed ledger step, `committed <= admitted`) vs. `notification_seq` (global SSE stream).
- **Isolated Capacity**: Dedicated semaphore + extra worker threads for SSE streams, plus write timeouts, heartbeats, and shutdown wakeups.

---

## 3. Moving Responsibility Without Establishing a Gap

**Bad**
A new command supplies its own default because its direct caller passes no value. The shared service already resolves that default. Scheduled jobs and the command now disagree.

**Good**
- Trace both entry points through configuration, dispatch, and the shared owner, including implicit defaults and callbacks.
- Compare the cost and effect of keeping or extending the existing mechanism before adding a second one or moving ownership.
- In a design review, separate the requested outcome and binding constraints from interchangeable implementation choices.

---

## 4. Stale Completion, Lost Cleanup, and Unsafe Retry

**Bad**
A late callback clears the current job's busy state unconditionally. A quick fix returns early for stale jobs and leaks their worker permits. A timed-out write is retried blindly without checking whether it already committed.

**Good**
- **Separate permission to publish from responsibility to finish**: guard publication by operation identity and terminal state, while releasing each job's own resources exactly once even if its output is obsolete, the UI disappears, or optional logging fails.
- Keep cleanup with an owner that survives cancellation.
- Trace interrupted work through recovery and the **next** valid operation in the same process (retained state, queued notifications, available capacity).
- Before retrying an uncertain write, reconcile its effects using the original operation identity or rely on a documented idempotency guarantee; surface unresolved outcomes explicitly.
- **End-to-end deadlines, single-layer retry budgets, and backpressure** *(for network calls, async runtimes, and task queues)*:
  - **Propagate deadlines & scope cancellation by authority:** Deduct elapsed time (including queuing, backoff, and retries) from the caller's end-to-end budget. Identify what must stop by the deadline—waiting, publication, underlying work, or resource use—and propagate cancellation only within the caller's authority. For shared work, detach the departing waiter and let the operation owner apply the agreed cancellation and cleanup policy (each task still releases its own resources). If a required bound depends on a backend/library capability, check its pinned capabilities ([library-and-upstream-decisions.md](library-and-upstream-decisions.md) §1) before designing a workaround.
  - **Assign retry ownership to one layer:** Check existing retry policies in SDKs, proxies, and callers before adding another layer (three stacked layers of 3 retries amplify 1 request into `4 × 4 × 4 = 64` calls). If multiple layers must retry, bound the combined total attempts.
  - **Retry only recoverable failures:** Cap both total elapsed time and attempt count, and use exponential backoff with jitter.
  - **Define explicit overload behavior:** For queues that can accumulate work, specify whether capacity exhaustion blocks producers, rejects new requests, or drops stale work per contract—never allow unbounded queue growth.

---

## 5. Treating Every Notification as a State Change

**Bad**
A file watcher rebuilds a large index on every notification. A duplicate event discards a usable result; a failed rebuild leaves no way to retry.

**Good**
- Compare effective inputs or revisions, including dependencies that determine validity, before rebuilding.
- Reuse a completed result only while valid; publish a replacement only after success, and advance completion markers only for completed work.
- Preserve independent retry and invalidation paths. If correctness depends on time or the source has no reliable event, bound polling by scope, cadence, and lifetime.

---

## 6. Silent Clamping, Silent Fallbacks, and Premature Compatibility Glue

**Bad**
- Strategy returns `weight = 1.5` or `NaN` → engine silently clamps to `1.0` or `0.0`.
- Requested database file is missing on a read-only query → engine silently creates an empty database and returns `[]`.
- A catch-all handler routes any runtime exception (including programmer errors) into a degraded fallback path and discards the error silently.
- Project is pre-v1.0 with zero external users → upgrading `v1` to `v2` leaves behind `v1` routes, old CLI aliases, dual config keys, and dead submodules.

**Good**
- Invalid outputs fail immediately with a diagnostic naming the offending candidate/field.
- Read-only queries fail explicitly if the database is missing or locked; never mutate or fall back to another source.
- Separate expected environment/capability fallbacks from programmer bugs: only degrade on explicit, anticipated environment failures, and surface unexpected runtime errors loudly instead of masking them behind a fallback state.
- **Check actual compatibility obligations before deleting old paths:** Verify whether any supported callers, persisted historical data, version-coexistence windows, or rollback commitments still depend on the old format or route. When none exist, replace and delete obsolete code and dependencies cleanly in one atomic change; when obligations exist, use the minimal migration (e.g., readers accept new format before writers switch, verifying the rollback target can still read new data) and state the explicit removal condition for the old path.
