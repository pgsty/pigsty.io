# PGRDS Instance

> RDS version of PGSQL Instance focusing on PostgreSQL-native metrics

---

LLMS index: [llms.txt](/llms.txt)

---

> RDS version of PGSQL Instance: [Demo](https://demo.pigsty.io/ui/d/pgrds-instance)

PGRDS Instance is the RDS version of PGSQL Instance.
It shows PostgreSQL-native metrics and excludes host-level metrics.

`Buffer Allocation Rate` shows bytes allocated per second over the last minute, using the block size of the selected instance. It falls back to 8192 bytes when the block size metric is missing.

[![pgrds-instance](/img/panel/pgrds-instance.webp)](https://demo.pigsty.io/ui/d/pgrds-instance)
