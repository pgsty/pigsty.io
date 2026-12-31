# PGCAT Database

> Database info retrieved directly from database catalog

---

LLMS index: [llms.txt](/llms.txt)

---

> Database info from database catalog: [Demo](https://demo.pigsty.io/ui/d/pgcat-database)

PGCAT Database reads database-level information directly from the PostgreSQL system catalog and shows it.

`Activity` and the lock list show sessions connected to the selected database. `Blocked by` lists the processes blocking a session. `Block N` counts the sessions it blocks. Each SQL ranking shows up to 100 entries from the same database.

[![pgcat-database](/img/panel/pgcat-database.webp)](https://demo.pigsty.io/ui/d/pgcat-database)
