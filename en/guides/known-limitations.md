# Known limitations

These are the documented trade-offs of CacheerPHP 6, so you can design around them. None of them is a bug. What each capability guarantees, and how it fails, is in [Stores & capabilities](../api/drivers.md).

## Scope and tag invalidation

- On `FileStore`, clearing a scope or a tag walks the store's own directory: it is proportional to the number of entries, not constant time. It never touches files outside the configured directory.
- Tag indexes are best-effort metadata. Flushing a tag whose key has already expired is a no-op, not an error. Use tags to invalidate groups of entries, not to list a guaranteed-complete set.
- A tag keeps its record of a key after the key expires. If that key is never written, deleted, or flushed again, the record stays until the next `clear()` or tag flush.
- `DatabaseStore` stores scopes and tags in 255-character columns. A scope path (segments joined by `/`) or a tag longer than that is rejected before anything is written: `InvalidScopeException` for scopes, `InvalidArgumentException` for tags. A scoped tag includes its scope, so the scope counts toward the limit. This applies on every driver, SQLite included. Lock names have no limit.

## In-process memory is bounded by age, not size

- `TieredStore` prunes expired L1 copies regularly, but it keeps live copies for up to `l1MaxTtl` (60 seconds by default), with no limit on the number of entries or bytes. A worker that writes many large distinct values within that window holds all of them; lower `l1MaxTtl` for such workloads. See [Tiered caching](./tiered-caching.md).
- An `ArrayStore` used on its own frees an expired entry only when the entry is read or `prune()` is called.

## Resilience is per process

- `ResilientStore` keeps its circuit breaker and its record of writes made during an outage in memory. Each worker trips, recovers, and reconciles on its own. A worker that restarts during an outage forgets its outage writes, so after recovery the primary can serve values that were changed or deleted during the outage until they expire. See [Resilient store](./resilient-store.md).
- Counters and locks are unavailable while the primary is down, by design: they fail instead of pretending to be atomic.

## Atomicity depends on the store

- `ArrayStore` counters and compare-and-swap are atomic within one process only. It is a per-request cache, not shared state.
- `FileStore` serializes atomic operations with a lock file per key: safe across processes on one host, not across hosts.
- Atomicity and locking across hosts need a shared store, `DatabaseStore` or `RedisStore`. Rather than fake a guarantee a store cannot make, CacheerPHP throws `UnsupportedCapabilityException`.

## Stale-while-revalidate needs a stored value

- `flexible()` serves a stale value only while one is still stored. Its stale window doubles as the entry's hard TTL; once the entry is gone, the next call recomputes synchronously.
- A deferred refresh runs through the configured executor. The default refreshes in the same request; a true "after the response" refresh needs a suitable `DeferredExecutor`. See [Stale-while-revalidate](./stale-while-revalidate.md).
- `AfterResponseDeferredExecutor` runs its queue at shutdown. A long-running worker must call `flush()` after each request or job, or queued refreshes wait until the worker exits.
- A key has one pending refresh at a time only while the refresh lock's 30-second lease lasts; a refresh queued for longer can be scheduled again by another worker. Stores without locks cannot deduplicate scheduling at all, but a queued refresh checks freshness first, so only the first one computes.

## v5 cached data is not read

v6 does not read entries written by v5: the storage layouts and payload formats differ. An upgrade starts with an empty cache in a new keyspace. See section 5 of the [migration guide](../updating/index.md).

## Encryption and compression are opt-in

- The default storage pipeline neither encrypts nor compresses. Enable AES-256-GCM (`ext-openssl`) and gzip (`ext-zlib`) explicitly. Never cache secrets in a store without encryption. See [Encryption & compression](./encryption-and-compression.md).
- Turning on encryption for an existing cache requires clearing it, or using a new keyspace: an encrypting pipeline rejects existing plaintext entries with `UnsupportedEnvelopeException` rather than trusting them.
- Without encryption the backend is trusted. `PhpSerializer` allows every class by default, so anyone able to write to a shared backend can plant objects that are unserialized on read. Restrict it with `new PhpSerializer(allowedClasses: false)`, or enable encryption.

## Observability records metadata only

- Events, metrics, and the logging subscriber never capture cache values by default. `InstrumentedStore` captures them only when you enable it with a redactor, which is meant for debugging, not production. See [Observability](./observability.md).
- Telemetry is best-effort: a failing listener or dispatcher is ignored, so it never changes the outcome of a cache operation.
- Event sizes (`bytes`) are reported for strings and scalars only. Arrays and objects report `null` unless value capture is on, because sizing them would mean serializing every value on every call.
- An instrumented native `deleteMany()` reports one result for the whole batch, so each per-key delete event carries that shared result.

## Service coverage

MySQL/MariaDB, PostgreSQL, and Redis (through both `predis` and `ext-redis`) are verified in CI, where an unavailable service fails the job. Locally, those test suites are skipped when the service is not running; SQLite runs in memory everywhere.
