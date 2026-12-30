# Library Selection, Upstream Bugs & Upstream-Grounded Constraints

Practical playbook for adopting mature libraries instead of hand-rolling fragile wheels, handling upstream bugs cleanly, and grounding every external limit or mechanism in real upstream behavior instead of invented local numbers.

---

## 1. Library Selection, Anti-Hand-Rolling & Upstream Bugs

**Bad ("Too Early for a Library" & "Dodge an Upstream Bug by Hand-Rolling" Traps)**
- Deciding that "for v1 / early stage, pulling in a mature library is overkill," and hand-rolling an HTTP client, SSE client/server, streaming parser, WebSocket framer, CLI parser, log rotator, cryptography, or custom LLM chat loop instead of adopting an existing library or Agent Harness.
- Hitting a bug, race, or quirk in a mature library (e.g., libuv, TLS, HTTP, parser) and ripping it out to hand-roll a "simpler" custom replacement—trading one isolated, well-scoped upstream bug for dozens of hidden protocol edge cases, security pitfalls, and permanent maintenance debt.
- **Immediate capability cliff:** Hand-rolling a raw LLM loop instead of using a real Agent Harness produces a crippled "agent" with no real tool runtime, context management, retries, or sandboxing—just a bare LLM call.
- **Sunk-cost patch trap:** Once real requirements arrive (chunked encoding, reconnect/backoff, TLS, partial frames, auth, tool orchestration), the homegrown wheel is too entangled to swap out. The team gets trapped stacking brittle patches onto the custom wheel until progress stalls and forces a costly rewrite.

**Good**
- **Mandatory survey gate & authoritative Asset Inventory:** Before implementing any common protocol, parser, transport, crypto, storage, string/ASCII/time helper, runtime, or orchestration layer, **check the repository's authoritative asset sources first** (build manifests for what is actually linked, plus the project's asset index such as `AGENTS.md` for reuse entrypoints, verification commands, and bans), then survey the broader ecosystem. Update the corresponding asset index **only when reuse paths, dependencies, or usage contracts actually change** (updating source files rather than overwriting generated indexes), and strictly within your current write authorization—read-only reviews only report missing/stale entries.
- **Adopt the mature library even for a small slice:** If a mature library cleanly solves the capability—even if you only use 10% of it today—adopt it rather than hand-rolling. Calling a battle-tested library is far cheaper than owning a homegrown reimplementation that will later have to grow the other 90% through ad-hoc patches.
- **The only valid exception to hand-rolling:** The logic is genuinely trivial and **one-off**, or it is a thin, domain-specific rule layer (e.g., exchange-specific multi-window rate-limit rules tied to remote response headers) that no general-purpose library models.
- **Never hand-roll to dodge an upstream bug (Upstream-First → Local Mitigation → Fork Last):** In virtually every case, the bugs encountered in a mature upstream library are far fewer and easier to contain than the edge cases and blockers of maintaining a homegrown replacement. When an upstream bug hits:
  1. *Adopt an upstream fix first* whenever a clean upstream release resolves it.
  2. *Contain locally if upstream has no usable fix and the bug blocks active work* (build configuration, initialization order, or a minimal checksum-pinned build-time backport that keeps the upstream submodule/package clean).
  3. *Never fork and maintain a custom upstream repository* unless the ongoing cost of local compatibility workarounds is demonstrably higher than maintaining a fork.
  4. *Track every temporary workaround for removal:* Record each workaround in a dedicated project document (e.g., `docs/upstream-workarounds.md`) with the pinned version, upstream issue/PR link, local mitigation, and an **explicit removal condition** so it is re-checked and deleted once upstream ships a clean fix.
- **Keep dependency boundaries clean:** Prefer focused, minimal-dependency libraries over bloated kitchen-sink mega-frameworks, and isolate third-party library types inside internal `.cpp`/adapter layers so public SDK headers remain clean and replaceable.

---

## 2. Ground External Limits & Constraints in Upstream Reality (Never Invent Arbitrary Caps)

**Bad (Arbitrary Local Limits Disconnected from Upstream Reality)**
- Inventing a rigid local cap in a spec (e.g., "at most 8 total connections across both WebSocket and HTTPS reads" or "prove 24-hour pre-startup quietness inside a 30-second cold start") without checking what the upstream system actually limits—only to block your own workflow when legitimate startup requires 12 read-only HTTPS requests while the upstream actually caps WS connects separately from REST request weight.
- Requiring a vendored library to expose a custom hook (e.g., intercepting RFC 6455 passive `Pong` frames) without first checking whether the library supports it or whether the upstream's actual ping frequency (e.g., 1 per 20 s vs. a 5/s limit) makes the requirement unnecessary.

**Good (Separate Upstream Limits from Local Budgets; Ground Both)**
Ground upstream limits in authoritative upstream evidence. Use a local estimate for an unknown upstream limit only as a fallback, and label it as an estimate. Establish local resource, reliability, safety, and authorization budgets independently. Adapt within both sets of constraints. If the required workflow cannot satisfy both, surface the conflict before proceeding.

1. **Investigate the real upstream/external system first:** Check authoritative primary sources (official docs, response headers, live metadata endpoints, and the pinned library's actual public headers). Model upstream limits along the upstream's **real** dimensions (e.g., separate WS connection caps from REST weight/raw-request budgets; separate account-scoped order caps from IP-scoped weight caps). Leave unknown upstream values explicitly `unknown`.
2. **Prefer dynamic, feedback-driven adaptation when upstream state is unknowable statically:** When an external condition cannot be known ahead of time (e.g., shared egress IP usage, variable exchange load, or unreturned order counters on read-only endpoints), **adapt dynamically from authoritative runtime signals**—such as remote usage headers (`X-MBX-USED-WEIGHT-*`, `Retry-After`), ECN-style throttling when remaining headroom drops, or bounded probing—within known boundaries instead of treating one snapshot as permanent capacity.
3. **Use a local estimate for an unknown upstream limit only as a fallback—never confuse it with local budgets:** Only when an upstream limit cannot be determined from primary sources or runtime signals should you fall back to a labeled local estimate. By contrast, **local budgets**—caller deadlines, memory/queue caps, total retry budgets, and user-authorized spend/risk limits—are established independently from caller contracts, measurements, and user authorization; never silently relax a local deadline or user authorization to fit an upstream wait (e.g., a 60 s `Retry-After` inside a 3 s caller deadline ends the synchronous attempt instead of extending the deadline or retrying early), and never invent an arbitrary local cap that contradicts the workflow's own required steps.
