# Typing, Wire Decoders & Configuration Boundaries

Concrete Bad vs. Good patterns for keeping strong types inside domain logic, parsing wire formats cleanly at the edge, and isolating configuration and safety policies.

> **Core Rule — Push Invariants to Compile Time; Match Protocol Extensibility & Resource Budgets:**
> - **Encode invariants in types, not repeated runtime checks:** Use strong types (`enum class`, newtypes/units, sum types, compile-time assertions/concepts) so illegal states fail to compile. Validate untrusted external inputs once at the edge; do not re-validate already-established invariants across every trusted internal layer (while still checking dynamic lifecycle/ownership state, such as whether an async callback still belongs to the active task, at publish time).
> - **Let the protocol decide unknown fields, and let the receiver's actual cost decide resource budgets:** Follow the declared schema—reject unknown keys when the protocol or local config is explicitly closed (e.g., `additionalProperties: false`), and ignore unconsumed extra fields in extensible upstream responses so loggers/auditors never invent a narrower protocol than the SDK. Never invent arbitrary element-count caps or overly narrow character allowlists on upstream-controlled lists; enforce distinct resource budgets where the receive path actually pays a cost (**raw frame/message size**, **decompressed size**, **nesting depth**, and **decoded memory**), reusing the decoder's built-in limits first.
> - **Be cautious with untyped glue scripts (e.g., Python):** Avoid letting untyped glue grow into complex orchestration, parsing, or test frameworks. Prefer typed/compiled tooling as complexity grows; when Python is used, annotate types strictly and verify them with `mypy`/`pyright`.

---

## 1. Stringly-Typed Branching & Untyped JSON Internals

**Bad**
```cpp
// Branching on a raw route string and manipulating untyped JSON maps internally
const bool sync = path != "/api/v1/data/verify";
for (const auto *key : {"expected", "missing", "inserted", "pages"}) {
  if (!sync && (std::string_view(key) == "pages" || std::string_view(key) == "inserted")) {
    continue;
  }
  totals[key] = totals.at(key).get<int>() + page.at(key).get<int>();
}
```

**Good**
```cpp
// Typed protocol constants + typed domain structs + explicit aggregation
struct Coverage { int expected = 0; int missing = 0; };
struct SyncResult { Coverage coverage; int inserted = 0; int pages = 0; };

void add_coverage(Coverage &total, const Coverage &page) {
  total.expected += page.expected;
  total.missing += page.missing;
}
```

**Why**: The compiler verifies field names and types; business logic no longer knows or cares about URL strings or JSON serialization.

---

## 2. Raw JSON as Internal Cache/State & `is_null()` Sentinels

**Bad**
```cpp
// Internal service stores raw JSON instead of typed structs, and uses json(null) for "not found"
std::map<std::string, nlohmann::json> summaries;
nlohmann::json snapshot(const std::string &id); // returns nullptr JSON when missing

// Caller reaches back into untyped JSON with throwing .at()
if (sessions.snapshot(id).is_null()) return missing();
const int64_t latest = summary.at("committed");
```

**Good**
```cpp
// Typed domain state internally; std::optional for absence; encode to JSON only at the HTTP edge
std::map<std::string, SessionSummary> summaries;
std::optional<SessionSummary> snapshot(const std::string &id);
```

**Why**: Keeps field renames compiler-checked, eliminates unexpected `json::out_of_range` exceptions in non-throwing `Result` paths, and avoids mixing serialization with business logic.

---

## 3. Mutating Input JSON to Spoof Fields for Another Parser

**Bad**
```cpp
// HTTP ingress mutates incoming JSON and fabricates a fake timestamp just to reuse parse_event()
body.erase("event_id");
body["available_at_ms"] = body.at("published_at_ms");
auto event = engine::parse_event(body);
```

**Good**
```cpp
// Separate typed decoders for distinct wire contracts; never fabricate placeholder fields
struct ProducerEvent { std::string event_id; EventPayload payload; int64_t published_at_ms; };
Result<ProducerEvent> parse_producer_event(const Json &body);
```

**Why**: Spoofing `available_at_ms` creates a latent time-leak bug if any downstream path forgets to overwrite it. Distinct input contracts deserve distinct typed parsers.

---

## 4. Repeated Key Lists, Silent `erase`, and Multi-Lookup Validation

**Bad**
```cpp
// Same keys hardcoded 3 times (validate loop, construct, erase loop); vague errors; silent erase
for (const auto *key : {"symbol", "venue", "interval"}) {
  if (!meta.contains(key) || !meta[key].is_string() || meta[key].get_ptr<const std::string *>()->empty()) {
    return invalid("Missing series metadata"); // doesn't say which key!
  }
}
OhlcvSource s{meta.at("venue"), meta.at("symbol"), meta.at("interval"), ...};
meta.erase("window_id"); // silently drops malformed window_id without validating
for (const auto *key : {"format", "venue", "symbol", "interval", ...}) {
  meta.erase(key); // easy to forget a newly added key!
}
```

**Good**
- Define each key constant once inside that codec.
- Use small single-lookup extraction helpers (e.g. a `Fields` reader or `take_required_string(meta, KEY)`) that find once, validate type/bounds, mark the key consumed, and return an error naming the exact offending field.
- Enforce the declared schema: in a closed configuration, validate optional fields when present and reject unknown keys; in an extensible response, validate required and consumed fields and skip only extensions the protocol explicitly permits.

---

## 5. Global String-Constant Dumping Grounds (`wire_names.h`)

**Bad**
```cpp
// src/wire_names.h — 100+ lines mixing unrelated modules' JSON keys & enum strings
namespace app::wire {
  inline constexpr char OPEN[] = "open";             // market bar field
  inline constexpr char BUY[] = "buy";               // side enum value
  inline constexpr char NO_CHANGE[] = "no_change";   // action enum value
  inline constexpr char AFTER[] = "after";           // HTTP query param
  inline constexpr char SESSION_ID[] = "session_id"; // session API field
  inline constexpr char SHARPE[] = "sharpe";         // research report field
}
// Every module includes wire_names.h and still passes raw JSON around:
const auto committed = summary.at(wire::COMMITTED);
```

**Good**
```cpp
// 1. Public domain header (session.h): ONLY typed structs & enums — zero JSON keys
enum class SessionState : std::uint8_t { Running, Stopping, Stopped, Failed, Interrupted };

struct SessionSummary {
  std::string id;
  SessionState state = SessionState::Running;
  std::int64_t admitted = 0;
  std::int64_t committed = 0;
};

// 2. Module-private codec (session_codec.cpp): field names & enum labels live ONLY here
namespace {
  constexpr std::string_view K_ID = "id";
  constexpr std::string_view K_STATE = "state";
  constexpr std::string_view K_ADMITTED = "admitted";
  constexpr std::string_view K_COMMITTED = "committed";

  constexpr std::string_view to_label(SessionState state) {
    switch (state) {
      case SessionState::Running:     return "running";
      case SessionState::Stopping:    return "stopping";
      case SessionState::Stopped:     return "stopped";
      case SessionState::Failed:      return "failed";
      case SessionState::Interrupted: return "interrupted";
    }
  }
} // namespace

nlohmann::json encode_summary(const SessionSummary &s) {
  return {{K_ID, s.id}, {K_STATE, to_label(s.state)},
          {K_ADMITTED, s.admitted}, {K_COMMITTED, s.committed}};
}

// 3. Only truly cross-module wire endpoints/format tags live in a small focused protocol header:
// http/protocol.h -> inline constexpr char GET_STATUS[] = "/api/v1/status";
```

**Why**: Zero global rebuild coupling, real compile-time type safety via `enum class` + exhaustive `switch`, and no disguised stringly-typed code.

---

## 6. HTTP Status Codes Leaked into Domain Services & Clever Parsing Hacks

**Bad**
```cpp
// Domain service returns HTTP status codes directly instead of semantic errors
struct Rejection { int status; std::string message; };
inline std::unexpected<Rejection> conflict(std::string m) {
  return std::unexpected(Rejection{httplib::StatusCode::Conflict_409, std::move(m)});
}

// Nested ternary reference aliasing + raw query '&' counting
auto &bound = name == "after" ? after : through;
auto &value = name == "limit" ? limit : bound;
```

**Good**
- Domain/service methods return `core::Result<T>` with semantic error codes (`InvalidArgument`, `NotFound`, `Conflict`, `Capacity`); a single HTTP mapper translates them to `400`/`404`/`409`/`503`.
- Use straightforward `if / else if` or typed parameter parsers (`parse_u64_param(params, "after")`) instead of clever ternary reference tricks.
- Use proper CLI subcommands instead of peeking at `argv[1]` inside both `main()` and `catch (...)`.

---

## 7. Config/Path Assembly Leaked into Core Logic

**Bad**
```cpp
// Core service reads env vars and builds file paths itself
std::filesystem::path db_path() {
  const char *home = std::getenv("HOME");
  return std::filesystem::path(home ? home : ".") / ".local/share/app/history.db";
}
```

**Good**
```cpp
// Outer config layer resolves once into a validated struct; core receives resolved paths
struct RuntimeConfig {
  std::string hostname;
  int port;
  std::filesystem::path data_dir;
  std::filesystem::path history_db;
};
// Core service constructor takes const RuntimeConfig& (or explicit history_db path)
```

**Why**: Tests run in isolated temp directories without mutating process environment; path conventions live in one place.

---

## 8. Mixing Safety Policy with Replaceable Runtime Config

**Bad**
```jsonc
// config.jsonc — replaceable via --config /tmp/experiment.jsonc
{
  "server": { "port": 8787 },
  "allow_live_trading": false
}
```
An agent or script can bypass safety by passing `--config /tmp/evil.jsonc` with `"allow_live_trading": true`.

**Good**
- `~/.config/app/config.jsonc` — replaceable via `serve --config <file>` (only server/source settings).
- `~/.config/app/safety.jsonc` — fixed path, ignores `--config` and CLI overrides, missing/malformed/ambiguous = `false` (fail-closed).

---

## 9. Fragile Positional IPC & Hidden Process Contracts

**Bad**
```cpp
// Spawning an internal helper with undocumented positional arguments
spawn(helper_bin, {data_dir, host, port, venue, mode});
```

**Good**
- Pass explicit named flags (`--data-dir`, `--hostname`, `--port`, `--venue`, `--mode`) parsed by the same validated config layer, or pass a versioned typed JSON request over stdin/pipe.

---

## 10. Unchecked Escape-Hatch Modules

**Bad**
- Core runtime modules are left outside the project's static type and lint gates (e.g., unchecked legacy scripts sitting beside a strictly checked codebase). A refactor or parallel merge removes a symbol without failing static checks, turning a trivial compile-time error into a runtime crash.

**Good**
- Keep every runtime module under the same static verification gate—either author it in the project's primary typed language or explicitly include it in strict static checking. Never allow critical paths to live in an unchecked island.

---

## 11. Unnamed Literals, Compound Inline Logic & Copy-Pasted Local Primitives

**Bad**
- **Unnamed literals & embedded foreign languages:** Hardcoding raw SQL blocks, regexes, character sets (`"-._~"`), protocol prefixes, or magic numbers/thresholds (`500`, `2000`, `65536`) inline inside business logic instead of named constants or build-embedded assets.
- **Unnamed compound logic:** Writing multi-clause "alphabet soup" `if` conditions (`(c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || ...`), inline bitmask/flag arithmetic, nested ternary chains, or inline backoff/unit-conversion formulas directly inside control flow.
- **Anonymous-namespace copy-paste of solved primitives:** Re-implementing `ascii_digit`, `ascii_lower`, `trim`, `split`, `hex_encode`, `url_encode`, `base64`, `sha256`, `timestamp_format`, `defer/cleanup`, or `json_get_optional` inside anonymous namespaces across multiple `.cpp` files—ignoring libraries already linked in the repo (e.g., `absl/strings/ascii.h`, `absl::Cleanup`, `MbedTLS`, `Monocypher`).
- **Repeated low-level boilerplate:** Copy-pasting the same 30-line `sqlite3_prepare_v2`/bind/step/finalize loop, HTTP status-mapping switch, or JSON decoding sequence across sibling files.

**Good**
- **Name every non-trivial value and logic block (distinguishing fixed constants from tunable parameters):** First separate fixed protocol/ABI/safety constants (named `constexpr` at the narrowest scope) from tunable runtime parameters (loaded from config per §12). Move multi-line SQL or templates into dedicated source files (e.g., `sql/*.sql`) embedded at build time (e.g., CMake `configure_file` / `#embed`) so runtime remains self-contained while source stays reviewable and syntax-highlighted. Extract compound boolean conditions and non-trivial formulas into meaningfully named `constexpr`/helper functions (e.g., `is_rfc3986_unreserved(char)`).
- **Keep SQL column/value mapping explicit and local to its owner:** A schema change must not silently redirect a value. An explicit column list with a checked typed binder can meet this rule; a `?` placeholder alone does not establish a defect. Where column meanings are contractual, check them independently of the candidate's paired reader and writer—a round trip alone can hide matching swaps. During review, trace against the supported schema and cite a binding project rule or show the swapped/missing field and affected caller/consequence before blocking (accept equivalent safe mappings; if required evidence is merely missing, leave it unverified rather than claiming a swap).
- **Check the repo's Asset Inventory first:** Prefer an existing linked dependency (e.g., `absl/strings/ascii.h`) or internal SDK when it meets the contract; if a mandated dependency is incompatible with the requirement, report the conflict instead of stacking workarounds.
- **Put genuinely needed hot leaf helpers in ONE narrow `constexpr`/inline header:** Never duplicate them across `.cpp` anonymous namespaces, never hide hot 1-line character/math predicates in a separate non-inline `.cpp` TU (which blocks cross-TU inlining without LTO), and never dump unrelated helpers into a kitchen-sink `utils.h` that bloats compile dependencies.
- **Extract repeated low-level boilerplate** (SQLite statement lifecycle, HTTP error mapping, typed JSON decoding) into a focused, strongly-typed RAII/helper wrapper inside its owning layer.


---

## 12. Orthogonal Configuration vs. Hardcoded Runtime Constants

**Bad (Hardcoded Tuning Literals & Coupled Parallel Knobs)**
- Baking operational or tuning parameters with no single proven optimal value (poll intervals, retry backoffs, timeouts, queue capacities, batch limits) as compile-time constants inside server or worker code.
- Exposing two mutually constraining parameters as flat, parallel top-level siblings (e.g., parallel `poll_ms` and `timeout_ms` where `poll_ms > timeout_ms` is nonsensical, or parallel `enable_X` + `X_threshold` where disabling leaves dangling parameters)—making ablation experiments and tuning error-prone.

**Good**
- **Immutable-from-config, not hardcoded-in-code (without knob explosion):** Load tunable parameters that materially affect external behavior, resource budgets, or ablation experiments once at startup through the typed config boundary and hold them immutable for the run. Reserve compile-time constants for protocol/ABI invariants, physical/mathematical constants, hard safety boundaries, and trivial internal implementation constants with no real tuning value—do **not** bloat the user config surface with every internal buffer size or micro-constant.
- **Keep config fields orthogonal or hierarchical:** Whenever two parameters constrain each other, either merge them into one composite/derived parameter or nest the child budget under its parent (rejecting explicit child > parent at the config boundary; modeling optional features as optional sub-objects whose presence enables the feature).
- **Autonomous consumer/plugin schemas via a shared thin reader:** When plugins or strategies own private parameters, let the platform pass an isolated config section or directory without knowing its schema, and expose a thin, strict typed reader (duplicate-key rejection, unknown-key rejection, path-annotated redacted diagnostics) that both platform and plugins reuse.
