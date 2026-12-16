# 0061 - The Laravel Adapter Comes First

**Status:** Proposed
**Created:** 2026-12-16

## Overview

```mermaid
flowchart TB
    app["Laravel application"]
    adapter["stardust-laravel, a separate MIT package"]
    engine["StarDust engine, unchanged and framework neutral"]
    conn["Its own database connection, named 'stardust'"]
    db[("One database, StarDust tables under a prefix such as 'sd_'")]
    cron["Laravel scheduler or Supervisor"]
    app --> adapter
    adapter --> engine
    engine --> conn
    conn --> db
    cron -->|"stardust:tick, or the daemon commands"| engine
```

An *adapter* is a small package that lets one framework use the engine without the engine knowing about that framework. ADR [`0026`](0026-framework-neutral-composer-packaging.md) made adapters opt in and expected the first one to be for CodeIgniter 4, the framework of StarGate. This ADR puts a Laravel adapter first and records the rules any adapter follows.

Accepting this ADR means accepting that

- the first adapter is for Laravel 12 and 13 on PHP 8.3 or later, in its own repository, and a CodeIgniter 4 adapter follows it (Decision 1)
- an adapter creates the engine's tables by calling the engine's bootstrap and never by copying its DDL into the framework's migrations (Decision 2)
- the daemons run as long-lived processes or through the bounded tick, and never as queued jobs (Decision 3)
- the engine gets its own database connection, and a host transaction never contains an engine write (Decision 4)
- the adapter's reads stay cursor only, so it offers no page numbers and no total count (Decision 5)

## Context

ADR `0026` names CodeIgniter 4 as the expected first adapter because StarGate, the first consumer, runs on it. On 2026-12-16 the maintainer chose to build the Laravel adapter first instead, because Laravel has the larger audience for a custom fields engine and an adapter there reaches users other than StarGate. Nothing in the engine depends on which adapter comes first, so the order is a choice about where the work goes.

A Laravel adapter was built as a local skeleton to test the rules below before writing them down. It runs its tests against Laravel 13.47 and 12.77 on MySQL 8.0.46. What it measured is in the Decision.

## Decision

### 1. Laravel first, in its own repository

The first adapter is `damarbob/stardust-laravel`, an MIT package in its own repository. It supports Laravel 12 and 13 and PHP 8.3 or later. It is not a directory of the StarDust repository, so its release cycle follows Laravel's and the engine keeps no Laravel code or test dependency. A CodeIgniter 4 adapter follows it under the same rules.

The adapter wraps the engine. It adds a service provider, a configuration file, a facade, Artisan commands for bootstrap and the tick, and a records service that addresses a model by name. It adds no storage of its own.

### 2. Tables come from the engine's bootstrap

The adapter's one published migration calls the engine's bootstrap in `up()` and drops nothing in `down()`. It holds no `CREATE TABLE`. The engine's DDL changes between releases, the Watcher creates page tables at run time that no migration knows about, and a copy in the host's migrations would fall behind the engine on the first upgrade.

Bootstrap is idempotent, so the adapter also runs it after every `migrate`, `migrate:fresh` and `migrate:refresh` that succeeds. That lets a StarDust upgrade that adds a table land with no republished migration. The adapter listens for the command finishing and not for `MigrationsEnded`, because Laravel fires no migration event when nothing is pending, and an upgrade of StarDust alone leaves nothing pending. The skeleton's test drops a table and runs `migrate` with no StarDust migration loaded, and the table is back afterwards.

A rollback keeps the tables, because they hold entries the host cannot rebuild. Removing them is a separate, explicit act.

### 3. The daemons are processes, not jobs

The Watcher, Reconciler, Liberator and Chronicler each loop until told to stop, and the Watcher also holds a pid file guard. A queued job is the opposite shape. It runs once, can run twice at the same time on two workers, and is retried by the queue after a timeout. So an adapter never dispatches a daemon to a queue.

An adapter offers two modes, chosen in configuration.

| Mode | What runs |
| :-- | :-- |
| `scheduler` | The Laravel scheduler runs `stardust:tick` every minute, without overlapping and on one server. This is the bounded combined run of ADR [`0048`](0048-bounded-combined-tick-for-cron-driven-hosting.md), for hosts that only have cron. |
| `daemons` | The operator runs each daemon under Supervisor or systemd. The adapter schedules nothing. |

A third value, `none`, schedules nothing either, for tests and for hosts that drive the tick themselves.

The engine starts a daemon by name through `StarDust::runDaemon()`, which holds the wiring `bin/stardust` used to carry inline: the Watcher's pid file guard, each daemon's poll interval and the Chronicler's shared shutdown signal. `StarDust::DAEMONS` lists the four names. The CLI and the adapter's `stardust:watcher`, `stardust:reconciler`, `stardust:liberator` and `stardust:chronicler` all call it, so an adapter never rebuilds the guard or the loop. The adapter's commands refuse to start outside the `daemons` mode, because a running Watcher holds the lock the tick takes and would stop every scheduled tick.

### 4. The engine has its own connection

The engine writes through PDO and opens its own transaction for every write. On the same PDO as the host, a write inside the host's `DB::transaction()` fails. Measured on MySQL 8.0.46 with the skeleton, the engine's `beginTransaction()` throws `PDOException` with the message "There is already an active transaction".

So the adapter gives the engine a separate connection, named `stardust` by default. When the host defines no such connection, the adapter copies the host's default MySQL or MariaDB connection under that name, which opens a second PDO to the same database. The adapter refuses to start when the configured connection is the host's default connection, or uses a driver other than MySQL or MariaDB.

The consequence for the host is that an engine write inside a host transaction commits on its own. The skeleton's test writes an entry inside `DB::transaction()`, rolls the transaction back, and the entry is still there. An adapter documents this and offers no shared transaction. A host that needs both to commit together orders its writes and compensates on failure.

### 5. Reads stay cursor only

Every engine read is a keyset page of at most 1000 entries (ADR [`0006`](0006-cursor-based-pagination.md)). The adapter's query builder offers `page()` with a cursor string and a `lazy()` iterator over the pages. Its `paginate()` and `count()` throw with a message that names the cursor methods, so a Laravel habit fails at once instead of looking like it works.

The same rule applies to tenancy. The adapter resolves the tenant per call through a resolver the host can replace, and the default resolver returns one fixed tenant.

### 6. The table prefix

An adapter installs StarDust into the host's own database, which already has tables, so the adapter sets a table prefix (`sd_` by default) through `Config::$tablePrefix` from ADR [`0059`](0059-table-names-take-an-optional-installation-prefix.md). That ADR is Proposed, and the setting exists on `main` but not in the latest release, 0.3.0-alpha.2. The adapter cannot be published until a StarDust release carries the prefix.

## Consequences

- Laravel users get an install that follows their framework's habits, with `php artisan stardust:install`, `migrate` and the scheduler.
- StarGate keeps using the engine directly. The CodeIgniter 4 adapter waits until the Laravel one has shown which rules hold.
- The engine gains no framework code. The adapter's needs show up as requests for public entry points, the first being a way to start one daemon by name (Decision 3) and the second the host query API of ADR [`0062`](0062-filters-compile-to-an-entry-id-subquery-for-host-queries.md).
- Engine writes and host writes cannot share a transaction. That is the cost of Decision 4, and it is stated in the adapter's documentation rather than hidden.
- A second repository adds release work, and the adapter's version constraint on the engine has to move with each engine release.

## Rejected alternatives

### Copying the DDL into Laravel migrations

It reads as the Laravel way, but it is a second definition of every table that has to track the engine by hand, and it cannot cover page tables, which the Watcher creates at run time.

### Running the daemons as queued jobs

A queue gives retries, timeouts and parallel workers, which are the three things the daemon guards exist to prevent. A job that restarts itself to loop would still lose its guard on every restart.

### Sharing the host's connection

It would let one transaction hold both writes, but the engine's own transactions make it fail as measured in Decision 4. Changing the engine to accept an outer transaction would weaken the per-write guarantees the daemons rely on.

### A directory in the StarDust repository

ADR `0026` allows it. A separate repository keeps Laravel out of the engine's test matrix and lets the adapter release when Laravel does.

## Related

- ADR `0026`, which this ADR would amend where it names CodeIgniter 4 as the first adapter.
- ADR `0048`, the bounded tick that the `scheduler` mode runs.
- ADR `0059`, the table prefix that Decision 6 depends on.
- ADR `0062`, the filter subquery that lets a host query join StarDust filters.
