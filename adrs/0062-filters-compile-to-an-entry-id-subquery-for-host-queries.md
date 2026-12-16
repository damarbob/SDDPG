# 0062 - Filters Compile to an Entry Id Subquery for Host Queries

**Status:** Accepted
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
- the host can ask for a fragment that turns MySQL's semi-join off, for a broad filter in a host query with an indexed order and a `LIMIT`, and MariaDB ignores that request (Decision 8)

## Context

A host that keeps its own rows and attaches StarDust entries to them, such as a `products` table with an `entry_id` column, wants to filter its rows by StarDust fields. Today the only way is to read the matching entries through the engine, page by page, collect their ids, and pass the list back into the host query. That costs one round trip per page of 1000 ids, and the list goes into a `WHERE IN` that grows with the result.

The engine already builds this SQL. `SqlFilterCompiler` turns a filter into the probe of ADR `0005`, which selects only `entry_data.id` from the slot pages. What is missing is a public way to get that SQL without the engine also running it, adding its own cursor and limit, and fetching the rows.

The obvious version of this is unsafe for a reason the engine has already paid for. A slot column is reassigned to another field after a sweep (ADR [`0009`](0009-tombstone-based-slot-eviction.md)). The engine's own reads resolve slots against a snapshot that is checked against the schema version on every read. A fragment held by the host and run later has no such check, so after a reassignment it would name the column that now holds another field's values, and it would match the wrong rows with no error. This is the data bleeding that ADR `0009` exists to prevent.

The Laravel adapter of ADR [`0061`](0061-the-laravel-adapter-comes-first.md) is the first consumer. A query scope such as `Product::whereStarDust('product', $filter)` is the reason for this ADR.

## Decision

### 1. A public method returns the fragment

The engine gains one public method on `StarDust`, `entryIdSubquery(int $tenantId, int $modelId, ?FilterNode $filter): SqlFragment`, with an optional fourth argument from Decision 8. The fragment holds SQL text and a list of bound values in order. A null filter selects every live entry of the model. Its SQL selects one column, `entry_data.id`, and has no `ORDER BY`, no `LIMIT` and no cursor, because the host query sets its own order and size.

It is a subquery to place inside the host's own `WHERE ... IN (...)`, never a list of ids, so the matching set never travels to PHP. It is not correlated with the host row, so it does not belong inside `WHERE EXISTS (...)`, where any match would let every host row through.

### 2. The same rules as a read

The method runs the same pre-flight as a read. A filter on an unknown, non-filterable, backfilling, tombstoned or unmapped field throws the same typed exception, before any SQL is built (ADR [`0004`](0004-fail-fast-on-unindexed-filters.md)). The filter limits on depth, nodes and `IN` size apply unchanged. The fragment carries the tenant predicate and excludes soft-deleted entries, exactly as the probe does. A model being deleted reads as empty, as it does for every other read (ADR [`0038`](0038-model-deletion-lifecycle.md)), so its fragment matches nothing.

The fragment always reads the MySQL slot pages, so pre-flight checks it against the built-in driver's capabilities, even when the installation configured another search driver for its own reads.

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

Both servers met it on 2026-12-16, as Decision 7 records, so the ADR is accepted.

### 7. Measured on MySQL 8.0 and MariaDB 10.11

The MySQL half of Decision 6 was measured on 2026-12-16, on MySQL 8.0.46 in a development container, with 20 000 entries of one model on one slot page and one host row per entry. Integer values repeat every 100 entries and string values every 50. Each query was the host query of Decision 6, run 20 times after `ANALYZE TABLE`. The times are from one container and only show the order of magnitude.

| When the filter is | Then MySQL drives from | Rows the plan estimates | Average time |
| --- | --- | --- | --- |
| an integer equality, matching 1% | the slot index on the integer column | 200 | 1.2 ms |
| a string equality and an integer range, matching nothing | the slot index on the string column | 400 | 0.8 ms |
| an integer range matching 90% | the model's entries, through `ix_entry_data_tenant_model` | 9 983 | 56 ms |
| an `or` holding a `not`, matching most entries | the model's entries, through `ix_entry_data_tenant_model` | 9 983 | 77 ms |

In every case MySQL turns the `IN` into a semi-join, evaluates the version check once as a constant subquery, and reaches the host rows through their `entry_id` index. In every case it also sorts the whole match set before it applies `LIMIT 20`.

So the slot index is used for a selective equality, which is what Decision 6 asks. A broad filter reads and sorts every match, and its cost grows with the match set, as Decision 4 expects.

The MariaDB half was measured on the same day, on MariaDB 10.11.14 with its default optimizer switches, with the same data and the same host query, over three separate seedings.

| When the filter is | Then MariaDB drives from | Rows MariaDB read | Average time |
| --- | --- | --- | --- |
| an integer equality, matching 1% | the slot index on the integer column | 200 slot rows | 0.9 to 1.1 ms |
| a string equality and an integer range, matching nothing | the slot index on the string column | 400 slot rows | 0.8 to 0.9 ms |
| an integer range matching 90% | a range on the slot index on the integer column | 18 000 slot rows | 48 to 52 ms |
| an `or` holding a `not`, matching about 95% | the host table's primary key, in order | 21 host rows | 0.3 to 0.4 ms |
| an `or` of two equalities, matching 2% | the host table's primary key, in order | 909 host rows | 3.1 to 3.3 ms |
| an `or` holding a `not` under an `and`, matching 2% | the host table's primary key, in order | 909 host rows | 3.1 to 3.3 ms |
| an `or` of two equalities, matching nothing | the host table's primary key, in order | 20 000 host rows | 58 ms |

For an equality, an `and` and a range, MariaDB turns the `IN` into a semi-join, as MySQL does, evaluates the version check once, and collects and sorts every match before `LIMIT 20`. For the broad range it reads the slot index where MySQL reads the model's entries, and the time is close.

An `or` differs. The compiler writes it as one correlated `EXISTS` per leaf, and MariaDB does not flatten those into a semi-join. It walks the host rows by primary key in the host's order, checks each row's leaves by primary key, and stops at `LIMIT 20`. It reads about 20 host rows divided by the match rate, so an `or` that matches most entries is cheap and one that matches few or none reads most or all of the host table. It never scans a slot page.

So on both servers an equality reads its slot index and does not scan the slot page, which is what Decision 6 asks. The cost of any other filter differs by server:

- On both, a broad range reads and sorts every match, so its cost grows with the match set.
- On MySQL, an `or` does the same.
- On MariaDB, an `or` walks the host rows and stops at the host's `LIMIT`, so it is cheap when most entries match and grows with the host table when few or none match.

Neither is a correctness problem, and Decision 4 already gives the host this cost. The whole engine suite, 1 436 tests, passed on MariaDB 10.11.14 with PHPUnit 10.5 on the same day.

### 8. A plan option for broad filters

The method takes a fourth argument, a `SubqueryPlan`. The default, `Optimizer`, adds nothing and leaves the fragment as Decision 1 describes it. `HostDrives` puts the MySQL optimizer hint `/*+ NO_SEMIJOIN() */` right after the fragment's `SELECT`. MySQL then keeps the subquery out of the host's own query block, reads the host rows in the host's order, and checks each one against the subquery, either through the primary key of `entry_data` or by looking it up in the set of matching ids built once. It chooses between those two by cost. A host query that walks an index in its `ORDER BY` stops at its `LIMIT`.

The `EXISTS` form that Decision 6 named does not help on MySQL 8.0. A correlated `WHERE EXISTS (SELECT 1 FROM entry_data WHERE entry_data.id = products.entry_id AND ...)` is turned into the same semi-join as the `IN`, with the same plan and the same times. Only turning the semi-join off changes the plan, and the hint does that for the `IN` form the fragment already has. So the fragment keeps its shape and the host does not have to hand the engine its column name.

It was measured on 2026-12-16 on the setup of Decision 7, with the `ORDER BY` and `LIMIT` of the host query varied. The times are averages of 20 runs and only show the order of magnitude.

| Filter | Host query | `Optimizer` | Hand written `EXISTS` | `HostDrives` |
| --- | --- | --- | --- | --- |
| integer equality, matching 1% | `ORDER BY id LIMIT 20` | 1.4 ms | 0.8 ms | 2.0 ms |
| integer equality, matching 1% | `ORDER BY sku LIMIT 20`, no index on `sku` | 0.8 ms | 0.7 ms | 5.1 ms |
| integer equality, matching 1% | `ORDER BY id`, no limit | 0.9 ms | 0.7 ms | 5.2 ms |
| integer equality, matching nothing | `ORDER BY id LIMIT 20` | 0.2 ms | 0.2 ms | 3.2 ms |
| integer range, matching 90% | `ORDER BY id LIMIT 20` | 53 ms | 52 ms | 0.2 ms |
| integer range, matching 90% | `ORDER BY sku LIMIT 20`, no index on `sku` | 52 ms | 53 ms | 31 ms |
| integer range, matching 90% | `ORDER BY id`, no limit | 55 ms | 53 ms | 33 ms |
| an `or` holding a `not`, matching 98% | `ORDER BY id LIMIT 20` | 71 ms | 72 ms | 0.2 ms |
| an `or` holding a `not`, matching 98% | `ORDER BY id`, no limit | 77 ms | 78 ms | 55 ms |

The engine cannot see the host query, so it does not choose the plan. A selective filter is a few milliseconds slower under `HostDrives`, and a broad filter in a host query with an indexed order and a `LIMIT` is two orders of magnitude faster. Every row in the table returned the same host rows under all three forms.

Two other hints were tried. `SUBQUERY(INTOEXISTS)` forces the check through the primary key for every host row, and with a selective filter that read the whole host table, 16 to 20 ms in the same cases. Putting `SUBQUERY(INTOEXISTS)` after `NO_SEMIJOIN()` changed nothing: the plans and times stayed those of `NO_SEMIJOIN()` alone.

The hint is MySQL syntax. MariaDB 10.11 has no optimizer hints of this form and reads it as a plain comment. Measured on MariaDB 10.11.14 on the same day, over two seedings, `HostDrives` gave the same plan as `Optimizer` in every case of Decision 7, table by table and index by index, the same host rows, and the same times within noise. So passing it on MariaDB is safe and does nothing. On MariaDB an `or` already gets the host-driven plan that `HostDrives` gives on MySQL, and a broad range keeps the sorted semi-join whatever the plan says, so its cost stays the host's, as Decision 4 says.

MariaDB's nearest switch, `optimizer_switch='semijoin=off'` for the statement, was tried and not adopted. It builds the whole set of matching ids before walking the host rows. That helped the broad range (51 ms to 22 ms) and an `or` matching nothing (47 ms to 12 ms), and cost 5 to 100 times more in every other case, so it is no better default, and the engine does not set a server switch for the host. MariaDB versions after 10.11 were not checked.

## Consequences

- A host can filter its own rows by StarDust fields in one query, with no id lists in PHP.
- The safety rules of ADR `0004` and ADR `0009` carry over to SQL the engine does not run itself.
- A host query using a fragment can be slow on a large match set, and that cost is the host's. The documentation says so. Decision 7 shows the cost growing with the match set on MySQL.
- The engine gains one public method and has to keep its fragment shape stable across releases, which is new surface to maintain.
- A stored fragment empties on any registry change, which can surprise a host that caches one. Compiling per query avoids it.
- The host has to know which plan suits its query. The adapter documents when to use `HostDrives`, and the default keeps the plan the optimiser picks.

## Rejected alternatives

### Returning a list of ids

It needs no new SQL surface, but the list travels to PHP and back, grows with the match set, and costs one engine read per page of 1000.

### Compiling the filter in the adapter

The adapter would have to resolve slots itself, which means reading the registry tables directly and duplicating the pre-flight. Any change to slot resolution in the engine would silently break it.

### A correlated `EXISTS` fragment

It would drive from the host row, but MySQL 8.0 turns it into the same semi-join as the `IN` (Decision 8), and the engine would need the host's column name to build it.

### A fragment with no version check

It is smaller, but a stored fragment would read a reassigned slot after a sweep, which is the failure ADR `0009` was written to prevent.

## Related

- ADR `0004`, whose pre-flight the fragment runs.
- ADR `0005`, whose bounded discovery this ADR would narrow for host queries.
- ADR `0009`, the reassignment that Decision 3 guards against.
- ADR `0038`, whose model deletion makes a fragment match nothing.
- ADR `0061`, the adapter that consumes the fragment.
