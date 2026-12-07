---
title: "Non-deterministic functions"
linkTitle: "Non-deterministic functions"
description: "How rqlite handles non-deterministic functions"
weight: 35
date: 2017-01-05
---

## Understanding the problem
rqlite performs _statement-based replication_. This means that every SQL statement is usually stored in the Raft log exactly in the form it was received. Each rqlite node then reads the Raft log and applies the SQL statements it finds there to its own local copy of SQLite.

But if a SQL statement contains a [non-deterministic function](https://www.sqlite.org/deterministic.html), this type of replication can result in different SQLite data on each node -- which is not meant to happen. For example, the following statement could result in a different SQLite database on each node:
```
INSERT INTO foo (n) VALUES(random());
```
This is because `RANDOM()` is evaluated by each node independently, and `RANDOM()` will almost certainly return a different value on each node.

## How rqlite solves this problem
An rqlite node addresses this issue by evaluating certain non-deterministic functions and _rewriting_ the SQL statement with their results before writing it to the Raft log. The rewritten statement is then applied to the SQLite database as usual.

## What does rqlite rewrite?

### `RANDOM()`
A SQL statement containing [`RANDOM()`](https://www.sqlite.org/lang_corefunc.html#random) is rewritten if **either** of the following is true:
- The statement is part of a write-request i.e. the request is sent to the `/db/execute` HTTP API.
- The statement is part of a read-request i.e. the request is sent to the `/db/query` HTTP API **and** the read-request is made with _Strong_ read consistency.

It is **not** rewritten if **either** of the following is true:
- `RANDOM()` is used as an `ORDER BY` qualifier. This does mean that certain `INSERT` statements are not rewritten e.g. `INSERT INTO foo (x) SELECT x FROM bar ORDER BY RANDOM()`. Executing such a statement may result in different data on each node.
- The HTTP request containing the SQL statement has the query parameter `norwrandom` present.

`RANDOM()` is replaced with a random integer between -9223372036854775808 and +9223372036854775807 by the rqlite node that first receives the SQL statement.

### `RANDOMBLOB(N)`
Any statement containing [`RANDOMBLOB(N)`](https://www.sqlite.org/lang_corefunc.html#randomblob) is rewritten using the same rules as `RANDOM()` except that it is replaced by a literal blob value containing N random bytes.

#### Examples
```bash
# Will be rewritten
curl -XPOST 'localhost:4001/db/execute' -H "Content-Type: application/json" -d '[
    "INSERT INTO foo(id, age) VALUES(1234, RANDOM())"
]'
curl -XPOST 'localhost:4001/db/execute' -H "Content-Type: application/json" -d '[
    "INSERT INTO bar(uuid) VALUES(hex(RANDOMBLOB(N)))"
]'

# RANDOM() rewriting explicitly disabled at request-time
curl -XPOST 'localhost:4001/db/execute?norwrandom' -H "Content-Type: application/json" -d '[
    "INSERT INTO foo(id, age) VALUES(1234, RANDOM())"
]'

# Not rewritten
curl -G 'localhost:4001/db/query' --data-urlencode 'q=SELECT * FROM foo WHERE id = RANDOM()'

# Rewritten
curl -G 'localhost:4001/db/query?level=strong' --data-urlencode 'q=SELECT * FROM foo WHERE id = RANDOM()'
```

### Date and time functions
An example of a non-deterministic time function in SQLite is:

`INSERT INTO datetime_text (d1) VALUES(datetime('now'))`

This is non-deterministic because `now` is evaluated at the moment of SQLite execution, and its value will change with each run. To ensure determinism, rqlite rewrites any statement containing [SQLite date and time functions](https://www.sqlite.org/lang_datefunc.html) before it is added to the Raft log. Specifically, it replaces occurrences of `now` with the current time at the moment the node receives the request containing the statement. This guarantees that the version stored in the Raft log remains constant.

The keywords `CURRENT_TIMESTAMP`, `CURRENT_DATE` and `CURRENT_TIME` are SQLite shorthand for `datetime('now')`, `date('now')` and `time('now')`, and rqlite rewrites them in the same way. For example, `CURRENT_TIMESTAMP` is replaced with `datetime()` applied to the time the node received the request, so every node stores the same value.
>Like `RANDOM()`, only write requests, and queries with _Strong_ read consistency, are rewritten.

#### Examples
```bash
# Will be rewritten
curl -XPOST 'localhost:4001/db/execute' -H "Content-Type: application/json" -d '[
    "INSERT INTO datetime_text (d1) VALUES(unixepoch('now'))"
]'

# Not rewritten, as rewriting is explicitly disabled at request-time
curl -XPOST 'localhost:4001/db/execute?norwtime' -H "Content-Type: application/json" -d '[
    "INSERT INTO datetime_text (d1) VALUES(unixepoch('now'))"
]'

# Will be rewritten, as CURRENT_TIMESTAMP is shorthand for datetime('now')
curl -XPOST 'localhost:4001/db/execute' -H "Content-Type: application/json" -d '[
    "INSERT INTO datetime_text (d1) VALUES(CURRENT_TIMESTAMP)"
]'

# Not rewritten, as it's a deterministic statement
curl -XPOST 'localhost:4001/db/execute' -H "Content-Type: application/json" -d '[
    "INSERT INTO datetime_text (d1) VALUES(date('2020-01-01'))"
]'
```

## What rqlite doesn't rewrite
<div style="border-left: 4px solid red; padding: 10px; background-color: #ffe6e6;">
<strong>⚠️ Warning:</strong> rqlite doesn't currently rewrite parameters for non-deterministic functions when those parameters are passed as part of a <i>Parameterized Query</i>. Make sure you use the non-parameterized version for those statements
</div>
<br>
rqlite only rewrites functions that are evaluated when the statement itself runs. Some statements instead store an expression in the database schema, and SQLite evaluates that expression later. The most common example is a column default:
```
CREATE TABLE foo (id INTEGER PRIMARY KEY, created DATETIME DEFAULT CURRENT_TIMESTAMP);
INSERT INTO foo (id) VALUES (1);
```
The `CREATE TABLE` statement is replicated exactly as written, which is what you want -- rewriting it would fix the default to the moment the table was created. But the `INSERT` doesn't mention `created`, so there is nothing for rqlite to rewrite. Instead, each node fills in the default itself, using its own clock, when it executes the `INSERT`. As a result, the value of `created` for that row may differ slightly from node to node.

The same is true of `RANDOM()` and the date and time functions when they appear in `CHECK` constraints, generated columns, index expressions, triggers, and views.

Whether this matters depends on your application. If a timestamp that differs by a few milliseconds between nodes is acceptable to you, column defaults work fine. If you need exactly the same value on every node, set the column explicitly in your `INSERT`:
```
INSERT INTO foo (id, created) VALUES (1, datetime('now'));
```
rqlite rewrites `datetime('now')` before the statement is stored in the Raft log, so every node writes the same value. Alternatively, generate the value in your application and pass it in.

## Local time
SQLite works in UTC unless you ask otherwise. The `localtime` modifier asks for the time as it is shown on the clock of the computer running SQLite:
```
INSERT INTO foo (id, created) VALUES (1, datetime('now', 'localtime'));
```
rqlite makes sure every node agrees on what `now` is. But each node then converts that time to its own local time, using the time zone its operating system is set to. If one node is set to UTC and another is set to Tokyo time, the first stores `2026-12-06 23:34:40` for this row, and the second stores `2026-12-07 08:34:40`.

The `utc` modifier, which converts a local time to UTC, uses the time zone of the node in the same way. Both modifiers behave like this wherever they are used in a statement which changes the database, including column defaults and triggers.

Whether this matters depends on how your nodes are set up. If every node is set to the same time zone, each will store the same value. If your nodes may be set to different time zones, you can store times in UTC, and convert them to local time when you read them or in your application.

## Try it out
You can examine how rqlite rewrites SQL statements, but without making any changes to the database. Send any SQL statement to the special endpoint `/db/sql` and rqlite will return the rewritten statement. For example:
```bash
$ curl -XPOST 'localhost:4001/db/sql?pretty' -H "Content-Type: application/json" -d '[
>      "INSERT INTO foo(v) VALUES(RANDOM())",
>      "INSERT INTO foo(v) VALUES(RANDOMBLOB(16))"
> ]'
{
    "results": [
        {
            "original": "INSERT INTO foo(v) VALUES(RANDOM())",
            "rewritten": "INSERT INTO \"foo\" (\"v\") VALUES (954556320032354600)"
        },
        {
            "original": "INSERT INTO foo(v) VALUES(RANDOMBLOB(16))",
            "rewritten": "INSERT INTO \"foo\" (\"v\") VALUES (x'C3CF32746F0B10FD0D0E1F3AEC6D877B')"
        }
    ]
}

$ curl -G 'localhost:4001/db/sql?pretty' --data-urlencode 'q=INSERT INTO foo(t) VALUES(datetime("now"))'
{
    "results": [
        {
            "original": "INSERT INTO foo(t) VALUES(datetime(\"now\"))",
            "rewritten": "INSERT INTO \"foo\" (\"t\") VALUES (datetime(2461077.945987))"
        }
    ]
}

$ curl -G 'localhost:4001/db/sql?pretty' --data-urlencode 'q=INSERT INTO foo(t) VALUES(CURRENT_TIMESTAMP)'
{
    "results": [
        {
            "original": "INSERT INTO foo(t) VALUES(CURRENT_TIMESTAMP)",
            "rewritten": "INSERT INTO \"foo\" (\"t\") VALUES (datetime(2461077.945987))"
        }
    ]
}
```

## Credits
Many thanks to [Ben Johnson](https://github.com/benbjohnson) who wrote the SQLite parser used by rqlite.
