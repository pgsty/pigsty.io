# PGSQL Alert

> Global key metrics and alert events for PGSQL

---

LLMS index: [llms.txt](/llms.txt)

---

> Global key metrics and alert events for PGSQL: [Demo](https://demo.pigsty.io/ui/d/pgsql-alert)

PGSQL Alert provides a global overview of core metrics and alert events for PostgreSQL clusters.

The `Firing` and `Pending` counts reflect the end of the selected time range. The list groups alerts still firing at that point by name and severity. Use the history chart to find alerts that have already resolved.

`PgbouncerQuerySlow` shows the one-minute mean query time per database. A `WARN` alert fires if the mean stays above 16 ms for three minutes.

[![pgsql-alert](/img/panel/pgsql-alert.webp)](https://demo.pigsty.io/ui/d/pgsql-alert)
