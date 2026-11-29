# 0060 - Slot Columns Stay Single-Owner Across Tenants

**Status:** Proposed
**Created:** 2026-11-29

## Overview

```mermaid
flowchart TB
    need["Tenant 2 needs slot columns for its filterable fields"]
    rule["Each slot column has one owner, so tenant 2 can only take columns nobody holds"]
    split["Reserving as each model is registered takes spare columns on tenant 1's page, so a model lands on two pages"]
    order["Registering both models, running a tick and then reserving gives tenant 2 a page of its own, so a model lands on one page"]
    share["Rejected, tenant 2's fields reuse the columns tenant 1 already uses on its page"]
    need --> rule
    rule --> split
    split --> order
    need -.-> share
```

A *page table* is one of the `entry_slots_page_N` tables that hold the indexed copy of every filterable value, and a *slot column* is one of its columns, such as `entry_slots_page_1.i_str_01`. A slot column is *single-owner* when one field of one model of one tenant holds it, which `stardust_slot_assignments` enforces with a unique key on `(page_id, slot_column)`. *Sharing* would let fields of different tenants hold the same column, since every page row already carries `tenant_id` and every slot index starts with it. *Onboarding* is registering a tenant's models and fields and reserving their slots.

Accepting this ADR means accepting that

- a slot column keeps one owner, and the Liberator's sweep keeps omitting the tenant predicate (Decision 1)
- a tenant's fields are kept on one page by the order of onboarding, which the consumer follows and the engine has no rule for (Decision 2)
- sharing is reopened only when one of three conditions holds (Decision 3)

## Context

Contributors building an application on StarDust asked why one tenant cannot use a column another tenant occupies, and why page rows hold so many empty cells. The schema intends it. ADR [`0017`](0017-schema-registry-as-coordination-contract.md) added the unique key so two fields cannot race onto one column, and ADR [`0029`](0029-liberator-sweep-omits-tenant-predicate.md) relies on it to drop the sweep's tenant predicate. No ADR weighs sharing against the rule, so this one does.

### What a page row looks like today

These rows come from a three-tenant run on MySQL 8.0.13. Each tenant has a `gudang` and a `barang` model, and a full page has 19 slot columns.

| page_id | slot_column | status | Held by |
| :-- | :-- | :-- | :-- |
| 1 | `i_dt_01` | `assigned` | tenant 1, `barang.received_at` |
| 1 | `i_dt_03` | `assigned` | tenant 2, `barang.received_at` |
| 2 | `i_int_01` | `assigned` | tenant 2, `barang.id_warehouse` |
| 2 | `i_dt_03` | `free` | nobody |

A reservation takes the oldest free column of its type, so tenant 2's `received_at` took a spare column on tenant 1's page and its integer fields went to page 2. One `barang` write by tenant 2 reaches two page tables.

### Where the cost is

An empty cell is one bit in the row header, so it costs almost nothing. The cost is the index entries a write adds on each page it reaches, one per slot index of the page, filled or not. Sharing leaves that unchanged, so what matters is how many pages a write reaches.

| Layout, 100 tenants | Page tables | Pages per `barang` write | Index entries per write |
| :-- | --: | --: | --: |
| Today's order, reserving as each model is registered | 100 | 2 | 42 |
| Register both models, tick, then reserve | 100 | 1 | 21 |
| Shared columns | 1 | 1 | 21 |

The figures are for a tenant after the first, and an entry count includes each touched page's tenant index and primary key. The second layout reaches the cost of sharing with no schema change.

One page table per tenant also made two things slow at 1,000 tenants, and neither depends on who owns a column. A Watcher tick took 7.4 s, almost all in the capacity query, which asks `information_schema` once per slot row. On a 1,076-page database that query alone took about 8.3 s, and reading the index list once gave the same totals in 158 ms. Reads reopened a table each time because `table_open_cache` was 4,000 across 16 instances, and at 64,000 they did not.

## Decision

### 1. Slot columns stay single-owner

The unique key and ADR `0029`'s exemption stay. Sharing was measured against them and its one gain was disk. Against that, the large tenant was slower under sharing once data exceeded memory, and sharing would need a per-tenant claim, a tenant-aware sweep and a migration for existing tombstones, none of which was built. The figures are under Verification.

### 2. A tenant's fields are kept on one page by the order of onboarding

This is advice to the consumer. The slot pool stays global and a model still never owns a page (ADR [`0032`](0032-model-affine-slot-reservation.md)).

1. Create every model of the tenant with `Config::$reserveSlotAtRegistration` off, so no field takes a column yet.
2. Run a tick, or let the Watcher poll, so a page is provisioned for the whole of the tenant's demand.
3. Reserve the filterable fields, starting with the family whose oldest free column is on the newest page. Model affinity then pulls the other fields onto that page.

The default order fails because a reservation made as each model is registered takes the oldest free column of its type, which is a spare column on an earlier tenant's page.

### 3. When sharing is reopened

| When | Then |
| :-- | :-- |
| At the tenant count in use, page tables' fixed cost reaches 10% of the database footprint, or sharing would make the database at least 20% smaller | Reopen it with a design that has a tenant-aware sweep. |
| A host cannot keep one page table per tenant, because of table or open file limits | Reopen it on the same terms. |
| A design shows a large tenant keeps its read plans when data exceeds memory | Reopen it, and measure the large tenant first. |

Both percentages were the thresholds the measurement used. At 1,000 tenants with one entry per model, page tables took 423 MB against 11 MB for one shared table, an estimated 4 to 8% of the footprint.

## Consequences

**Positive:**

- No redesign. The unique key, the sweep's reliance on it and ADR `0029`'s exemption stay, and nothing needs migrating.
- A large tenant keeps its own slot indexes, so its read plans do not change with the number of small tenants beside it.
- The doubled index work goes away by onboarding order alone, and small tenants read 5 to 10% faster at 40,000 entries.

**Negative:**

- Disk stays higher, about 8.5 MB per small tenant at 2,000 entries each by extrapolation, or about 8 GB at 1,000 such tenants. That is not a measurement.
- The table count grows with the tenant count, so a deployment needs a `table_open_cache` sized for its page tables, and the Watcher's capacity query has to stay one read.
- Each tenant's page keeps spare columns that stay free, because the next tenant starts a page of its own. That is 400 idle columns at 100 tenants.
- The order is advice, and it depends on the Watcher not provisioning short pages. With the Watcher running, the first two of 20 tenants were split across pages because the first three pages held 4, 4 and 6 text columns instead of 7. The likely cause is a poll between the two model registrations, which was not traced. It did not recur for the other 18.
- A filter added after onboarding can cost a page. In the same run, promoting a text field on a tenant whose page had no free text column made the Watcher provision a 16-column page with 15 idle, and one write then touched about 59 index entries instead of 21 (computed from column counts, not timed). ADR [`0012`](0012-immutable-extension-page-ddl.md) forbids widening a page. A spare column on a shared page could serve every tenant's late field, which was not measured.

**Rejected alternatives:**

- Sharing columns across tenants. It gained disk only, slowed a large tenant, and needs a claim table, a tenant-aware sweep and a migration.
- Setting `innodb_file_per_table` off to remove the per-table disk cost. It covers every database on the server, space from dropped or rebuilt tables is never returned to the operating system, and its speed was not measured.
- Making the engine reserve in the onboarding order itself. It needs a rule for when a poll has seen a tenant's whole demand, and nothing yet shows consumers cannot follow the order.
- Reserving whole pages per tenant. ADR `0032` rejected dedicated pages because they collapse density, and the order above keeps the pool global.

## Verification

All figures come from a throwaway database on a harness kept outside this repository, with one client, binary log off and `O_DIRECT`, and have not been repeated on another setup. Ratios are the time with a page table per tenant divided by the time with sharing.

| Measure | Setup | Result |
| :-- | :-- | :-- |
| Correctness | 288 paired queries at 40,000 entries, 192 at 400,000 | Every layout matched a scan of the JSON payload, no query returned another tenant's row, and no column held a value from a tenant without a claim on it. |
| Reads, data fits in memory | 400,000 entries, 2 GB buffer pool, MySQL 8.0.46, 2 CPUs | Ratio 0.93 to 1.04 for every query class. The planned threshold was 1.25. |
| Reads, data larger than memory | 256 MB buffer pool, 8 pairs | The large tenant took 184 ms against 2,553 ms for `category in` two values, and 12.7 ms against 111 ms for `name prefix`, which sharing planned as a full table scan. Small tenants took 9 to 21% longer with a page table each. |
| Writes | 400,000 entries | Ratio 0.93 to 1.08, except one bulk write on a small tenant at 0.74 (2.18 at 40,000 entries, not explained). |
| Disk | 400,000 entries over 100 tenants | 1,739 MB against 902 MB after loading, and 1,486 MB against 870 MB after rebuilding every table. With `innodb_file_per_table` off both grew the shared file by 896 MB. |
| Daemons running | 20 tenants, three daemons as processes, MySQL 8.0.13 and 8.0.46 | 18 of 20 tenants on one page, 21 pages, 240 paired queries matching. The layout was the same in all three runs, two on 8.0.13 and one on 8.0.46. |

The larger-than-memory result is one configuration on one engine, and the `category in` gap was not traced. Not measured: the sweep under sharing, concurrent writers, MariaDB, tenants whose models differ (where sharing would pack worse), more than 100 tenants with loaded data, and the cost of building the redesign.

## Related

- ADR `0017` - Schema Registry as Coordination Contract (the unique key stays)
- ADR `0029` - Liberator Sweep Omits the Tenant Predicate (the exemption stays, and its duty to revisit on a sharing change was applied)
- ADR `0032` - Model-Affine Slot Reservation (the onboarding order relies on affinity)
- ADR [`0035`](0035-usable-capacity-is-a-satisfiability-test.md), ADR [`0042`](0042-index-headroom-at-page-provisioning.md) and ADR [`0043`](0043-pages-provision-only-indexed-columns.md) (a page carries only the columns it indexes, so its size follows the demand the Watcher sees)
- ADR `0012` - Immutable Extension Page DDL (a late field needs a new page)
- ADR [`0058`](0058-a-filterable-field-on-an-empty-model-is-born-with-its-slot.md) - A Filterable Field on an Empty Model Is Born With Its Slot (its default reserves as each model is registered, which the onboarding order switches off)
