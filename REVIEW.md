# Scrapling Code Review

Repository: https://github.com/D4Vinci/Scrapling
Commit reviewed: tip of `main` (shallow clone, 2026-05-02)
Scope: `scrapling/` package (~14k LOC Python) — parser/core, fetchers/engines, spiders, CLI/MCP/shell.
License: BSD-3-Clause.

This review prioritizes findings by impact. Citations are `path:line` against the upstream tree.

---

## Top-priority findings

### 1. `pickle.loads` on checkpoint files — RCE if attacker can write the crawl dir
`scrapling/spiders/checkpoint.py:74` deserializes checkpoint blobs with `pickle.loads(content)` and no integrity check. Anyone who can write the cache/checkpoint directory (shared CI runners, multi-tenant containers, world-writable temp dirs) gets arbitrary Python execution at resume time. Replace with JSON/`msgspec`, or sign the blob (HMAC) with a key supplied by the user. This is the single highest-severity issue in the codebase.

### 2. `ignore_https_errors=True` hardcoded for stealth fetcher
`scrapling/engines/_browsers/_base.py:514` (StealthySessionMixin) silently disables TLS verification for every stealth fetch. Users who reach for "stealth" are not asking to drop cert validation — these are independent concerns. Make it opt-in (`ignore_https_errors: bool = False`) and surface the choice.

### 3. Recursive Cloudflare solver with no depth bound
`scrapling/engines/_browsers/_stealth.py` has `_cloudflare_solver` that recurses on lines 182 and 457. There's an attempt cap (~10s/100 iterations) but the recursion itself is unbounded — a hostile or pathological challenge can blow the stack. Convert to an iterative loop, or pass and decrement a `depth` arg.

### 4. Robots.txt always queried with UA `"*"`
`scrapling/spiders/robotstxt.py:50` and `:59` hardcode `parser.can_fetch(url, "*")` and `parser.crawl_delay("*")`. This ignores any per-UA rules the spider's actual `User-Agent` should obey, so spiders silently bypass UA-specific disallows. Thread the spider's effective UA into both calls.

### 5. Stats / scheduler / pool data races
`scrapling/spiders/engine.py` increments `items_scraped`, `failed_requests_count`, `response_status_count[...]`, etc. across concurrent tasks (lines ~151-217) with no lock. `scrapling/spiders/scheduler.py:60-64` snapshots `_pending` and `_seen` without synchronization. `scrapling/engines/_browsers/_page.py:49,87` uses an RLock but `_controllers.py:206,215` mutates `pages` outside it. Under real concurrency these will produce wrong counts and occasional `KeyError`/stale references. Wrap mutation sites with the existing locks (or switch to `asyncio.Lock` for the async paths).

### 6. Unbounded memory growth in non-stream mode
`scrapling/spiders/engine.py:72,161` accumulates results into `self._items` with no windowing or eviction. Long crawls keep every response in memory. `_domain_limiters` (line ~64) similarly grows unboundedly across unique hosts. Stream mode has a fixed buffer of 100 (line ~425) which is hardcoded — make it configurable. Add an `on_item` callback path or a max-buffer setting so direct-mode crawls don't OOM.

### 7. Silent exception suppression in fetch lifecycle
`scrapling/engines/_browsers/_base.py:139` catches bare `Exception: pass` in `_wait_for_networkidle`; `_controllers.py:159-161,172-174` logs but does not abort when `page_setup` / `page_action` raises, so a request returns a "successful" response built from a half-initialized page. Either fail the request or surface a flag on the response so callers can distinguish. While here, fix the lost exception chains in retry blocks (`_controllers.py:196-210`, `_stealth.py:284`) by `raise X from e` instead of bare `raise`.

### 8. `parser.py` adaptive XPath can hit `IndexError`/unbound name
`scrapling/parser.py` `xpath()`: at lines ~662/671 the code does `self.save(elements[0], ...)` after a path that can return an empty list; at lines ~673/684 `elements` is referenced on a branch where it may never have been bound. The walrus at line ~656 only binds locally to its branch. Add explicit emptiness checks and an `else` that initializes `elements = []`.

---

## Secondary findings

- **Path traversal in CLI output (`scrapling/cli.py:52-54`):** relative paths are joined with CWD without `resolve()`/containment check. `--output ../../etc/foo` will write outside the intended dir. Resolve and validate.
- **Proxy creds logged (`scrapling/core/shell.py:285`):** `log.debug(f"Using proxy configuration: {proxies}")` will echo `http://user:pass@host`. Redact userinfo before formatting.
- **MCP/shell defaults to `0.0.0.0` (`scrapling/cli.py:153-154`):** binding all interfaces by default for an interactive scraping shell with cookie state is risky. Default to `127.0.0.1`.
- **Cache TOCTOU (`scrapling/spiders/cache.py:46-71`):** temp-write + rename without atomic guarantees; concurrent writers for the same fingerprint can lose data. Use `os.replace` with a per-fingerprint lock.
- **Checkpoint schema not versioned (`scrapling/spiders/checkpoint.py:49,74`):** unpickle of old `Request` shapes silently fails (line 79-80 returns `None`); restored callbacks fall through to `spider.parse` (`request.py:160`) when method names change. Add a schema version + explicit migration error.
- **No `max_depth` / `max_pages` on `Spider`:** users can't bound crawl scope without writing custom logic. Add as base-class config.
- **Public callable contracts undefined:** `page_setup` / `page_action` aren't typed as sync vs async; in async sessions a sync blocking callback silently freezes the event loop. Either accept both via `inspect.iscoroutinefunction` and `await` accordingly, or split the API.
- **Heavy duplication across fetchers:** `chrome.py`, `stealth_chrome.py`, `DynamicSession`, `AsyncDynamicSession`, `StealthySession`, `AsyncStealthySession` each carry ~80 lines of near-identical fetch loops. The mixin pattern is in place — push the loop into the mixin so bug fixes land once.
- **Storage cache key includes `self` (`scrapling/core/storage.py:23-24`):** `@lru_cache(64)` with a `self` arg means two `StorageSystemMixin` instances pointing at the same backing store keep parallel caches; not strictly wrong but defeats the cache for short-lived instances. Either make it a module-level cache keyed by URL or use `functools.cached_property` for per-instance caching.
- **Dead `fetchall()` after INSERT (`scrapling/core/storage.py:126`):** discarded result, just delete it.
- **Type hints:** `TextHandlers.re_first` / `Selector.re_first` (`scrapling/core/custom_types.py:207,229`) declare `TextHandler` but can return arbitrary `default`. Type as `TextHandler | T`.

---

## What's good

- Clear module boundaries (parser ↔ engines ↔ spiders ↔ CLI) and clean public surface in `scrapling/__init__.py`.
- No `eval` / `exec` / `compile` / unsafe `yaml.load`. `subprocess` use in `cli.py:25` is correctly `shell=False` with a list and a justifying `# nosec`.
- Default `verify=True` for static fetcher (`scrapling/engines/static.py:83`) — only stealth path bypasses (see finding #2).
- Adaptive selector logic (similarity scoring, relocation) is a genuinely useful idea and the implementation is reasonably efficient with lazy properties + xpath caching.
- Streaming-mode backpressure exists (just hardcoded — see finding #6).
- BSD-3 license, dependencies pinned tightly enough (Playwright `1.58.0`) without locking out reasonable lxml updates.

---

## Recommended fix order

1. Replace `pickle` in checkpoints (#1) — RCE class.
2. Make `ignore_https_errors` opt-in (#2) and bound the CF solver recursion (#3).
3. Add concurrency primitives to stats/scheduler/pool mutations (#5).
4. Fix robots.txt UA passing (#4).
5. Bound default-mode memory and make stream buffer configurable (#6).
6. Tighten exception flow in fetch lifecycle (#7) and the adaptive-xpath control flow (#8).
7. Then sweep the secondary list — path traversal, credential logging, MCP bind address, schema versioning.

Overall: a thoughtful, ambitious framework with real differentiating features (adaptive selectors, stealth + proxy rotation in one place). Production hardening — concurrency safety, secure-by-default flags, and removing `pickle` from the trust boundary — is the gap between "useful library" and "safe to embed in a service".
