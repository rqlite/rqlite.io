---
title: "Non-deterministic functions"
linkTitle: "Non-deterministic functions"
description: "How rqlite handles SQLite's current time and random functions across a cluster"
weight: 35
date: 2017-01-05
---

rqlite takes care of SQLite's current time and random functions for you. When a write uses `CURRENT_TIMESTAMP`, `datetime('now')`, `RANDOM()`, or `RANDOMBLOB()`, every node in the cluster stores exactly the same value. This holds whether the function appears in the statement itself, in a column default, or in a trigger. You write your SQL as you normally would.

There are a few [cases worth knowing about](#cases-worth-knowing-about), described at the end of this page. Most applications never meet them.

## Understanding the problem

Suppose a customer places an order on Monday. The orders table uses `DEFAULT CURRENT_TIMESTAMP` to record when each order was placed. On Friday you add a node to the cluster. What date should you see when you look up that order on the new node?

rqlite records SQL statements in the Raft log, and each node executes them against its own SQLite database.[^1] When the new node replays Monday's insert on Friday, SQLite has to fill in the order's timestamp again. If SQLite used the new node's clock, the same order would have a Monday timestamp on one node and a Friday timestamp on another.

Random values raise the same question. If the orders table also gave each order a token using `DEFAULT (hex(randomblob(16)))`, and each node generated the token for itself, the same order would have a different token on every node.

## How rqlite solves this problem

rqlite stores your SQL in the Raft log exactly as you sent it. The node that receives a write also records two things with it, even if it forwards the request to the leader: its current time, and a random seed.

**Time.** When the new node replays Monday's insert on Friday, rqlite sets SQLite's clock to the recorded time for the duration of the statement. The order keeps its Monday timestamp on every node. This is what rqlite calls *clock pinning*.

**Random values.** A seed is the starting point from which random values are generated. While a node executes the request, `RANDOM()` and `RANDOMBLOB()` generate their values from the recorded seed, so every node generates exactly the same values, in the same order. Each request gets a new seed of its own, so different requests get different values.

Both also apply when a node replays its log after a restart.

In this request, the insert mentions neither the token nor the timestamp:

```bash
curl -XPOST 'localhost:4001/db/execute' -H 'Content-Type: application/json' -d '[
  "CREATE TABLE orders (id INTEGER PRIMARY KEY, item TEXT, token TEXT DEFAULT (hex(randomblob(16))), created_at TEXT DEFAULT CURRENT_TIMESTAMP)",
  ["INSERT INTO orders(item) VALUES(?)", "book"]
]'
```

For that row, `token` and `created_at` hold the same values on every node.

## Date and time functions

Clock pinning applies to `CURRENT_TIMESTAMP`, `CURRENT_DATE`, `CURRENT_TIME`, and [SQLite date and time functions](https://www.sqlite.org/lang_datefunc.html) that read the current time, such as `datetime('now')`, `date()`, and `unixepoch('subsec')`. SQLite evaluates the arguments and modifiers as usual. An expression with a fixed input, such as `date('2025-01-01')`, needs no clock reading.

A column default, a trigger fired by the statement, and an expression evaluated through a view all see the statement's time. You can also pass `"now"` as a parameter, as in `["INSERT INTO events (observed_at) VALUES (datetime(?))", "now"]`, because SQLite reads the pinned clock when it evaluates `datetime(?)`.

Each statement entry in a JSON request gets its own timestamp, including in a transaction. SQLite uses millisecond precision, so two entries can have the same time. If you put several SQL statements in **one string**, they share one timestamp. A SQL script sent to `/db/load` likewise has one timestamp for the whole script.

## Random functions

Seeding applies to [`RANDOM()`](https://www.sqlite.org/lang_corefunc.html#random) and [`RANDOMBLOB(N)`](https://www.sqlite.org/lang_corefunc.html#randomblob), however `N` is supplied: as a number, as a parameter, or as an expression. As with time, it makes no difference whether the call is in the statement, in a column default, or in a trigger.

All the statements in one request draw their values from a single sequence, which starts from the request's seed. Each call gets the next value in the sequence. So a statement such as `INSERT INTO samples(n) SELECT RANDOM() FROM orders` stores a different value in each row, and those values are the same on every node. Likewise a write which uses `ORDER BY RANDOM()` picks the same rows on every node.

## Which requests are covered?

| Request | How SQLite gets the current time and random values |
| --- | --- |
| `/db/execute` | Each statement uses its recorded time, and the request's recorded seed. |
| `/db/execute?queue` | Each queued entry keeps its original timestamp when requests are batched, and each batch gets a seed. Queued writes are always handled this way, even with `norwtime` or `norwrandom`. |
| `/db/request` | When the request goes through the Raft log, every statement uses the recorded time and seed, including a `SELECT` in the same request as a write. A read-only request served without going through the log uses the executing node's clock and random values. |
| `/db/load` | SQL text uses the script's recorded time and seed. Loading a binary SQLite database copies the stored values. |
| `/db/query` | The read connection uses the executing node's clock and random values. With explicit `level=strong`, rqlite instead rewrites recognized time and random expressions in the query text before execution, unless you specify `norwtime`, `norwrandom`, or `noparse`. |

With `?transaction`, SQLite can also write rows during commit. For example, flushing an FTS5 index can fire a trigger that inserts an audit row. Those writes use the timestamp of the last statement executed in the request, and continue the request's sequence of random values.

## Cases worth knowing about

### Reads

A query does not change the database, so rqlite leaves it to the node which serves it. `SELECT datetime('now')` returns that node's time, and `SELECT RANDOM()` returns a new value each time it is run, as you would expect.

### Turning it off

To let each node use its own clock for a write, add `?norwtime` to an ordinary `/db/execute`, `/db/request`, or SQL-text `/db/load` request. To let each node generate its own random values, add `?norwrandom`. With these options, a write which depends on the time or on random values can store different values on different nodes. Skipping SQL parsing with `?noparse` leaves both clock pinning and seeding enabled.

### Local time

SQLite's built-in current time is UTC. With `datetime('now', 'localtime')`, every node starts with the same instant, but each converts it using its operating system's time zone rules. For example, at midnight UTC a node set to UTC stores `00:00:00` as the time of day, while a node set to Tokyo stores `09:00:00`. The `utc` modifier also depends on the host's rules when it converts a local time to UTC. For reproducible writes across nodes and later log replay, store UTC and convert for display, or ensure the nodes use matching time zones and time zone data.

### Extensions

For a [SQLite extension](/docs/guides/extensions/), where a function gets its time or its random values determines the result. An extension that evaluates `CURRENT_TIMESTAMP` on the executing SQLite connection sees the pinned time. An extension that reads the operating system clock directly, or generates random values of its own, as many UUID functions do, can return a different value on each node. If the result must be identical across replicas, supply the value as a parameter, or build it from the built-in functions. For example, `lower(hex(randomblob(16)))` gives a random 32-character identifier which is the same on every node.

### Automatic row IDs

If a table reaches the largest row ID SQLite allows, SQLite chooses the row ID for each later insert at random from those not in use. Each node makes that choice for itself, so a row could get a different ID on different nodes. Supplying the ID in the insert avoids this.

## Credits

In earlier releases rqlite handled non-deterministic statements by parsing and rewriting the SQLite statements. Many thanks to [Ben Johnson](https://github.com/benbjohnson) who wrote the SQLite parser that rqlite used during those earlier releases.

[^1]:In other words, rqlite performs _statement-based replication_
