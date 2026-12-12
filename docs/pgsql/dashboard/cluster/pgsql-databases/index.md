# PGSQL Databases

> Database CRUD, slow queries, and table statistics across all instances

---

LLMS index: [llms.txt](/llms.txt)

---

> Database CRUD, slow queries, and table statistics: [Demo](https://demo.pigsty.io/ui/d/pgsql-databases)

PGSQL Databases focuses on database-level CRUD operations, slow queries, and table statistics across all instances in a cluster.

`Rows Modified` shows inserts, updates, and deletes per second for the selected database on the primary. `TPS` counts commits and rollbacks per second for that database on each instance. Both rates average the last five minutes. The longest active transaction includes only sessions in the `active` state. Lock counts are grouped by mode.

[![pgsql-databases](/img/panel/pgsql-database.webp)](https://demo.pigsty.io/ui/d/pgsql-databases)
