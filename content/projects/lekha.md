+++
title = "lekha"
description = "A small SQL database in Rust written by AI coding agents and checked against real SQLite at every step. 98.31% on SQLite's 5.9M test records, 0 wrong answers."
images = ["images/projects/lekha/live-compare.webp"]
+++

Say "laykh": लेख is Hindi for a piece of writing.

**lekha** is a small SQL database in Rust, written entirely by AI coding agents and checked against real SQLite at every step.
When lekha answers a query, it gives the same answer as SQLite; when a feature is not built yet, it returns a clear error instead of guessing.

[Try it in your browser](https://bettersandeep.github.io/lekha/) · [Run it on a Raspberry Pi](https://lekha.bettersandeep.com/) · [View on GitHub](https://github.com/bettersandeep/lekha) — open source, MIT license.

![lekha live page showing a SQL script, Run in your browser and Run on the Raspberry Pi buttons, and a side-by-side comparison with real SQLite.](/images/projects/lekha/live-compare.webp)

## Why build it

Can you trust code that no person wrote?
A SQL database is a sharp test for that question: every query has one right answer, and SQLite is the referee.

Instead of letting an agent declare itself done, a factory runner (**yantra**) grades every pull request against checks the agent cannot modify: SQLite's own public test suite, 16,000 random SQL statements compared against SQLite, held-out test files no agent has ever seen, and automated Qodo code reviews.

## At a glance

| Metric | Result |
|---|---|
| **SQLite's own test suite** | **5,799,930 of 5,899,831** records match SQLite (**98.31%**) |
| **Random SQL vs SQLite** | **4,736 of 16,000** statements give the exact same result (including all 2,000 writes), **0 wrong answers**; the rest return a clear error |
| **Unseen held-out test files** | **20,024 of 20,024** records, 0 wrong values |
| **Where it runs** | In your browser (WebAssembly) and on a Raspberry Pi 5 at home |
| **Implementation** | Rust, zero dependencies, in-memory, MIT license |

## What works today

- **Tables & indexes:** `CREATE TABLE`, `INTEGER PRIMARY KEY`, `DEFAULT`, `CREATE INDEX`, `DROP`
- **Queries:** `SELECT` with `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `DISTINCT`, `CROSS JOIN`, subqueries, `IN`, `EXISTS`, `CASE`, `CAST`, `COALESCE`, `NULLIF`
- **Writes & transactions:** `INSERT`, `UPDATE`, `DELETE`, `REPLACE`, conflict clauses (`IGNORE`, `REPLACE`, `FAIL`, `ABORT`, `ROLLBACK`), `BEGIN`, `COMMIT`, `ROLLBACK`
- **Safety:** built-in work counter so no query from a stranger can hang the Pi server

Not built yet (returns a clear error, never guesses): `LEFT`/`RIGHT`/`FULL JOIN ... ON`, `LIKE` and most text/date functions, views, triggers, `ALTER TABLE`, window functions, and on-disk storage.

## Speed vs SQLite

Every query on the live page runs in both lekha and real SQLite (3.45.2 in WebAssembly, or native SQLite on the Raspberry Pi 5) and compares both output and timing.

Indexed lookups for `=` and `IN` on `INTEGER PRIMARY KEY` or `INTEGER`/`FLOAT` indexes cut 200 primary-key lookups on 20,000 rows from 23× slower than SQLite down to **1.7× slower** (measured on Apple M4 Pro, median of 9 runs):

| Script | lekha | SQLite | Ratio |
|---|---|---|---|
| `GROUP BY` | 6.9 ms | 5.5 ms | 1.3× |
| Build 20,000 rows | 5.5 ms | 3.3 ms | 1.6× |
| Full scan with `WHERE` | 6.2 ms | 3.8 ms | 1.6× |
| `ORDER BY ... LIMIT` | 7.0 ms | 4.3 ms | 1.7× |
| 200 primary-key lookups | 6.5 ms | 3.8 ms | 1.7× |
| 5-table join (100,000 combinations) | 5.0 ms | 0.7 ms | 7.2× |

## How the factory works

AI agents write every line, while **yantra** enforces the rules:

1. A ticket specifies acceptance criteria and the exact file paths in scope.
2. A coding agent works in a fresh clone and gets a pre-commit Qodo review.
3. The runner verifies SQLite's suite, random SQL parity, scope boundaries, and a test-weakening guard.
4. A pull request opens, Qodo reviews the PR, and a human merges once every finding is resolved.

## Try it

Run it in your browser at [bettersandeep.github.io/lekha](https://bettersandeep.github.io/lekha/), on the Raspberry Pi 5 at [lekha.bettersandeep.com](https://lekha.bettersandeep.com/), or straight from a terminal:

```sh
curl --data-binary 'CREATE TABLE t(a INTEGER); INSERT INTO t VALUES(1),(2),(3); SELECT a FROM t WHERE a > 1' \
  https://lekha.bettersandeep.com/query
```
