---
title: Customize Pigsty with Configuration
linkTitle: Customize
weight: 270
description: Define nodes, modules, databases, and users in the Pigsty inventory.
icon: fa-solid fa-code
module: [PIGSTY]
categories: [Tutorial]
---

You can generate a configuration file with the [configuration wizard](/docs/concept/iac/configure/).
You can also write the file yourself.
This guide builds an [inventory](/docs/concept/iac/inventory/) in stages.

The `deploy.yml` playbook deploys NODE, INFRA, ETCD, MINIO, and PGSQL when the inventory defines them.
VAULT, Docker, Redis, Kafka, native MySQL, JUICE, and VIBE require their own playbooks.
The procedures below show the configuration and playbooks for each stage.

Work in `~/pigsty` on the admin node. The examples show the inventory structure at each stage. Merge them into your existing `pigsty.yml`, keeping generated credentials and other global settings. After each change, run `bin/validate pigsty.yml` and check the addresses, groups and SSH access.

## Minimal Configuration

The smallest valid configuration defines [`admin_ip`](/docs/infra/param#admin_ip).
This is the IP address of the administration node where you installed Pigsty:

```yaml {tab="Minimal" group="minimal-mirror" value="minimal"}
all: { vars: { admin_ip: 10.10.10.10 } }
```

```yaml {tab="Mirror" value="mirror"}
# Set region: china to use mirrors
all: { vars: { admin_ip: 10.10.10.10, region: china } }
```

This inventory defines no deployment targets.
With this configuration, `./deploy.yml` generates a self-signed certificate authority (CA) in `files/pki/ca`.
The CA issues certificates for the deployment.

Set [`region`](/docs/infra/param/#region) to select a software repository region.
The available values are `default`, `china`, and `europe`.

## Add Nodes

The [NODE module](/docs/node/) manages the nodes in the inventory.
Add a node IP address to include that node in NODE module deployment:

```yaml {tab="Minimal" group="minimal-mirror" value="minimal"}
all:  # Remember to replace 10.10.10.10 with your actual IP
  children: { nodes: { hosts: { 10.10.10.10: {} } } }
  vars:
    admin_ip: 10.10.10.10                   # Current node IP
    region: default                         # Default repos
    node_repo_modules: node,pgsql,infra     # Add node, pgsql, infra repos
```

```yaml {tab="Mirror" value="mirror"}
all:  # Remember to replace 10.10.10.10 with your actual IP
  children: { nodes: { hosts: { 10.10.10.10: {} } } }
  vars:
    admin_ip: 10.10.10.10                 # Current node IP
    region: china                         # Use mirrors
    node_repo_modules: node,pgsql,infra   # Add node, pgsql, infra repos
```

These examples add two [global parameters](/docs/concept/iac/parameter/):

- [`node_repo_modules`](/docs/node/param/#node_repo_modules) selects the software repositories to add.
- [`region`](/docs/infra/param/#region) selects the repository region.

The NODE module uses these repositories to install the required packages.
Other [NODE parameters](/docs/node/param/) control node names, DNS, NTP, kernel parameters, tuning, monitoring, and log collection.
You can use the default values for the initial deployment.

For the first standalone node in a fresh installation, initialize the local CA before running `node.yml`. The playbook distributes `files/pki/ca/ca.crt` to the target nodes. These commands use the `nodes` group defined above.

```bash
./deploy.yml -i pigsty.yml -l localhost,nodes -t ca
./node.yml -i pigsty.yml -l nodes
```

For an existing deployment, keep the original admin node’s PKI. If you are going straight to INFRA in the next section, skip these two commands. `infra.yml` includes the CA and node setup steps.

| ID | [NODE](/docs/node/) | [INFRA](/docs/infra/) | [**ETCD**](/docs/etcd/) | [PGSQL](/docs/pgsql/) | Description |
|:--:|:-------------------:|:---------------------:|:-----------------------:|:---------------------:|:------------|
| 1  |    `10.10.10.10`    |           -           |            -            |           -           | Add node    |
{.full-width .wide .expand}

## Add Infrastructure

The infrastructure supplies monitoring, alerting, dashboards, NTP, and DNS.
To deploy the [INFRA module](/docs/infra/), define the `infra` group:

```yaml {tab="Minimal" group="minimal-mirror" value="minimal"}
all:  # Simply changed group name from nodes -> infra and added infra_seq
  children: { infra: { hosts: { 10.10.10.10: { infra_seq: 1 } } } }
  vars:
    admin_ip: 10.10.10.10
    region: default
    node_repo_modules: node,pgsql,infra
```

```yaml {tab="Mirror" value="mirror"}
all:  # Simply changed group name from nodes -> infra and added infra_seq
  children: { infra: { hosts: { 10.10.10.10: { infra_seq: 1 } } } }
  vars:
    admin_ip: 10.10.10.10
    region: china
    node_repo_modules: node,pgsql,infra
```

Set [`infra_seq`](/docs/infra/param/#infra_seq) to identify each INFRA node.
This [identity parameter](/docs/concept/iac/parameter#identity-parameters) distinguishes nodes in deployments with multiple INFRA nodes.

Run `infra.yml` to install INFRA and NODE on `10.10.10.10`:

```bash title="~/pigsty"
./infra.yml -i pigsty.yml -l localhost,infra   # Prepare the CA and initialize the infra group
```

{{< asciinema file="demo/infra.cast" markers="4:Execute" speed="1.3" autoplay="true" loop="true" >}}

`infra.yml` reapplies the NODE configuration. Review existing repositories, networking and system tuning on the target first. Include `localhost` in the limit for the CA tasks.

After this stage, the node has monitoring services and node monitoring.
It does not yet have a PostgreSQL database service.

If you only need Grafana and Victoria monitoring, you can stop here.
The [`infra` template](/docs/conf/infra/) supports this use.
Pigsty also supports PostgreSQL without the infrastructure through [Slim Installation](/docs/setup/slim/).

| ID | [NODE](/docs/node/) | [INFRA](/docs/infra/) | [**ETCD**](/docs/etcd/) | [PGSQL](/docs/pgsql/) | Description            |
|:--:|:-------------------:|:---------------------:|:-----------------------:|:---------------------:|:-----------------------|
| 1  |    `10.10.10.10`    |       `infra-1`       |            -            |           -           | Add infrastructure     |
{.full-width .wide .expand}

## Deploy Database Cluster

To add PostgreSQL, define the [PGSQL module](/docs/pgsql/) and its [ETCD dependency](/docs/etcd/):

```yaml {tab="Minimal" group="minimal-mirror" value="minimal"}
all:
  children:
    infra:   { hosts: { 10.10.10.10: { infra_seq: 1 } } }
    etcd:    { hosts: { 10.10.10.10: { etcd_seq:  1 } } } # Add etcd cluster
    pg-meta: { hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }, vars: { pg_cluster: pg-meta } } # Add pg cluster
  vars: { admin_ip: 10.10.10.10, region: default, node_repo_modules: 'node,pgsql,infra' }
```

```yaml {tab="Mirror" value="mirror"}
all:
  children:
    infra:   { hosts: { 10.10.10.10: { infra_seq: 1 } } }
    etcd:    { hosts: { 10.10.10.10: { etcd_seq:  1 } } } # Add etcd cluster
    pg-meta: { hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }, vars: { pg_cluster: pg-meta } } # Add pg cluster
  vars: { admin_ip: 10.10.10.10, region: china, node_repo_modules: 'node,pgsql,infra' }
```

The `etcd` group defines a single-node etcd cluster.
The `pg-meta` group defines a single-node PostgreSQL cluster.

Install ETCD first.
PGSQL uses ETCD for high-availability consensus.
Run the module playbooks in this order:

```bash title="~/pigsty"
./etcd.yml  -i pigsty.yml -l etcd      # Install ETCD module on etcd group
./pgsql.yml -i pigsty.yml -l pg-meta   # Install PGSQL module on pg-meta group
```

On a running installation, limit each module playbook to the new group. Check the targets with `--list-hosts` first. Rerunning the entire playbook [can affect existing services](/docs/setup/install/#deploy).
After these playbooks complete successfully, PostgreSQL is available.

| ID | [NODE](/docs/node/) | [INFRA](/docs/infra/) | [**ETCD**](/docs/etcd/) | [PGSQL](/docs/pgsql/) | Description                     |
|:--:|:-------------------:|:---------------------:|:-----------------------:|:---------------------:|:--------------------------------|
| 1  |    `10.10.10.10`    |       `infra-1`       |        `etcd-1`         |     `pg-meta-1`       | Add etcd and PostgreSQL cluster |
{.full-width .wide .expand}

The procedures use four playbooks to deploy four modules on one node:

- [`node.yml`](/docs/node/playbook#nodeyml) deploys NODE.
- [`infra.yml`](/docs/infra/playbook#infrayml) deploys INFRA.
- [`etcd.yml`](/docs/etcd/playbook#etcdyml) deploys ETCD.
- [`pgsql.yml`](/docs/pgsql/playbook#pgsqlyml) deploys PGSQL.

## Define Databases and Users

Only changes to `pg-meta` are shown here. Keep `infra`, `etcd` and `all.vars` from the previous stage. Define users and databases first, then create them in dependency order.

Define PostgreSQL [databases](/docs/pgsql/config/db/) and [users](/docs/pgsql/config/user/) in the inventory:

```yaml title="~/pigsty/pigsty.yml"
all:
  children:
    # Other groups and variables hidden for brevity
    pg-meta:
      hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
      vars:
        pg_cluster: pg-meta
        pg_users:       # Define database users
          - { name: dbuser_meta ,password: DBUser.Meta ,pgbouncer: true ,roles: [dbrole_admin] ,comment: admin user  }
        pg_databases:   # Define business databases
          - { name: meta ,comment: pigsty meta database }
```

[`pg_users`](/docs/pgsql/param/#pg_users) defines the `dbuser_meta` account with the example password `DBUser.Meta`.
[`pg_databases`](/docs/pgsql/param/#pg_databases) defines the `meta` database.
Replace the example password before deployment.

Database and user parameters control their properties.
If you define these parameters before deployment, [`pgsql.yml`](/docs/pgsql/playbook#pgsqlyml) creates the databases and users.

For an existing cluster, use these commands to create or change [users](/docs/pgsql/admin/user/) and [databases](/docs/pgsql/admin/db/):

> [!WARNING] Check the baseline on an existing `meta` database
> This example omits `baseline`. If you started with `conf/meta.yml`, check the `meta` entry in `pg_databases`. Provisioning it again with `baseline: cmdb.sql` drops and recreates the `pigsty` and `pglog` schemas. To keep existing data, remove the field or [skip the baseline for this run](/docs/pgsql/config/db/#baseline). Initialize the [CMDB](/docs/concept/iac/cmdb/) separately if needed.

```bash title="~/pigsty"
bin/pgsql-user pg-meta dbuser_meta      # Ensure user dbuser_meta exists in pg-meta
bin/pgsql-db   pg-meta meta             # Ensure database meta exists in pg-meta
```

## Configure PG Version and Extensions

Pigsty supports [multiple PostgreSQL major versions](/docs/pgsql/config/kernel/) and up to [{{< param pgext_count >}} packaged extensions](/ext/list/). See the [extension guide](/docs/pgsql/ext/) for installation options.
The example below replaces PostgreSQL 18 with PostgreSQL 16.

Use a disposable lab for this example. Replacing the cluster requires removing it and creating another one. Plan a migration separately for existing application data.

> [!WARNING] Verify the target and an independent backup
> `pgsql-rm.yml` deletes data and attempts to remove pgBackRest backups by default. The commands below only list targets and preview tasks. Confirm that the old cluster is disposable and the backup can be restored independently, then follow the [removal playbook](/docs/pgsql/playbook#pgsql-rmyml) before recreating the cluster.

```bash
./pgsql-rm.yml -l pg-meta --list-hosts
./pgsql-rm.yml -l pg-meta --check
```

Set these parameters in the new configuration:

- [`pg_extensions`](/docs/pgsql/param/#pg_extensions) [installs](/docs/pgsql/ext/install/) `timescaledb`, `postgis`, and `pgvector` packages.
- [`pg_libs`](/docs/pgsql/param/#pg_libs) [loads](/docs/pgsql/ext/config/) the `timescaledb`, `pg_stat_statements`, and `auto_explain` libraries.
- [`pg_databases`](/docs/pgsql/param/#pg_databases) [enables](/docs/pgsql/ext/create/) `vector`, `postgis`, and `timescaledb` in the `meta` database.

```yaml
all:
  children:
    infra:   { hosts: { 10.10.10.10: { infra_seq: 1 } } }
    etcd:    { hosts: { 10.10.10.10: { etcd_seq:  1 } } } # Add etcd cluster
    pg-meta:
      hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
      vars:
        pg_cluster: pg-meta
        pg_version: 16   # Specify PG version as 16
        pg_extensions: [ timescaledb, postgis, pgvector ]      # Install these extensions
        pg_libs: 'timescaledb, pg_stat_statements, auto_explain'  # Preload these extension libraries
        pg_databases:
          - { name: meta ,comment: pigsty meta database ,extensions: [vector, postgis, timescaledb ] }
        pg_users: [ { name: dbuser_meta ,password: DBUser.Meta ,pgbouncer: true ,roles: [dbrole_admin] ,comment: admin user } ]

  vars:
    admin_ip: 10.10.10.10
    region: default
    node_repo_modules: node,pgsql,infra

```

Then run the PostgreSQL deployment playbook:

```bash
./pgsql.yml -i pigsty.yml -l pg-meta   # Install PG16 and extensions, recreate pg-meta cluster
```

## Add More Nodes

Add the `pg-test` group to the existing inventory first. The example shows how the groups fit together. Keep the existing users, databases and global configuration. All three new hosts must be reachable over SSH from the admin node.

```yaml
all:
  children:
    infra:   { hosts: { 10.10.10.10: { infra_seq: 1 } } }
    etcd:    { hosts: { 10.10.10.10: { etcd_seq: 1 } }, vars: { etcd_cluster: etcd } }
    pg-meta: { hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }, vars: { pg_cluster: pg-meta } }
    pg-test:
      hosts:
        10.10.10.11: { pg_seq: 1, pg_role: primary }
        10.10.10.12: { pg_seq: 2, pg_role: replica  }
        10.10.10.13: { pg_seq: 3, pg_role: replica  }
      vars: { pg_cluster: pg-test }
```

Confirm that `pg-test` contains only the three new hosts, then initialize them. You can also use `bin/node-add 10.10.10.11` for one address at a time.

```bash
bin/validate pigsty.yml
./node.yml -i pigsty.yml -l pg-test --list-hosts
bin/node-add pg-test
```

{{< asciinema file="demo/node.cast" markers="4:Execute" speed="1.3" autoplay="true" loop="true" >}}


--------

## Deploy HA PostgreSQL Cluster

Once the nodes are ready, deploy `pg-test` with the PGSQL playbook below or its `bin/pgsql-add pg-test` wrapper. Run one of the two.

```bash
./pgsql.yml -i pigsty.yml -l pg-test
```

PostgreSQL now has one primary and two replicas. The example still has a single etcd member. For production, plan the etcd quorum and failure domains using the [high availability requirements](/docs/concept/ha/) or see the [four-node template](/docs/conf/full/).

{{< asciinema file="demo/pgsql.cast" markers="4:Execute" speed="1.3" autoplay="true" loop="true" >}}

## Deploy Redis Cluster

These commands use the three groups in the [Redis demo inventory](/docs/conf/redis/). Merge the groups you need, configure credentials and initialize the corresponding nodes first. Deploy replication, Sentinel or Cluster as needed.

```bash
bin/redis-add redis-ms
bin/redis-add redis-meta
bin/redis-add redis-test
```

For Redis high availability, use cluster mode or sentinel mode.
See [Redis Configuration](/docs/redis/config/).

## Deploy Silo Object Storage

The [MINIO module](/docs/minio/) deploys Silo object storage.
Silo implements the S3 interface and can store [PostgreSQL backups](/docs/pgsql/backup/repository/).
The module, inventory group, and playbooks keep the `minio` name for compatibility.

Define the `minio` group, data mounts and service endpoint using the [object storage demo](/docs/conf/minio/). Check directory ownership and available space.

```bash
./minio.yml -l minio
```

Choose a Silo topology for capacity and fault tolerance. `ha/trio` provides a compact three-node, single-drive-per-node EC:1 pool; `ha/simu` provides a separate four-node, four-drive-per-node (`4N/16D`) pool. Verify fault tolerance against the selected erasure coding, failure domains, and available drives.

## Deploy Docker Module

To run container applications on the `infra` group, set [`docker_enabled: true`](/docs/docker/param/#docker_enabled) under that group’s `vars`. The default is `false`, which skips Docker installation.

```bash
./docker.yml -l infra
```

Follow the [pgAdmin instructions](/docs/app/pgadmin/) to configure sign-in details under `apps.pgadmin`. Verify the mounted files and port, then deploy to the same node group.

```bash
./app.yml -l infra -e app=pgadmin
```

You can also deploy [Supabase](/docs/app/supabase/) with Pigsty.
Supabase uses an external HA PostgreSQL cluster for its database and containers for its stateless components.
