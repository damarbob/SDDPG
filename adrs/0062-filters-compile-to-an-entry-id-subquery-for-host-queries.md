# 0062 - Filters Compile to an Entry Id Subquery for Host Queries

**Status:** Proposed
**Created:** 2026-12-16

## Overview

```mermaid
flowchart TB
    host["Host query, for example SELECT * FROM products WHERE ..."]
    call["The host asks the engine for an id subquery for model 'product' and a filter"]
    preflight["Pre-flight of ADR 0004 rejects a filter on an unindexed field"]
    compile["The engine compiles the filter to SQL that selects entry_data.id"]
    guard["The SQL carries the schema version it was compiled against"]
    result["The host writes WHERE products.entry_id IN (that SQL)"]
    host --> call
    call --> preflight
    preflight --> compile
    compile --> guard
    guard --> result
```

A *host query* is a query the host application builds over its own tables, such as a Laravel Eloquent query over `products`. A *fragment* is a piece of SQL with its bound values, here one that selects the ids of the entries a filter matches. The *schema version* is the single counter in `stardust_schema_version` that the engine raises whenever the registry changes. In everyday terms, the engine hands the host a sealed list request (which entries match) instead of the list itself, and the request refuses to answer if the filing system was reorganised after it was written.

Accepting this ADR means accepting that

- the engine offers a public method that returns a fragment selecting the matching entry ids, for a host to put inside its own query (Decision 1)
- the fragment goes through the same pre-flight and slot resolution as a read, so it can only filter on indexed fields (Decision 2)
- a fragment compiled against an old schema version matches nothing, so it can never read a slot that was reassigned (Decision 3)
- a host query using a fragment is outside the bounded discovery of ADR [`0005`](0005-two-query-bounded-read-path.md), and the host owns its cost (Decision 4)
- the ADR is accepted only after a measured `EXPLAIN` shows the fragment's slot index in use inside a host query (Decision 6)

## Context

A host that keeps its own rows and attaches StarDust entries to them, such as a `products` table with an `entry_id` column, wants to filter its rows by StarDust fields. Today the only way is to read the matching entries through the engine, page by page, collect their ids, and pass the list back into the host query. That costs one round trip per page of 1000 ids, and the list goes into a `WHERE IN` that grows with the result.

The engine already builds this SQL. `SqlFilterCompiler` turns a filter into the probe of ADR `0005`, which selects only `entry_data.id` from the slot pages. What is missing is a public way to get that SQL without the engine also running it, adding its own cursor and limit, and fetching the rows.

The obvious version of this is unsafe for a reason the engine has already paid for. A slot column is reassigned to another field after a sweep (ADR [`0009`](0009-tombstone-based-slot-eviction.md)). The engine's own reads resolve slots against a snapshot that is checked against the schema version on every read. A fragment held by the host and run later has no such check, so after a reassignment it would name the column that now holds another field's values, and it would match the wrong rows with no error. This is the data bleeding that ADR `0009` exists to prevent.

The Laravel adapter of ADR [`0061`](0061-the-laravel-adapter-comes-first.md) is the first consumer. A query scope such as `Product::whereStarDust('product', $filter)` is the reason for this ADR.

## Decision

### 1. A public method returns the fragment

The engine gains one public method on `StarDust`, `entryIdSubquery(int $tenantId, int $modelId, FilterNode $filter): SqlFragment`. The fragment holds SQL text and a list of bound values in order. Its SQL selects one column, `entry_data.id`, and has no `ORDER BY`, no `LIMIT` and no cursor, because the host query sets its own order and size.

It is a subquery to place inside the host's own `WHERE ... IN (...)` or `WHERE EXISTS (...)`, never a list of ids, so the matching set never travels to PHP.

### 2. The same rules as a read

The method runs the same pre-flight as a read. A filter on an unknown, non-filterable, backfilling, tombstoned or unmapped field throws the same typed exception, before any SQL is built (ADR [`0004`](0004-fail-fast-on-unindexed-filters.md)). The filter limits on depth, nodes and `IN` size apply unchanged. The fragment carries the tenant predicate and excludes soft-deleted entries, exactly as the probe does.

### 3. A stale fragment matches nothing

The fragment's `WHERE` begins with a check against the version it was compiled under.

```sql
SELECT entry_data.id FROM ... WHERE (SELECT version FROM sd_stardust_schema_version WHERE id = 1) = ? AND ...
```

When the registry changes after compilation, the check fails and the fragment matches no rows. The host sees an empty result, not a wrong one. The adapter compiles a fresh fragment for each host query, so a stale fragment only arises when a host stores one, and the check makes that safe.

The version is one counter for the whole registry, so any registry change, in any model, empties a stored fragment. A finer check per model was considered and left for later, because a stored fragment is the unusual case.

### 4. The host owns the cost

ADR `0005` bounds discovery by putting a limit inside the probe. A fragment has no limit, because the host's query decides the order and the page, and the database may evaluate the whole matching set before applying it. So a host query that uses a fragment is outside the bounded read path. ADR `0005`'s rule that the native read path is two bounded queries still holds for every read the engine runs itself.

The adapter documents this, and its own records service keeps using the engine's bounded read. The fragment is for joining StarDust filters into host queries, not a second way to read entries.

### 5. The host connection must reach the tables

The fragment names StarDust tables, so the host query must run on a connection that can read them, which means the same database. The adapter of ADR `0061` gives the engine its own connection to the same database for writes, and the host's own connection reads the fragment. An installation in a separate database cannot use fragments, and the adapter refuses to compile one when the two connections name different databases.

### 6. Acceptance needs a measurement

This ADR stays Proposed until a test on MySQL 8.0 and MariaDB 10.11 shows, through `EXPLAIN`, that a host query of the form `SELECT ... FROM products WHERE entry_id IN (fragment) ORDER BY products.id LIMIT 20` uses the slot index for an equality leaf and does not scan the slot page. If the planner materialises the subquery without the index, the Decision changes before acceptance, for example to an `EXISTS` form that drives from the host row.

## Consequences

- A host can filter its own rows by StarDust fields in one query, with no id lists in PHP.
- The safety rules of ADR `0004` and ADR `0009` carry over to SQL the engine does not run itself.
- A host query using a fragment can be slow on a large match set, and that cost is the host's. The documentation says so.
- The engine gains one public method and has to keep its fragment shape stable across releases, which is new surface to maintain.
- A stored fragment empties on any registry change, which can surprise a host that caches one. Compiling per query avoids it.

## Rejected alternatives

### Returning a list of ids

It needs no new SQL surface, but the list travels to PHP and back, grows with the match set, and costs one engine read per page of 1000.

### Compiling the filter in the adapter

The adapter would have to resolve slots itself, which means reading the registry tables directly and duplicating the pre-flight. Any change to slot resolution in the engine would silently break it.

### A fragment with no version check

It is smaller, but a stored fragment would read a reassigned slot after a sweep, which is the failure ADR `0009` was written to prevent.

## Related

- ADR `0004`, whose pre-flight the fragment runs.
- ADR `0005`, whose bounded discovery this ADR would narrow for host queries.
- ADR `0009`, the reassignment that Decision 3 guards against.
- ADR `0061`, the adapter that consumes the fragment.
