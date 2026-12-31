# PGCAT Query

> Query details from database catalog

---

LLMS index: [llms.txt](/llms.txt)

---

> Query details from database catalog: [Demo](https://demo.pigsty.io/ui/d/pgcat-query)

PGCAT Query shows query details from the database catalog.
These details include SQL text and execution statistics.

`Statement Detail` looks up the query ID in `pg_stat_statements` for the current database. It shows up to 100 entries ordered by descending mean execution time. The same query can have multiple entries when different users run it.

[![pgcat-query](/img/panel/pgcat-query.webp)](https://demo.pigsty.io/ui/d/pgcat-query)
