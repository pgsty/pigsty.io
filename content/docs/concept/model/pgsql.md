---
title: E-R Model of PostgreSQL Cluster
linkTitle: PGSQL Cluster
weight: 1101
description: Entity-Relationship model for PostgreSQL clusters in Pigsty, including E-R diagram, entity definitions, and naming conventions.
icon: fa-solid fa-share-nodes
module: [PGSQL]
categories: [Concept]
---


PGSQL organizes PostgreSQL as **clusters**. Each cluster is a logical group of database **instances** connected through **primary-replica** relationships.

Each cluster is an **autonomous** business unit with at least one **primary instance**. It exposes database capabilities through services.

There are four core entities in Pigsty's PGSQL module:

- **Cluster**: An autonomous PostgreSQL business unit and the top-level namespace for other entities.
- **Service**: A named abstraction that exposes capabilities and routes traffic through node ports.
- **Instance**: One PostgreSQL server, including its running processes and database files, on one node.
- **Node**: A hardware resource that runs Linux and Systemd. It can be a physical server, VM, container, or Pod.

Two business entities, **Database** and **Role**, complete this logical model:

![er-pgsql](/img/pigsty/er-pgsql.svg)


----------------

## Examples

The following two examples show the model. The four-node Pigsty [**sandbox**](/docs/deploy/sandbox) contains a three-node `pg-test` cluster:

```yaml
    pg-test:
      hosts:
        10.10.10.11: { pg_seq: 1, pg_role: primary }
        10.10.10.12: { pg_seq: 2, pg_role: replica }
        10.10.10.13: { pg_seq: 3, pg_role: replica, pg_offline_query: true }
      vars: { pg_cluster: pg-test }
```

This configuration defines a [**high-availability**](/docs/concept/ha/) PostgreSQL cluster with these entities:

|       <span class="text-secondary">**Cluster**</span>       | <span class="text-secondary">**Description**</span> |
|:-----------------------------------------------------------:|------------------------------------------------------|
|                       **`pg-test`**                         | PostgreSQL 3-node HA cluster                         |
|         <span class="text-success">**Instance**</span>      | <span class="text-success">**Description**</span>   |
|                      **`pg-test-1`**                        | PostgreSQL instance #1, default primary              |
|                      **`pg-test-2`**                        | PostgreSQL instance #2, initial replica              |
|                      **`pg-test-3`**                        | PostgreSQL instance #3, initial replica              |
|          <span class="text-info">**Service**</span>         | <span class="text-info">**Description**</span>      |
| [**`pg-test-primary`**](/docs/pgsql/service/#primary-service) | Read-write service (routes to primary pgbouncer)     |
| [**`pg-test-replica`**](/docs/pgsql/service/#replica-service) | Read traffic through PgBouncer. The primary can pass the check. |
| [**`pg-test-default`**](/docs/pgsql/service/#default-service) | Direct read-write service (routes to primary postgres) |
| [**`pg-test-offline`**](/docs/pgsql/service/#offline-service) | Offline queries, preferably directly to `pg-test-3` |
|         <span class="text-danger">**Node**</span>           | <span class="text-danger">**Description**</span>    |
|                       **`pg-test-1`**                          | `10.10.10.11` Node #1, hosts `pg-test-1` PG instance |
|                       **`pg-test-2`**                          | `10.10.10.12` Node #2, hosts `pg-test-2` PG instance |
|                       **`pg-test-3`**                          | `10.10.10.13` Node #3, hosts `pg-test-3` PG instance |
{.full-width .wide .expand}

![ha](/img/pigsty/ha.png)


--------

## Identity Parameters

The [**`PG_ID`**](/docs/pgsql/param#pg_id) parameter group assigns deterministic identities to PGSQL entities. Three parameters are required:

| Parameter                                            |   Type   | Level | Description              | Format                                          |
|:-----------------------------------------------------|:--------:|:-----:|:-------------------------|------------------------------------------------|
| [`pg_cluster`](/docs/pgsql/param#pg_cluster) | `string` | Cluster | Required cluster name | Must match `^[A-Za-z0-9-]+$` and cannot be `root` |
| [`pg_seq`](/docs/pgsql/param#pg_seq) | `int` | Instance | Required instance number | Nonnegative and unique in the physical cluster |
| [`pg_role`](/docs/pgsql/param#pg_role) | `enum` | Instance | Required instance role | `primary`, `replica`, `standby`, `offline`, `delayed` |
{.full-width .wide .expand}

`bin/validate` checks the merged host variables. You can set `pg_role: replica` for the group and override it with `primary` on one host. Each physical cluster needs exactly one `primary`. Patroni elections do not change this inventory label.

Pigsty derives names as follows.

| Entity       | Generation Rule                          | Example                                                 |
|--------------|------------------------------------------|---------------------------------------------------------|
| **Instance** | `{{ pg_cluster }}-{{ pg_seq }}`          | `pg-test-1`, `pg-test-2`, `pg-test-3`                   |
| **Service**  | `{{ pg_cluster }}-{{ service.name }}`         | `pg-test-primary`, `pg-test-replica`, `pg-test-offline` |
| **Node**     | Derived from the PG instance by default | `pg-test-1`, `pg-test-2`, `pg-test-3`                   |
{.full-width}

The `pg_id` role also derives `pg_service = {{ pg_cluster }}-{{ pg_role }}` from the inventory role. HAProxy names listeners from service definitions, so `pg-test-default` exists even though `default` is not an instance role.

[`node_id_from_pg`](/docs/node/param#node_id_from_pg) defaults to true. When `pg_cluster` and `pg_seq` are set, `node_id` derives the node name from the PostgreSQL instance, overriding [`nodename`](/docs/node/param#nodename).

To set a custom name, specify `node_id_from_pg: false` and `nodename` together. [`nodename_overwrite`](/docs/node/param#nodename_overwrite) controls only whether Pigsty sets the OS hostname.


--------

## Sharding Identity Parameters

To serve one business with multiple PostgreSQL clusters (**sharding**), use two additional identity parameters: [**`pg_shard`**](/docs/pgsql/param#pg_shard) and [**`pg_group`**](/docs/pgsql/param#pg_group).

All groups in a [Citus cluster](/docs/pgsql/config/cluster/#citus-cluster) share `pg_shard`. Each has a unique `pg_group`. Group 0 is the coordinator. This example shows only identity parameters, with physical cluster names such as `pg-citus0` and `pg-citus1`. You can also name each physical cluster independently, as in the [`ha/citus` template](/docs/conf/citus/).

```yaml
all:
  children:
    pg-citus0: # citus shard 0
      hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
      vars: { pg_cluster: pg-citus0 , pg_group: 0 }
    pg-citus1: # citus shard 1
      hosts: { 10.10.10.11: { pg_seq: 1, pg_role: primary } }
      vars: { pg_cluster: pg-citus1 , pg_group: 1 }
    pg-citus2: # citus shard 2
      hosts: { 10.10.10.12: { pg_seq: 1, pg_role: primary } }
      vars: { pg_cluster: pg-citus2 , pg_group: 2 }
    pg-citus3: # citus shard 3
      hosts: { 10.10.10.13: { pg_seq: 1, pg_role: primary } }
      vars: { pg_cluster: pg-citus3 , pg_group: 3 }
  vars:
    pg_mode: citus
    pg_shard: pg-citus
```

Pigsty has dedicated dashboards for horizontally sharded clusters. Use this naming convention to compare shard performance and load in those dashboards.

Other identity parameters support specific uses:

- [`pg_upstream`](/docs/pgsql/param#pg_upstream): Set the upstream for a backup cluster or cascading replication.
- [`gp_role`](/docs/pgsql/param#gp_role): Identify a Greenplum cluster role.
- [`pg_exporters`](/docs/pgsql/param#pg_exporters): Define external monitoring instances.
- [`pg_offline_query`](/docs/pgsql/param#pg_offline_query): Define offline query instances.

See the [**`PG_ID` parameter documentation**](/docs/pgsql/param#pg_id).



----------------

## Monitoring Label System

The built-in monitoring system uses these [**identity parameters**](#identity-parameters) to identify PostgreSQL entities.

```text
pg_up{cls="pg-test", ins="pg-test-1", ip="10.10.10.11", job="pgsql"}
pg_up{cls="pg-test", ins="pg-test-2", ip="10.10.10.12", job="pgsql"}
pg_up{cls="pg-test", ins="pg-test-3", ip="10.10.10.13", job="pgsql"}
```

The labels `cls`, `ins`, and `ip` identify the cluster name, instance name, and node IP. They accompany `job` in **all** native [**VictoriaMetrics**](/docs/concept/arch/infra#victoriametrics) metrics and [**VictoriaLogs**](/docs/concept/arch/infra#victorialogs) log streams.

These `job` values are fixed:

- `pgsql`: PostgreSQL metrics.
- `pgrds`: Remote PostgreSQL instance metrics.
- `postgres`: PostgreSQL CSV logs.
- `pgbackrest`: pgBackRest logs.

Other PostgreSQL components collect logs through `job: syslog`.

Specific entity metrics also have these identity labels:

- `datname`: Database name, if a metric belongs to a specific database.
- `relname`: Table name, if a metric belongs to a specific table.
- `idxname`: Index name, if a metric belongs to a specific index.
- `funcname`: Function name, if a metric belongs to a specific function.
- `seqname`: Sequence name, if a metric belongs to a specific sequence.
- `query`: Query fingerprint, if a metric belongs to a specific query.
