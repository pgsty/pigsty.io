# PGRDS Cluster

> RDS version of PGSQL Cluster focusing on PostgreSQL-native metrics

---

LLMS index: [llms.txt](/llms.txt)

---

> RDS version of PGSQL Cluster: [Demo](https://demo.pigsty.io/ui/d/pgrds-cluster)

PGRDS Cluster is the RDS version of PGSQL Cluster.
It shows PostgreSQL-native metrics and excludes host-level metrics.

`Buffer Allocation Rate` shows bytes allocated per second over the last minute, using the block size of the primary. It falls back to 8192 bytes when the block size metric is missing.

[![pgrds-cluster](/img/panel/pgrds-cluster.webp)](https://demo.pigsty.io/ui/d/pgrds-cluster)
