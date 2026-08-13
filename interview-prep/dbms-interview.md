# DBMS Interview Prep

This is the general DBMS knowledge an interviewer expects for a project
with a persistence layer. Focused on what maps onto this codebase.

## SQL — refresher

```sql
-- The five queries every backend engineer should know
SELECT  cols FROM table WHERE cond ORDER BY col LIMIT n;
INSERT  INTO table (cols) VALUES (vals);
UPDATE  table SET col = val WHERE cond;
DELETE  FROM table WHERE cond;
JOIN    table ON ... WHERE ... GROUP BY ... HAVING ...;
```

This app doesn't use SQL — see `database.md` for the AsyncStorage
analogues. But the interviewer may test SQL independently.

## Indexes

**Index** = a data structure that makes lookups faster at the cost of
slower writes and more storage.

| Type           | Best for                                  |
| -------------- | ----------------------------------------- |
| B-tree (default) | Equality + range scans (`=`, `<`, `>`, `BETWEEN`) |
| Hash           | Equality only                             |
| Composite      | Multi-column equality / range             |
| Partial        | Subset of rows (e.g. `enabled = true`)    |
| Covering       | Includes all columns the query needs (no row lookup) |

In this app, no indexes are used — the "DB" is small enough that linear
scans beat the index-maintenance cost. If the alarms list grew, the
right index would be `(enabled, inside)` — partial covering — to make
`isWatchable + isRingable` filtering O(1).

## Normalisation

**Normalisation** = organising tables so each fact is stored once,
reducing update anomalies.

| Form | Rule                                                  |
| ---- | ----------------------------------------------------- |
| 1NF  | Atomic values, no repeating groups                    |
| 2NF  | 1NF + no partial dependency on the PK                 |
| 3NF  | 2NF + no transitive dependency on the PK              |
| BCNF | 3NF + every determinant is a candidate key            |

This app is **denormalised** — `Place` is embedded in `Alarm`. The
trade-off: reusability for simplicity. `recentPlaces` is a separate
denormalised cache, not a referencable entity.

## Transactions

**Transaction** = a unit of work that is atomic, consistent, isolated,
and durable (ACID).

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;  -- or ROLLBACK on error
```

In this app: each `AsyncStorage.setItem` is atomic; cross-key atomicity
is not (see `database.md` §5).

## ACID

| Property     | Meaning                                                |
| ------------ | ------------------------------------------------------ |
| Atomicity    | All or nothing                                         |
| Consistency  | Valid state → valid state                              |
| Isolation    | Concurrent transactions don't see each other's writes  |
| Durability   | Committed data survives crashes                        |

AsyncStorage gives you A, C, D per key. I is weak between processes.

## Isolation levels

| Level              | Allows                                |
| ------------------ | ------------------------------------- |
| Read uncommitted   | Dirty reads                           |
| Read committed     | No dirty reads                        |
| Repeatable read    | No dirty or non-repeatable reads      |
| Serializable       | Full isolation; as if transactions ran serially |

SQLite's default isolation is "serializable" for write transactions
(only one writer at a time). RNC AsyncStorage's underlying SQLite
inherits this.

In this app, isolation between processes is achieved by the OS's
file-locking on the AsyncStorage SQLite file. The "isolation" between
JS tasks inside the same process is the JS event loop's single-thread
guarantee.

## Locks

| Type            | Held by                            |
| --------------- | ---------------------------------- |
| Shared (S)      | Readers                            |
| Exclusive (X)   | Writer                             |
| Intent          | Hierarchy (table → row)            |
| Update          | Like S but promotable to X         |

SQLite uses a write lock per file; readers don't block each other
in WAL mode.

In this app: no lock manager. The "lock" is `alarm.inside` +
`lastTriggeredAt` inside `triggerAlarm`.

## Deadlocks

**Deadlock** = two transactions each holding a lock the other needs.

Detection: timeouts, dependency-graph cycle detection.
Prevention: lock ordering, short transactions, retry on failure.

In this app: not applicable — no lock manager.

## Connection pooling

**Connection pool** = a set of pre-opened DB connections that handlers
borrow and return.

Why: opening a DB connection is expensive (TCP handshake, auth,
TLS). Reuse cuts latency.

In this app: not applicable — AsyncStorage has a single underlying
SQLite connection managed by RNC.

In a real backend: `pg.Pool`, `mysql2.createPool`, etc.

## SQL vs NoSQL — when to choose which

| Consider               | SQL                                   | NoSQL                            |
| ---------------------- | ------------------------------------- | -------------------------------- |
| Schema is stable       | Yes                                   | Optional                         |
| Need joins             | Yes                                   | Avoid                            |
| Need transactions      | Yes                                   | Limited                          |
| Scale                  | Vertical; horizontal needs care      | Horizontal; sharding is built in |
| Query flexibility      | High (SQL)                            | Lower (per-type queries)         |
| Consistency            | Strong (ACID)                         | Often eventual                   |

This app is NoSQL by choice (5 keys, no joins).

## Common DBMS interview questions

These come up frequently. Brief answers; expand in the interview.

### "What's the difference between a primary key and a unique index?"

Primary key is a unique, non-null index that is the canonical identifier
of a row; referenced by foreign keys. A unique index can be on any
column(s), can be null (depending on DB), and is not necessarily the
"id" of the row.

### "What's a covering index?"

An index that includes all columns the query needs, so the DB doesn't
have to fetch the row. Speeds up read-heavy workloads at the cost of a
wider index.

### "What's the difference between InnoDB and MyISAM?"

InnoDB: row-level locking, transactions, FKs, MVCC, default in modern
MySQL. MyISAM: table-level locking, no transactions, full-text search,
older; rarely used today.

### "How would you optimise a slow query?"

1. Look at the execution plan (`EXPLAIN`).
2. Check for missing indexes (table scan on a large table).
3. Check for bad row estimates (out-of-date stats).
4. Check for N+1 (missing JOIN, lazy loading).
5. Check for unnecessary work (SELECT \*, functions in WHERE).
6. Cache if it's a hot read.

### "When would you denormalise?"

When reads dominate writes, joins are expensive, and the cost of
keeping the denormalised form in sync is acceptable. Common: counts
on a parent table; aggregated search indexes; caches.

### "What's eventual consistency?"

A consistency model where replicas converge over time. Used in
distributed NoSQL systems (DynamoDB, Cassandra). Trade-off:
availability over strong consistency.

### "What's a write-ahead log (WAL)?"

A log of every change before it's applied to the data file. On crash,
the DB replays the log to recover committed transactions. SQLite's
WAL mode improves concurrency (readers don't block writers).

### "How would you handle a schema migration?"

1. Backward-compatible schema change (add column with default).
2. Deploy app that reads old + new shape.
3. Backfill data.
4. Deploy app that only reads new shape.
5. Drop the old column.

For multi-step migrations: feature flags + dual reads + dual writes.

### "What's the difference between a join and a subquery?"

Both produce the same result; the planner may rewrite one to the
other. Joins are usually faster for large sets; subqueries are clearer
for "find the id of one related thing". Use EXPLAIN to verify.

## How this maps to WakeyWakeyStop

| DBMS concept           | How it shows up                                         |
| ---------------------- | ------------------------------------------------------- |
| Primary key            | `Alarm.id`                                              |
| Foreign key            | `RingingState.alarmId` (string, unenforced)             |
| Index                  | None — linear scan                                      |
| Composite index        | n/a                                                     |
| Transaction            | Single-key atomic write                                 |
| ACID                   | A + D per key; I between processes is OS-mediated       |
| Isolation              | AsyncStorage SQLite isolation; JS event loop in-process |
| Race condition         | UI vs background-task writers                           |
| Deadlock               | n/a                                                     |
| Lock                   | `inside` + 90 s timestamp inside `triggerAlarm`         |
| Connection pooling     | Single SQLite connection inside RNC                     |
| SQL vs NoSQL           | NoSQL by design                                         |
| Migration              | Inline `loadAlarms` migration; future = `.v2` key       |
| N+1                    | n/a                                                     |
| Caching                | Zustand stores; `DeviceEventEmitter` invalidation       |
| Schema versioning      | `*.v1` suffix on every key                              |
