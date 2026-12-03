# Release Notes

`httpx-cache` is actively maintained again as a zero-dependency response cache and offline replay library for both [`httpx`](https://github.com/encode/httpx) and Pydantic's [`httpx2`](https://github.com/pydantic/httpx2).

- **Latest GitHub Release:** [v1.2.0](https://github.com/obendidi/httpx-cache/releases/tag/v1.2.0) (2026-11-27)
- **All GitHub Releases:** [github.com/obendidi/httpx-cache/releases](https://github.com/obendidi/httpx-cache/releases)
- **Full Changelog:** [CHANGELOG.md](https://github.com/obendidi/httpx-cache/blob/main/CHANGELOG.md)

## v1.2.0

*Published 2026-11-27 — [GitHub Release](https://github.com/obendidi/httpx-cache/releases/tag/v1.2.0) · [Diff](https://github.com/obendidi/httpx-cache/compare/v1.1.0...v1.2.0)*

- **In-flight request coalescing (`coalesce=True`)**: per-key singleflight deduplication across concurrent sync threads and async tasks.
- **Stale-if-error resilience (`stale_if_error`)**: serve the last expired cached entry (`response.extensions["stale"] = True`) on upstream 5xx responses or transport timeouts.
- **Per-request overrides & filtering**: `extensions={"cache": {"disabled", "force_refresh", "ttl", "key"}}`, `should_cache(request, response)`, and `urls_expire_after` URL patterns.
- **Actionable `CacheMissError`, secret scrubbing & diffable JSON cassettes**: `CacheMissError` suggests closest recorded keys, `scrub_headers` strips sensitive headers before storage, and `JsonCache` + `--httpx-cache-format=json` support git-diffable fixtures.
- **Streaming memory guard & SSE replay**: `max_cacheable_bytes` aborts buffering without failing downloads; verified `text/event-stream` record and offline replay.
- **Prefix invalidation, multi-variant `Vary`, observability hooks & CLI**: `.keys(prefix)` / `.delete_prefix(prefix)`, `on_hit`/`on_miss`/`on_store` callbacks, `httpx-cache` CLI (`stats`, `inspect`, `purge`, `clear`, `export`, `import`), and [benchmarks](./benchmarks.md).

## v1.1.0

*Published 2026-11-27 — [GitHub Release](https://github.com/obendidi/httpx-cache/releases/tag/v1.1.0) · [Diff](https://github.com/obendidi/httpx-cache/compare/v1.0.0...v1.1.0)*

- **Composable cache keys (`make_key_fn`)**: strip ephemeral query parameters (`ignore_params`), hash selected headers (`include_headers`), and canonicalize JSON request bodies (`normalize_json_body=True`).
- **Built-in `pytest` record/replay plugin**: `httpx_cache_cassette` fixture and `--httpx-cache-record=once|replay|rewrite` option with zero runtime dependency on `pytest`.
- **Live Redis CI coverage & MkDocs site**: live `redis:7-alpine` integration tests and automated GitHub Pages deployment (including `/llms.txt`).

## v1.0.0

*Published 2026-11-27 — [GitHub Release](https://github.com/obendidi/httpx-cache/releases/tag/v1.0.0) · [Diff](https://github.com/obendidi/httpx-cache/compare/v0.13.0...v1.0.0)*

- **Dual `httpx` and `httpx2` support**: `httpx_cache.wrap(client)` auto-detects `httpx` (`>=0.27,<1`), `httpx2` (`>=2.5`), and SDK client subclasses in one line, even within the same process.
- **Zero forced runtime dependencies**: pure Python 3.10+ standard library core with optional `[httpx]`, `[httpx2]`, and `[redis]` extras.
- **Three explicit caching policies**: `policy="force"` (TTL + opt-in `cache_post=True`), `policy="replay"` (offline-only deterministic playback raising `CacheMissError` on misses), and `policy="rfc9111"` (`Cache-Control`, `Expires`, `Vary`, and `304 Not Modified` revalidation).
- **Persistent WAL-mode `SqliteCache` by default**: thread-safe and async-safe, indexed TTL expiry, `zlib` compression, LRU `max_size_bytes` cap, plus refreshed `MemoryCache`, `FileCache`, and optional `RedisCache`.
