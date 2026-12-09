---
title: "Non-deterministic functions"
linkTitle: "Non-deterministic functions"
description: "How rqlite handles SQLite's current time and random functions across a cluster"
weight: 35
date: 2017-01-05
---

## Understanding the problem

Suppose a customer places an order on Monday. The orders table uses `DEFAULT CURRENT_TIMESTAMP` to record when each order was placed. On Friday you add a node to the cluster. What date should you see when you look up that order on the new node?

rqlite records SQL statements in the Raft log, and each node executes them against its own SQLite database. When the new node replays Monday's insert on Friday, SQLite has to fill in the order's timestamp again. If SQLite used the new node's clock, the same order would have a Monday timestamp on one node and a Friday timestamp on another.

## How rqlite solves this problem

The node that receives the insert on Monday records its current time alongside the statement, even if it forwards the request to the leader. When the new node replays that insert on Friday, rqlite sets SQLite's clock to the recorded time for the duration of the statement. The order keeps its Monday timestamp on every node. This is what rqlite calls *clock pinning*, and it also applies when a node replays its log after a restart.

Random values pose a similar problem. For supported calls to `RANDOM()` and `RANDOMBLOB()`, the receiving node generates the value once and substitutes it into the SQL before replication. Every node then executes a statement containing the same value.

## Date and time functions

Clock pinning applies to `CURRENT_TIMESTAMP`, `CURRENT_DATE`, `CURRENT_TIME`, and [SQLite date and time functions](https://www.sqlite.org/lang_datefunc.html) that read the current time, such as `datetime('now')`, `date()`, and `unixepoch('subsec')`. SQLite evaluates the arguments and modifiers as usual. An expression with a fixed input, such as `date('2025-01-01')`, needs no clock reading.

### Defaults, triggers, and parameters

A column with `DEFAULT CURRENT_TIMESTAMP` gets the time of the insert, even when the insert omits that column. A trigger fired by the insert sees the same time. Expressions evaluated through a view also see the statement's time. SQLite's own restrictions on non-deterministic expressions still apply, for example in generated columns and expression indexes.

This request uses both a default and a bound parameter:

```bash
curl -XPOST 'localhost:4001/db/execute' -H 'Content-Type: application/json' -d '[
  "CREATE TABLE events (id INTEGER PRIMARY KEY, created_at TEXT DEFAULT CURRENT_TIMESTAMP, observed_at TEXT)",
  ["INSERT INTO events (observed_at) VALUES (datetime(?))", "now"]
]'
```

For that row, `created_at` and `observed_at` contain the same UTC timestamp on every node. You can bind `"now"` because SQLite reads the pinned clock when it evaluates `datetime(?)`.

### Batches and transactions

Each statement entry in a JSON request gets its own timestamp, including in a transaction. SQLite uses millisecond precision, so two entries can have the same time. If you put several SQL statements in **one string**, they share one timestamp. A SQL script sent to `/db/load` likewise has one timestamp for the whole script.

With `?transaction`, SQLite can also write rows during commit. For example, flushing an FTS5 index can fire a trigger that inserts an audit row. Those writes use the timestamp of the last statement executed in the request.

### Which requests use pinned time?

| Request | How SQLite gets the current time |
| --- | --- |
| `/db/execute` | Each statement uses its recorded time. |
| `/db/execute?queue` | Each queued entry keeps its original timestamp when requests are batched. Queued writes always use pinned time, even with `norwtime`. |
| `/db/request` | When the request goes through the Raft log, every statement uses its recorded time, including a `SELECT` in the same request as a write. A read-only request served without going through the log uses the executing node's clock. |
| `/db/load` | SQL text uses the script's recorded time. Loading a binary SQLite database copies the stored values. |
| `/db/query` | The read connection uses the executing node's clock. With explicit `level=strong`, rqlite rewrites recognized time expressions in the query text before execution unless you specify `norwtime` or `noparse`. |

To let each node use its own clock for a write, add `?norwtime` to an ordinary `/db/execute`, `/db/request`, or SQL-text `/db/load` request. With this option, time-dependent writes can store different values on different nodes. Skipping SQL parsing with `?noparse` leaves clock pinning enabled.

### Local time and extensions

SQLite's built-in current time is UTC. With `datetime('now', 'localtime')`, every node starts with the same instant, but each converts it using its operating system's time zone rules. For example, at midnight UTC a node set to UTC stores `00:00:00` as the time of day, while a node set to Tokyo stores `09:00:00`. The `utc` modifier also depends on the host's rules when it converts a local time to UTC. For reproducible writes across nodes and later log replay, store UTC and convert for display, or ensure the nodes use matching time zones and time zone data.

For a [SQLite extension](/docs/guides/extensions/), the clock it reads determines the result. An extension that evaluates `CURRENT_TIMESTAMP` on the executing SQLite connection sees the pinned time. An extension that reads the operating system clock directly can return a different value on each node. For such a function, supply a fixed value as a parameter if the result must be identical across replicas.

## Random functions

### `RANDOM()`

The receiving node replaces eligible calls to [`RANDOM()`](https://www.sqlite.org/lang_corefunc.html#random) with a random integer literal before the SQL goes into the Raft log. For example, every replica executing this insert stores the same random value:

```bash
curl -XPOST 'localhost:4001/db/execute' -H 'Content-Type: application/json' -d '[
  "INSERT INTO foo(n) VALUES(RANDOM())"
]'
```

rqlite applies random rewriting to `/db/execute`, `/db/request`, and explicit `level=strong` queries on `/db/query`. You can disable it with `?norwrandom`. Skipping parsing with `?noparse` also skips random rewriting.

An `ORDER BY RANDOM()` expression stays in the SQL. A write such as `INSERT INTO foo(n) SELECT n FROM bar ORDER BY RANDOM() LIMIT 1` can therefore select a different row on each node. Random calls stored in the schema, such as in a column default or trigger, also run independently on each node. If the stored value must agree, supply it in the insert.

### `RANDOMBLOB(N)`

rqlite rewrites [`RANDOMBLOB(N)`](https://www.sqlite.org/lang_corefunc.html#randomblob) under the same rules when the byte count is an integer literal. For example, `RANDOMBLOB(16)` becomes a blob literal containing 16 random bytes. A bound length such as `RANDOMBLOB(?)` leaves SQLite to generate the bytes on each node.

## Try it out

Use `/db/sql` to inspect how the SQL rewriter handles an expression without executing it:

```bash
curl -G 'localhost:4001/db/sql?pretty' \
  --data-urlencode 'q=INSERT INTO foo(n) VALUES(RANDOM())'
```

The response includes the original SQL and the rewritten SQL with a random integer literal. The analyzer can also show rewrites for time expressions. Replicated writes handle time by recording the timestamp alongside the SQL, so the analyzer's time substitution does not show what those writes put in the log.

## Credits

Many thanks to [Ben Johnson](https://github.com/benbjohnson) who wrote the SQLite parser used by rqlite.
