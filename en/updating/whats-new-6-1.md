# What's new in 6.1

CacheerPHP 6.1 makes the cache easier to observe and faster on batch, single-flight, and long-running workloads. It keeps the 6.0 API: update within the `^6.0` constraint with `composer update silviooosilva/cacheer-php`.

6.1.0 and 6.1.1 were released on October 31, 2026. See the [GitHub releases](https://github.com/CacheerPHP/CacheerPHP/releases) for the full changelog.

## Observability

- **Events carry their context.** `CacheEvent` has three new optional properties: `scope` (the key's scope as a path, `''` for the root scope), `ttl` (the `Ttl` a write set), and `operation` (`get`, `set`, `touch`, `increment`, `tag`, `clearTag`, `clearScope`, …). Each is `null` when not reported, so you can tell "unknown" apart from the root scope or a forever TTL. Instrumenting costs about 0.1 µs more per operation; caches without telemetry are unchanged.
- **Loader timing.** A new `CacheEventType::Computed` event reports how long each loader took, with `operation` set to `remember` or `flexible`. A loader that throws reports nothing.
- **Failover is visible.** `ResilientStore` takes an optional `EventDispatcher` and reports `CircuitOpened`, `FallbackServed`, `Reconciled`, and `CircuitClosed`. `Cacheer::resilient()` wires the telemetry tap when it has listeners. See [Resilient store](../guides/resilient-store.md).
- **Consistent store names.** Stale-served and lock-contended events now name the same store as the hits and misses for the same key.

If you `match` exhaustively on `CacheEventType`, add a branch for the five new cases.

## Performance

- **Redis batches in one round trip.** `setMany()` and `deleteMany()` run one script per chunk of 500 entries, instead of one round trip per entry. `getMany()` already used a single `MGET`.
- **Database batches in one query.** `getMany()` reads each chunk of 500 keys with one `IN` query instead of one `SELECT` per key: 100 keys over TCP to MySQL went from 4.14 ms to 0.61 ms in our measurements. `setMany()` writes each chunk of 100 entries as one multi-row upsert, inside the same transaction.
- **Fewer round trips in `remember()`.** A caller that takes the single-flight lock straight away computes without reading the key again. A caller that had to wait still re-reads and uses the other worker's value. See [Remember, single-flight, and locks](../guides/remember-and-locks.md).
- **Bounded L1 memory in long-running workers.** `TieredStore` now prunes expired L1 copies during reads and writes, at most once per generation-check interval and without calling L2. Before, a worker that touched many distinct keys kept their expired copies until each key was read again. See [Tiered caching](../guides/tiered-caching.md).
- **Cheaper monitoring.** Event sizes no longer serialize every value: a string's size is computed directly, and arrays and objects report an unknown size (`null`) unless value capture is on. A monitored hit on a 500-row array cost 36.9 µs before this change, against 0.70 µs unmonitored.
- **A lighter hot path.** Keys and scopes build their identity once, and envelopes are parsed with one copy of the payload instead of two.

## 6.1.1: entries of unknown age

`CacheEntry::hit()` accepts a `null` creation time, for custom stores whose backend does not record when an entry was written. `flexible()` never treats such an entry as fresh: it recomputes rather than serve data of unknown age. The built-in stores always record the creation time, so nothing changes for them. See [Writing a custom store](../guides/custom-stores.md).
