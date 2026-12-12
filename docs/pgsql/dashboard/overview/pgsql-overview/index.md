# PGSQL Overview

> Main dashboard for the PGSQL module

---

LLMS index: [llms.txt](/llms.txt)

---

> Main dashboard for the PGSQL module: [Demo](https://demo.pigsty.io/ui/d/pgsql-overview)

PGSQL Overview is the main dashboard for the PostgreSQL module.
It shows a global overview of the entire PGSQL module.

`Instances by Component` shows separate checks for PostgreSQL, PgBouncer, Patroni, exporters, and the VIP. A dark red tile indicates a failed check. The PgBouncer queue panel shows the highest waiting client count across clusters. A missing value means no application pool samples were reported.

[![pgsql-overview](/img/panel/pgsql-overview.webp)](https://demo.pigsty.io/ui/d/pgsql-overview)
