# Stack checklists

Patterns worth grepping for, by stack. Use only the sections for stacks the project uses. These
are leads, not findings: read the code path before any of them becomes a candidate.

## Any project

- **Error handling:** errors caught and dropped (`catch {}`, `except: pass`, `_ = err`,
  `let _ =`, `.ok()` on a write, `try?` on a save); logs that say "failed" with no context.
- **Timeouts and cancellation:** network, subprocess, lock and queue waits with no deadline;
  cancelled work that keeps running; retries with no cap or backoff; no handling of 429/503.
- **Caching:** cache keys missing a dimension (user, locale, version, params order); no
  invalidation on write; TTLs that disagree between layers; caches that grow without bound.
- **Concurrency:** check-then-act on shared state, unsynchronized globals/singletons, double
  submission, out-of-order responses overwriting newer ones.
- **Data:** migrations that are not reversible or not idempotent, writes without a transaction,
  schema and code drifting apart.
- **Secrets:** `git grep -n -I -E '(api[_-]?key|secret|password|token)\s*[:=]\s*["'\''][^"'\'']{8,}'`;
  `.env` files tracked; keys in CI config.
- **Dependencies:** run the ecosystem's audit (`npm audit`, `cargo audit`, `pip-audit`,
  `bundle audit`, `govulncheck`) if installed and offline-safe; check reachability before scoring.
- **Tests:** hottest path with no tests; tests that sleep; tests that depend on order, time,
  network or locale; skipped/ignored tests (`skip`, `xfail`, `#[ignore]`, `.only`, `@Disabled`).
- **Build/CI:** the slowest job; cache misses; steps that run on every change but matter for few;
  jobs with no timeout.
- **Dead code:** unused exports, feature flags that are always on/off, unreachable branches.

## JavaScript / TypeScript (web, Node)

- Unawaited promises, `forEach(async …)`, missing `await` in try/catch, unhandled rejections.
- React: effects with missing/unstable deps, state updated after unmount, lists without stable
  keys, context values recreated every render, expensive work in render.
- Request waterfalls on page load; no request dedup; client fetching what the server already has.
- Bundle size: whole-library imports (`lodash`, `moment`, icon packs), no code splitting.
- `any`, `@ts-ignore`, `as unknown as` on boundary types; runtime input unvalidated.
- Node: sync fs/crypto on the request path, unbounded `Promise.all` over user input, no
  `AbortController` on fetches.

## Python

- Bare `except`, mutable default arguments, blocking calls inside `async def`.
- ORM N+1 (`for x in qs: x.related`), missing `select_related`/`prefetch_related`/`joinedload`.
- No timeouts on `requests` calls; global state in web workers; pickle/yaml.load on input.
- Type hints absent on the core API; `# type: ignore` clusters.

## Rust

- `unwrap()`/`expect()` on fallible I/O or input; `let _ =` or `.ok()` discarding errors.
- Blocking calls inside async tasks; holding a lock across `.await`; unbounded channels.
- `clone()` of large values in hot loops; `Vec` reallocation in hot paths; `String` building
  with repeated `format!`.
- `unsafe` blocks without a safety comment; panics across FFI.

## Go

- Ignored errors (`_ =`, `x, _ :=` on fallible calls); goroutines without cancellation (no
  `ctx`), leaked goroutines on early return.
- `http.Client{}` with no timeout; `defer` inside loops; maps written concurrently.
- Missing `rows.Close()`/`resp.Body.Close()`.

## Java / Kotlin (backend, Android)

- Swallowed exceptions; `!!` and platform types on nullable data; blocking on the main thread
  (Android `StrictMode` violations), work in `onCreate`/`onBindViewHolder`.
- Coroutines in `GlobalScope`; leaks via static references to `Context`/`Activity`.
- JPA/Hibernate N+1, lazy loading outside a transaction, missing indexes for frequent queries.

## Swift / iOS / macOS

- Force unwraps/casts (`!`, `as!`, `try!`) on data from disk, network or user input.
- Work on the main actor that should not be (decoding, disk, image processing); UI updates off it.
- Retain cycles in closures (`self` captured strongly in long-lived closures, timers, observers).
- Data races flagged by Swift 6 strict concurrency; `@unchecked Sendable` hiding real races.
- Duplicate network calls from views reloading (`.task`/`onAppear` re-firing), no request
  coalescing; image caches missing or unbounded.
- SwiftData/Core Data/CloudKit: writes on the wrong context, migrations without a plan, sync
  conflicts unhandled. `UserDefaults` used as a database.
- Widgets/extensions duplicating app logic instead of sharing a module.

## Flutter / Dart, React Native

- Rebuilding large subtrees on every state change; `setState` high in the tree.
- Platform-channel or bridge calls in tight loops; images not cached or resized.
- `late` fields read before init; unawaited futures.

## C / C++

- Unchecked buffer sizes, `strcpy`/`sprintf`, integer overflow in size calculations.
- Ownership unclear (raw `new`/`delete`, missing RAII); data races on shared state.
- Undefined behaviour sanitizer/address sanitizer not in CI.

## Databases and SQL

- Queries built by string concatenation; missing indexes on filter/join columns used by hot
  queries; `SELECT *` on wide tables; unbounded result sets with no pagination.

## Infrastructure (Docker, Terraform, CI YAML)

- Unpinned images/actions (`:latest`, `@main`); secrets in plain env; no resource limits or
  health checks; state files tracked; overly broad IAM permissions.
