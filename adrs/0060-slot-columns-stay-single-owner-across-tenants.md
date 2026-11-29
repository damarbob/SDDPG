# 0060 - Slot Columns Stay Single-Owner Across Tenants

**Status:** Proposed
**Created:** 2026-11-29

## Overview

```mermaid
flowchart TB
    need["Tenant 2 needs slot columns for its filterable fields"]
    rule["Each slot column has one owner, so tenant 2 can only take columns nobody holds"]
    split["Reserving as each model is registered takes spare columns on tenant 1's page, so a model lands on two pages"]
    order["Registering both models, running a tick and then reserving lets the Watcher provision a page for tenant 2, so a model lands on one page"]
    share["Rejected, tenant 2's fields reuse the columns tenant 1 already uses on its page"]
    need --> rule
    rule --> split
    split --> order
    need -.-> share
```

A *page table* is one of the `entry_slots_page_N` tables that hold the indexed copy of every filterable value. A *slot column* is one column of a page table, such as `entry_slots_page_1.i_str_01`. A slot column is *single-owner* when exactly one field of one model of one tenant holds it, which `stardust_slot_assignments` enforces with a unique key on `(page_id, slot_column)`. *Sharing* would let fields of different tenants hold the same column, since every page row already carries `tenant_id` and every slot index starts with it. *Onboarding* is registering a tenant's models and fields and reserving their slots.

Accepting this ADR means accepting that

- a slot column keeps one owner, and the Liberator's sweep keeps omitting the tenant predicate (Decision 1)
- a tenant's fields are kept on one page by the order of onboarding, which a consumer follows, and the engine gains no rule for it (Decision 2)
- sharing is reopened only when one of three conditions holds (Decision 3)

## Context

Contributors building an application on StarDust asked why one tenant cannot use a slot column that another tenant occupies, and why page rows hold so many empty cells. The behaviour is intended by the schema. ADR [`0017`](0017-schema-registry-as-coordination-contract.md) introduced the unique key so two fields cannot race onto one column, and ADR [`0029`](0029-liberator-sweep-omits-tenant-predicate.md) removed the tenant predicate from the Liberator's sweep because a column has one owner. That ADR says any change that lets one column hold data for several tenants must revisit it. No ADR weighs sharing against the current rule, so this one does.

### What a page row looks like today

These rows come from a three-tenant run on MySQL 8.0.13. Each tenant has a `gudang` and a `barang` model, and a full page has 19 slot columns.

| page_id | slot_column | status | Held by |
| :-- | :-- | :-- | :-- |
| 1 | `i_dt_01` | `assigned` | tenant 1, `barang.received_at` |
| 1 | `i_dt_03` | `assigned` | tenant 2, `barang.received_at` |
| 2 | `i_int_01` | `assigned` | tenant 2, `barang.id_warehouse` |
| 2 | `i_dt_03` | `free` | nobody |

Tenant 2's `received_at` took `i_dt_03` on page 1 because a reservation takes the oldest free column of its type, and that was a spare column on tenant 1's page. Its integer fields did not fit there and went to page 2. One `barang` write by tenant 2 therefore reaches two page tables, and on each it adds an entry to every slot index of the page, whether the cell holds a value or `NULL`.

### The empty cells are not the cost

InnoDB stores a `NULL` as one bit in the row header, so an empty cell takes almost no space. At 400,000 entries over 100 tenants, page data plus indexes came to 737 MB with one page table per tenant and 684 MB with sharing. The cost is the index entries a row writes on pages it does not need, and sharing leaves that unchanged. A row updates every index on its page whoever owns the column. What changes the cost is how many pages one write reaches.

| Layout, 100 tenants | Page tables | Pages per `barang` write | Index entries per write |
| :-- | --: | --: | --: |
| Today's order, reserving as each model is registered | 100 | 2 | 42 |
| Register both models, tick, then reserve | 100 | 1 | 21 |
| Shared columns | 1 | 1 | 21 |

The figures are for a tenant after the first, and index entries count each touched page's slot indexes plus its tenant index and primary key. The second layout reaches the same cost as sharing without changing the schema.

### Two costs that looked like sharing's argument and are not

With one page table per tenant, 1,000 tenants made two things slow. Both had a cause that has nothing to do with who owns a column.

| Cost | Measured | Cause |
| :-- | :-- | :-- |
| One Watcher tick | 145 ms at 100 tenants, 7,391 ms at 1,000 | The capacity query asks `information_schema` once per slot row, about 8.3 s at 1,076 pages and 20,444 slot rows. Reading the index list once and joining it in PHP gave identical totals in 158 ms. |
| Warm read cycling over all tenants | 0.76 ms at 100 tenants, 1.53 ms at 1,000, against 0.70 ms with sharing | `table_open_cache` was 4,000 across 16 instances, so one connection kept about 250 tables open and every read reopened one. At 64,000 the cycle took 0.70 ms. |

## Decision

### 1. Slot columns stay single-owner

The unique key on `(page_id, slot_column)` stays, and ADR `0029`'s exemption keeps applying. Sharing was measured against it, and its one gain was disk. Against that, with data larger than memory the large tenant was slower under sharing: one `category in` query took 2,553 ms against 184 ms, and a `name prefix` query was planned as a full table scan. The cause was not traced. Sharing would also need a per-tenant claim, a tenant-aware sweep and a migration for existing tombstones, none of which was built or measured.

### 2. A tenant's fields are kept on one page by the order of onboarding

The order below is advice to the consumer and adds no engine rule. The slot pool stays global, and a model still never owns a page (ADR [`0032`](0032-model-affine-slot-reservation.md)).

1. Create every model of the tenant with `Config::$reserveSlotAtRegistration` off, so no field takes a column yet.
2. Run a tick, or let the Watcher poll, so a page is provisioned for the whole of the tenant's demand.
3. Reserve the filterable fields, starting with the family whose oldest free column is on the newest page. Model affinity then pulls the model's other fields onto that page.

The reason is the one in the rows above. A reservation made as each model is registered takes the oldest free column of its type, and with a pool of earlier tenants' pages that is a spare column on one of them. A consumer that keeps the default pays the doubled index work for every tenant after the first.

### 3. When sharing is reopened

| When | Then |
| :-- | :-- |
| At the tenant count in use, the fixed cost of page tables reaches 10% of the database footprint, or sharing would make the database at least 20% smaller | Reopen this ADR with a design that has a tenant-aware sweep. |
| A host cannot keep one page table per tenant, for example because of table or open file limits | Reopen it on the same terms. |
| A design shows that a large tenant keeps its read plans when the data is larger than memory | Reopen it, and measure the large tenant first. |

Both percentages were the thresholds the measurement was run against. At 1,000 tenants with one entry per model, page tables took 423 MB against 11 MB for one shared table, which is an estimated 4 to 8% of the footprint.

### 4. What this ADR does not decide

The Watcher's capacity query and the `table_open_cache` advice are a code change and a documentation change, and neither alters a decision recorded here.

## Consequences

**Positive:**

- No redesign. The unique key, the sweep's reliance on it and ADR `0029`'s exemption stay as they are, and nothing needs migrating.
- A large tenant keeps its own narrow slot indexes, so its read plans do not change with the number of small tenants beside it.
- The doubled index work is removed by an onboarding order, which needs no schema change and was 5 to 10% faster to read for small tenants at 40,000 entries.

**Negative:**

- Disk stays higher. After loading 400,000 entries over 100 tenants, the whole database was 1,739 MB with one page table per tenant and 902 MB with sharing, and 1,486 MB against 870 MB after rebuilding every table. Extrapolating the first difference over 99 small tenants gives about 8.5 MB per tenant at 2,000 entries each, so about 8 GB at 1,000 such tenants. That last figure is an extrapolation and was not measured.
- The table count grows with the tenant count, so a deployment needs a `table_open_cache` sized for its page tables, and the Watcher's capacity query has to stay one read.
- Each tenant's page keeps spare columns that stay free for good, because the next tenant starts a page of its own. At 100 tenants that is 400 idle columns.
- The order is advice, so a consumer that does not follow it pays for it, and it depends on a Watcher that has not provisioned short pages. With the Watcher running, the first two of 20 tenants were split across pages 1 and 2, and 2 and 3, because the first three pages held 4, 4 and 6 text columns instead of 7. This is most likely the Watcher provisioning between the two model registrations, and it was not traced. It did not recur for the other 18.
- A filter added after onboarding can cost an extra page. In the same 20-tenant run, tenant 5's page had no free text column, so promoting one text field made the Watcher provision a page of 16 columns with 15 idle, and the model then spanned three pages. One write touched about 59 index entries instead of 21. The figure is computed from the page column counts and was not timed. ADR [`0012`](0012-immutable-extension-page-ddl.md) forbids widening a page, so a shared page could not be widened either, but a spare column there could serve every tenant's late field.

**Rejected alternatives:**

- Sharing columns across tenants, which is the proposal. It gained disk only, slowed a large tenant, and needs a claim table, a sweep that knows the tenant and a migration.
- Putting a per-tenant claim table in place first and measuring afterwards. It is the production form of sharing, and the measurement already shows no read or write gain to justify building it.
- Setting `innodb_file_per_table` off to remove the per-table disk cost. Space from dropped or rebuilt tables is then never returned to the operating system, the setting covers every database on the server, and its speed was not measured. It does remove the saving: the shared system file grew by 896 MB for either layout.
- Making the engine reserve in the onboarding order itself. It would remove the consumer's chore, but it needs a decision on when a Watcher poll counts as having seen a tenant's whole demand, and nothing yet shows consumers cannot follow the order.
- Reserving whole pages per tenant. ADR `0032` rejected dedicated pages because they collapse density, and the order above keeps the pool global.

## Verification

All figures are from a throwaway database on a harness kept outside this repository, with one client, binary log off and `O_DIRECT`. They have not been repeated on another setup.

| Measure | Setup | Result |
| :-- | :-- | :-- |
| Correctness | 288 paired queries at 40,000 entries, 192 at 400,000 | Every layout returned the same rows as a scan of the JSON payload, no query returned another tenant's row, and no slot column held a value from a tenant without a claim on it. |
| Reads, data fits in memory | 400,000 entries, 2 GB buffer pool, MySQL 8.0.46, 2 CPUs | Per-tenant-page time divided by shared time was 0.93 to 1.04 for every class of query. The planned threshold was 1.25. |
| Reads, data larger than memory | 256 MB buffer pool, 8 pairs, 50 iterations | The large tenant took 184 ms against 2,553 ms for `category in` two values, 12.7 ms against 111 ms for `name prefix`, and 1,548 ms against 2,086 ms for an equality sorted by price. Small tenants took 9 to 21% longer with a page table each, in 8 of 8 pairs. |
| Writes | 400,000 entries | Per-tenant-page time divided by shared time was 0.93 to 1.08 for single writes, 1,000-entry bulk writes on the large tenant and read-then-update. A bulk write on a small tenant gave 0.74, and 2.18 at 40,000 entries, which was not explained. |
| Daemons running | 20 tenants, Watcher, Reconciler and Liberator as processes, MySQL 8.0.13 | 18 of 20 tenants on one page, 21 pages, and 240 paired queries matching their JSON scan. The result was the same on a second run. |

The data larger than memory result is one configuration on one engine, and the `category in` gap was not traced to its cause. The planner chose the same first plan in both layouts while the rows touched differed, so other parameter values probably planned differently.

Not measured: the Liberator sweep under sharing, concurrent writers, MariaDB, tenants whose models differ, which is the case where sharing would pack worse than here, more than 100 tenants with loaded data, and the cost of building the redesign.

## Related

- ADR `0017` - Schema Registry as Coordination Contract (the unique key on `(page_id, slot_column)` stays)
- ADR `0029` - Liberator Sweep Omits the Tenant Predicate (the exemption stays, and its requirement to revisit it on any sharing change was applied and the answer is no)
- ADR `0032` - Model-Affine Slot Reservation (the onboarding order relies on affinity, and the pool stays global)
- ADR [`0035`](0035-usable-capacity-is-a-satisfiability-test.md), ADR [`0042`](0042-index-headroom-at-page-provisioning.md) and ADR [`0043`](0043-pages-provision-only-indexed-columns.md) (a page carries only the columns it indexes, which is why its size follows the demand the Watcher sees)
- ADR `0012` - Immutable Extension Page DDL (a page cannot be widened, so a late field needs a new page)
- ADR [`0058`](0058-a-filterable-field-on-an-empty-model-is-born-with-its-slot.md) - A Filterable Field on an Empty Model Is Born With Its Slot (its default is the reservation as each model is registered, which the onboarding order switches off)
