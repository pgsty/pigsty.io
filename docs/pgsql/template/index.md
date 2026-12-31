# Param Templates

> Use Pigsty's built-in Patroni config templates or customize your own

---

LLMS index: [llms.txt](/llms.txt)

---

Pigsty provides four preset Patroni/PostgreSQL config templates optimized for different workloads:

| Template                 | CPU Cores | Use Case          | Characteristics           |
|:-------------------------|:----------|:------------------|:--------------------------|
| [**`/docs/pgsql/template/oltp.yml`**](/docs/pgsql/template/oltp/)   | 4-128C    | OLTP transactions | High concurrency, low latency |
| [**`/docs/pgsql/template/olap.yml`**](/docs/pgsql/template/olap/)   | 4-128C    | OLAP analytics    | Large queries, high parallelism |
| [**`/docs/pgsql/template/crit.yml`**](/docs/pgsql/template/crit/)   | 4-128C    | Consistency-first | Consistency-first, detailed auditing |
| [**`/docs/pgsql/template/tiny.yml`**](/docs/pgsql/template/tiny/)   | 1-3C      | Tiny instances    | Resource-constrained envs |
{.full-width .wide .expand}

Use [**`pg_conf`**](/docs/pgsql/param/#pg_conf) to select a template.
The default is [**`/docs/pgsql/template/oltp.yml`**](/docs/pgsql/template/oltp/).

> The database tuning template [**`pg_conf`**](/docs/pgsql/param/#pg_conf) should be paired with the OS tuning template [**`node_tune`**](/docs/node/param/#node_tune-1).

All four standard templates set `wal_level` to `logical`.
PostgreSQL 18.6 adds the `output_plugin_libraries` security allowlist.
The four bootstrap profiles allow twelve output plugins by default: `pgoutput`, `test_decoding`, `wal2json`, `wal2mongo`, `decoder_raw`, `decoderbufs`, `pglogical_output`, `pgactive`, `spock_output`, `pgmqtt`, `kafgres`, and `pg_squeeze`. Install the corresponding package to use a third-party plugin.
Before you use another logical-decoding output plugin, review its code and privilege boundary.
Then add its exact library name through [`pg_parameters`](/docs/pgsql/param/#pg_parameters).
Patroni filters the template setting on older PostgreSQL versions that do not support it.


----------------

## Usage

Set [**`pg_conf`**](/docs/pgsql/param/#pg_conf) in the cluster definition.
We recommend a corresponding [**`node_tune`**](/docs/node/param/#node_tune-1) setting for OS tuning.

```yaml
pg-test:
  hosts:
    10.10.10.11: { pg_seq: 1, pg_role: primary }
    10.10.10.12: { pg_seq: 2, pg_role: replica }
  vars:
    pg_cluster: pg-test
    pg_conf: oltp.yml    # PostgreSQL config template (default)
    node_tune: oltp      # OS tuning template (default)
```

For critical financial workloads, use [**`/docs/pgsql/template/crit.yml`**](/docs/pgsql/template/crit/):

```yaml
pg-finance:
  hosts:
    10.10.10.21: { pg_seq: 1, pg_role: primary }
    10.10.10.22: { pg_seq: 2, pg_role: replica }
    10.10.10.23: { pg_seq: 3, pg_role: replica }
  vars:
    pg_cluster: pg-finance
    pg_conf: crit.yml    # PostgreSQL critical template
    node_tune: crit      # OS critical tuning
```

For low-spec VMs or dev environments, use [**`/docs/pgsql/template/tiny.yml`**](/docs/pgsql/template/tiny/):

```yaml
pg-dev:
  hosts:
    10.10.10.31: { pg_seq: 1, pg_role: primary }
  vars:
    pg_cluster: pg-dev
    pg_conf: tiny.yml    # PostgreSQL tiny template
    node_tune: tiny      # OS tiny tuning
```


----------------

## Comparison

The four templates differ significantly in key parameters:

### Connections & Memory

| Parameter                       | OLTP         | OLAP         | CRIT         | TINY         |
|:--------------------------------|:-------------|:-------------|:-------------|:-------------|
| **max_connections**             | 500/1000     | 500          | 500/1000     | 250          |
| **work_mem** range              | 64MB-1GB     | 64MB-8GB     | 64MB-1GB     | 16MB-256MB   |
| **maintenance_work_mem**        | 25% shmem    | 50% shmem    | 25% shmem    | 25% shmem    |
| **max_locks_per_transaction**   | 1-2x maxconn | 2-4x maxconn | 1-2x maxconn | 1-2x maxconn |
{.full-width .wide .expand}

### Parallel Query

| Parameter                           | OLTP            | OLAP    | CRIT      | TINY      |
|:------------------------------------|:----------------|:--------|:----------|:----------|
| **max_worker_processes**            | max(cpu+16, 24) | max(cpu+20, 28) | max(cpu+16, 24) | max(cpu+12, 20) |
| **max_parallel_workers**            | 50% cpu         | 80% cpu | 50% cpu   | 50% cpu   |
| **max_parallel_workers_per_gather** | 20% cpu (max 8) | 50% cpu | 0 (off)   | 0 (off)   |
| **parallel_setup_cost**             | 2000            | 1000    | 2000      | 1000      |
| **parallel_tuple_cost**             | 0.2             | 0.1     | 0.2       | 0.1       |
{.full-width .wide .expand}

### Sync Replication

| Parameter              | OLTP           | OLAP           | CRIT       | TINY           |
|:-----------------------|:---------------|:---------------|:-----------|:---------------|
| **synchronous_mode**   | depends pg_rpo | depends pg_rpo | forced on  | depends pg_rpo |
| **data_checksums**     | optional       | optional       | forced on  | optional       |
{.full-width .wide .expand}

### Vacuum Config

| Parameter                  | OLTP | OLAP  | CRIT | TINY |
|:---------------------------|:-----|:------|:-----|:-----|
| **vacuum_cost_delay**      | 20ms | 10ms  | 20ms | 20ms |
| **vacuum_cost_limit**      | 2000 | 10000 | 2000 | 2000 |
| **autovacuum_max_workers** | 3    | 3     | 3    | 2    |
{.full-width .wide .expand}

### Timeout & Security

| Parameter                               | OLTP    | OLAP   | CRIT      | TINY    |
|:----------------------------------------|:--------|:-------|:----------|:--------|
| **idle_in_transaction_session_timeout** | 10min   | off    | 1min      | 10min   |
| **log_min_duration_statement**          | 100ms   | 1000ms | 100ms     | 100ms   |
| **default_statistics_target**           | 400     | 1000   | 400       | 200     |
| **track_activity_query_size**           | 8KB     | 8KB    | 32KB      | 8KB     |
| **log_connections**                     | auth    | auth   | full      | default |
{.full-width .wide .expand}


### IO Config (PG18)

| Parameter           | OLTP           | OLAP           | CRIT          | TINY      |
|:--------------------|:---------------|:---------------|:--------------|:----------|
| **io_workers**      | 25% cpu (4-16) | 50% cpu (4-32) | 25% cpu (4-8) | 3         |
| **temp_file_limit** | 1/20 disk, max 100GB | 1/5 disk, max 400GB | 1/20 disk, max 100GB | 1/20 disk, max 100GB |
{.full-width .wide .expand}


----------------

## Selection Guide

- [**OLTP Template**](/docs/pgsql/template/oltp/): Default choice for most transaction processing. Ideal for e-commerce, social, gaming apps.

- [**OLAP Template**](/docs/pgsql/template/olap/): For data warehouses, BI reports, ETL. Allows large queries, high parallelism, relaxed timeouts.

- [**CRIT Template**](/docs/pgsql/template/crit/): For financial transactions, core accounting with strict consistency/security requirements. Forced sync replication, checksums, full audit.

- [**TINY Template**](/docs/pgsql/template/tiny/): For dev/test environments, resource-constrained VMs, Raspberry Pi. Minimizes resource usage, disables parallel queries.


----------------

## Custom Templates

Use an existing template as the basis for a custom template.
The templates are in `roles/pgsql/templates/`:

```bash
roles/pgsql/templates/
├── oltp.yml    # OLTP template (default)
├── olap.yml    # OLAP template
├── crit.yml    # CRIT critical template
└── tiny.yml    # TINY micro template
```

To create a custom template:

1. Copy an existing template.
2. Change the parameters as required.
3. Put the file in `roles/pgsql/templates/`.
4. Select it with [`pg_conf`](/docs/pgsql/param/#pg_conf).

Example:

```bash
cp roles/pgsql/templates/oltp.yml roles/pgsql/templates/myapp.yml
# Edit myapp.yml as needed
```

Then select the template in the cluster configuration:

```yaml
pg-myapp:
  vars:
    pg_conf: myapp.yml
```

Templates use Jinja2 syntax.
They calculate parameter values from node resources: CPU, memory, and disk.


----------------

## Tuning Strategy

For technical details on template parameter optimization, see [**Tuning Strategy**](/docs/pgsql/template/tune/):

- Memory tuning (shared buffers, work mem, max connections)
- CPU tuning (parallel query worker config)
- Storage tuning (WAL size, temp file limits)
- Manual parameter adjustment


----------------

## Related Parameters

- [**`pg_conf`**](/docs/pgsql/param/#pg_conf): PostgreSQL config template
- [**`node_tune`**](/docs/node/param/#node_tune-1): OS tuning template, should match `pg_conf`
- [**`pg_rto`**](/docs/pgsql/param/#pg_rto): Recovery time objective, affects failover timeout
- [**`pg_rpo`**](/docs/pgsql/param/#pg_rpo): Candidate-replica lag threshold; setting it to 0 enables synchronous replication in the general templates
- [**`pg_max_conn`**](/docs/pgsql/param/#pg_max_conn): Override template max connections
- [**`pg_shared_buffer_ratio`**](/docs/pgsql/param/#pg_shared_buffer_ratio): Shared buffer memory ratio
- [**`pg_storage_type`**](/docs/pgsql/param/#pg_storage_type): Storage type, affects IO params

---

Section pages:

- [Parameter Optimization Policy](/docs/pgsql/template/tune/): Learn the parameter optimization strategies Pigsty uses for the 4 different PostgreSQL workload scenarios.
- [OLTP Template](/docs/pgsql/template/oltp/): PostgreSQL config template optimized for online transaction processing workloads
- [OLAP Template](/docs/pgsql/template/olap/): PostgreSQL config template optimized for online analytical processing workloads
- [CRIT Template](/docs/pgsql/template/crit/): PostgreSQL parameter template for consistency-first workloads, with strict synchronous replication, data checksums, and detailed connection logging.
- [TINY Template](/docs/pgsql/template/tiny/): PostgreSQL config template optimized for micro instances and resource-constrained environments
