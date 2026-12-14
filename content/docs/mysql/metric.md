---
title: Metrics
weight: 5016
description: Label model, derived-metric dictionary, and raw metric families of the MYSQL module.
icon: fa-solid fa-gauge-high
module: [MYSQL]
categories: [Reference]
aliases: [/docs/pilot/mysql/metric]
---

MYSQL metrics come from `mysqld_exporter` (`mysql_` raw metrics), `node_exporter` backup textfiles (`/var/lib/node_exporter/textfile/mysql.prom`), and vmalert recording rules (`mysql:ins:*` / `mysql:cls:*`). Dashboards and alerts primarily use recording rules; this page is their complete dictionary.

--------

[`files/victoria/rules/mysql.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/mysql.yml) provides **70 module recording rules**, all listed here. `mysql_exporter_up = up{job="mysql"}` additionally comes from Infra's [**shared liveness recording rules**](/docs/infra/metric#shared-liveness-recording-rules). These recorded metrics do not appear at the raw `mysqld_exporter` endpoint. `mysql_up` is the exporter's database connection probe result.

## Common Labels

The `mysqld_exporter` targets carry `job=mysql`, `cls`, `ins`, `ip`, and `topology` (`standalone` or `innodb_cluster`). The `mysql:cls:*` rules aggregate by `cls` and `topology`. Backup timestamps come from `node_exporter` and join MySQL targets on `ip`. Each recording rule name below links to its expression.


--------

## Availability

| Metric | Meaning |
|:---|:---|
| [`mysql:ins:exporter_up`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L23) | Scrape success (transport health) |
| [`mysql:ins:up`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L26) | MySQL connection probe success (database health) |
| [`mysql:ins:uptime`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L29) | Instance uptime in seconds |
| [`mysql:cls:instances`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L33) | Expected members, fixed at 3 for an InnoDB Cluster with scrape targets. Other topologies count scrape targets. |
| [`mysql:cls:up`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L38) | Number of successful `mysql_up` probes. Check GR membership separately. |
| [`mysql:cls:health`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L228) | Cluster health: 2 healthy / 1 degraded-writable / 0 critical |
{.full-width}

For InnoDB Cluster, `mysql:cls:health` requires at least two ONLINE members and exactly one ONLINE primary. It returns 2 with all three online, 1 with two online, and 0 when either condition fails. For a standalone instance the value is `2 × mysql:cls:up`.


--------

## Workload

| Metric | Meaning |
|:---|:---|
| [`mysql:ins:qps`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L44) | Per-second increase in `Questions` over 1 minute |
| [`mysql:ins:tps`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L47) | Combined rate of `commit` and `rollback` commands over 1 minute |
| [`mysql:ins:read_qps`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L50) / [`mysql:ins:write_qps`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L53) | 1-minute rates. Reads count `select` and `show.*`. Writes count `insert`, `update`, `delete`, `replace`, and `load`. |
| [`mysql:ins:row_ops`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L56) | InnoDB row operations (read/insert/update/delete dimensions) |
| [`mysql:ins:statement_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L61) | Performance-schema statement rate |
| [`mysql:ins:statement_latency`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L64) | Mean statement latency (seconds) |
| [`mysql:ins:rows_examined_per_query`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L69) | Average rows examined per query |
| [`mysql:ins:statement_errors`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L135) | Statement error rate |
| [`mysql:ins:slow_queries`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L88) / [`mysql:ins:slow_query_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L91) | 5-minute slow-query rate and its ratio to 1-minute QPS. The windows differ, which matters during traffic spikes. |
| [`mysql:ins:no_index_queries`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L138) | Rate of queries using no index |
{.full-width .wide .expand}


--------

## Connections and Sessions

| Metric | Meaning |
|:---|:---|
| [`mysql:ins:connections`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L73) | Current connections (Threads_connected) |
| [`mysql:ins:connection_usage`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L76) | Connections / `max_connections` |
| [`mysql:ins:connection_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L79) | New connection rate |
| [`mysql:ins:threads_running`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L82) / [`mysql:ins:threads_cached`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L85) | Active / cached threads |
| [`mysql:ins:aborted_connects`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L94) / [`mysql:ins:aborted_clients`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L97) | Failed handshakes / abnormal disconnects |
| [`mysql:ins:connection_errors`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L100) | Total connection error rate |
| [`mysql:ins:rx_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L104) / [`mysql:ins:tx_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L107) | Network receive / transmit rate |
{.full-width}


--------

## Temp Tables, Scans, and Caches

| Metric | Meaning |
|:---|:---|
| [`mysql:ins:tmp_tables`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L111) / [`mysql:ins:tmp_disk_tables`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L114) | Creation rates for all internal temporary tables and the on-disk subset over 5 minutes. |
| [`mysql:ins:tmp_disk_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L117) | Share of temp tables spilling to disk |
| [`mysql:ins:full_joins`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L120) / [`mysql:ins:full_scans`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L123) | Index-less join / full scan rate |
| [`mysql:ins:sort_merge_passes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L126) | Sort merge passes (undersized sort buffer signal) |
| [`mysql:ins:table_open_cache_hit_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L129) | Table open cache hit ratio |
| [`mysql:ins:open_files_usage`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L132) | Open file usage ratio |
{.full-width}


--------

## InnoDB

| Metric | Meaning |
|:---|:---|
| [`mysql:ins:buffer_pool_hit_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L142) | Buffer pool hit ratio |
| [`mysql:ins:buffer_pool_usage`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L145) / [`mysql:ins:buffer_pool_dirty_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L148) | Data bytes divided by pool capacity / dirty bytes divided by data bytes |
| [`mysql:ins:buffer_pool_waits`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L151) | Free-page wait rate (memory pressure signal) |
| [`mysql:ins:data_read_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L154) / [`mysql:ins:data_write_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L157) | Data file read / write throughput |
| [`mysql:ins:data_reads`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L160) / [`mysql:ins:data_writes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L163) / [`mysql:ins:data_fsyncs`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L166) | Data file I/O and fsync rates |
| [`mysql:ins:redo_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L170) | Redo write throughput |
| [`mysql:ins:redo_utilization`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L173) | Redo capacity utilization (checkpoint lag) |
| [`mysql:ins:log_waits`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L176) | Redo buffer wait rate |
| [`mysql:ins:row_lock_waits`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L179) / [`mysql:ins:row_lock_time`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L182) | 5-minute rates of row lock waits per second / accumulated wait seconds per second |
| [`mysql:ins:deadlocks`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L185) | Deadlock rate |
| [`mysql:ins:history_list_length`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L188) | Purge lag (history list length) |
| [`mysql:ins:binlog_bytes`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L191) | Total on-disk binlog size (bytes) |
{.full-width .wide .expand}


--------

## Group Replication

Instance membership flags have value 1 or are absent. False conditions produce no series, so alerts use `unless`:

| Metric | Meaning |
|:---|:---|
| [`mysql:ins:gr_member`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L196) | Instance is in any MGR member state |
| [`mysql:ins:gr_online`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L202) | Instance is ONLINE |
| [`mysql:ins:gr_primary`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L205) / [`mysql:ins:gr_secondary`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L208) | Instance is the ONLINE primary / a secondary |
{.full-width}

Cluster-level quorum and topology:

| Metric | Meaning |
|:---|:---|
| [`mysql:cls:gr_online_members`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L211) | ONLINE member count |
| [`mysql:cls:gr_primary_members`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L216) | ONLINE primary count |
| [`mysql:cls:gr_quorum`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L221) | Majority held (0/1) |
| [`mysql:cls:gr_single_primary`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L224) | Exactly one primary (0/1) |
{.full-width}

Replication pipeline (certification and apply):

| Metric | Meaning |
|:---|:---|
| [`mysql:ins:gr_certifier_queue`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L235) / [`mysql:ins:gr_applier_queue`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L238) | Transactions backed up in certification / applier queues |
| [`mysql:ins:gr_certifier_queue_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L252) / [`mysql:ins:gr_applier_queue_ratio`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L255) | Queue depth relative to flow-control thresholds |
| [`mysql:ins:gr_checked_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L244) / [`mysql:ins:gr_applied_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L247) | Certification / apply throughput |
| [`mysql:ins:gr_conflict_rate`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L241) | Certification conflict rate (should be 0 under single-primary) |
{.full-width}


--------

## Backups

`mysql-backup` writes `/var/lib/node_exporter/textfile/mysql.prom`, then metrics are joined to instances and clusters by `ip`. Since backups follow the runtime primary, freshness is evaluated at cluster level, for example `time() - mysql:cls:backup_time`:

| Metric | Meaning |
|:---|:---|
| [`mysql:ins:backup_time`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L261) | Unix timestamp in seconds of this node's latest successful local full physical backup |
| [`mysql:cls:backup_time`](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/victoria/rules/mysql.yml#L264) | Unix timestamp in seconds of the latest successful local full physical backup across all cluster members |
{.full-width}

--------

## Raw Metric Families

For data not covered by derived metrics, query raw exporter families:

| Prefix | Content |
|:---|:---|
| `mysql_up` / `up` | Database probe / scrape status |
| `mysql_global_status_*` | Full `SHOW GLOBAL STATUS` counters |
| `mysql_global_variables_*` | Key system variables (e.g. `max_connections`) |
| `mysql_perf_schema_events_statements_*` | Statement digests (top 50 by digest) |
| `mysql_perf_schema_table_io_waits_*` / `..._index_io_waits_*` | Table / index I/O waits |
| `mysql_perf_schema_replication_group_member_info` | MGR membership (`member_state` / `member_role` dimensions) |
| `mysql_perf_schema_transactions_*` / `mysql_perf_schema_conflicts_detected_total` | MGR certification, applier queues, and conflicts |
| `mysql_binlog_*` | Binlog file count and size |
| `mysql_info_schema_processlist_*` | Session distribution by state |
| `mysql_backup_last_success_timestamp_seconds` / `mysql_backup_size_bytes` | Latest successful physical backup timestamp and size in bytes (`node_exporter` textfile) |
{.full-width}

Browse the complete list with the `mysql_` prefix in VictoriaMetrics vmui (`/select/vmui`).
