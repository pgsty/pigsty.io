# PGSQL Query

> Detailed info for a query type (QPS/RT)

---

LLMS index: [llms.txt](/llms.txt)

---

> Detailed info for a query type: [Demo](https://demo.pigsty.io/ui/d/pgsql-query)

PGSQL Query shows calls per second (QPS) and response time for a single query.

`Query Response Time (1m)` compares mean execution time per call, mean PgBouncer query time, and PostgreSQL active time per committed transaction over the same one-minute window.

Shared block panels use each instance’s block size to convert blocks to bytes. `per Call` is the average byte count per execution and `per Second` is a byte rate. Writes appear below zero in the read/write comparison, as do dirtied bytes in the hit/dirty comparison. `Shared Block Access (1h)` adds bytes read and bytes found in shared buffers over the last hour.

[![pgsql-query](/img/panel/pgsql-query.webp)](https://demo.pigsty.io/ui/d/pgsql-query)
