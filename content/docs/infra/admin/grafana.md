---
title: "Grafana High Availability: Using PostgreSQL Backend"
linkTitle: Grafana HA
weight: 4000
description: Use PostgreSQL instead of SQLite as Grafana's remote storage backend for better performance and availability.
icon: fa-solid fa-microscope
module: [INFRA]
categories: [Task]
---


You can use PostgreSQL as Grafana's backend database.

This tutorial explains the Pigsty deployment system through these tasks:

* How to [create a new database cluster](#create-database-cluster)
* How to [create new business users](#create-grafana-business-user) in an existing cluster
* How to [create new business databases](#create-grafana-business-database) in an existing cluster
* How to [access databases](#use-grafana-business-database) created by Pigsty
* How to [manage Grafana dashboards](#manage-grafana-dashboards)
* How to manage [PostgreSQL datasources](#manage-postgres-datasources) in Grafana
* How to [upgrade Grafana database](#one-step-grafana-upgrade) in one step



--------

## TL;DR

```bash
vi pigsty.yml # Uncomment DB/User definitions: dbuser_grafana  grafana
bin/pgsql-user  pg-meta  dbuser_grafana
bin/pgsql-db    pg-meta  grafana

psql postgres://dbuser_grafana:DBUser.Grafana@pg-meta:5436/grafana -c \
  'CREATE TABLE t(); DROP TABLE t;' # Verify connection string works

vi /etc/grafana/grafana.ini # Modify [database] type url
systemctl restart grafana-server
```




--------

## Create Database Cluster

You can define a `grafana` database on `pg-meta`. You can also create a dedicated `pg-grafana` cluster on new nodes.

### Define Cluster

To create a new dedicated cluster `pg-grafana` on machines `10.10.10.11` and `10.10.10.12`, use this config:

```yaml
pg-grafana:
  hosts:
    10.10.10.11: {pg_seq: 1, pg_role: primary}
    10.10.10.12: {pg_seq: 2, pg_role: replica}
  vars:
    pg_cluster: pg-grafana
    pg_databases:
      - name: grafana
        owner: dbuser_grafana
        revokeconn: true
        comment: grafana primary database
    pg_users:
      - name: dbuser_grafana
        password: DBUser.Grafana
        pgbouncer: true
        roles: [dbrole_admin]
        comment: admin user for grafana database
```

### Create Cluster

Use this command to create the `pg-grafana` cluster: [`pgsql.yml`](/docs/pgsql/playbook#pgsqlyml).

```bash
./pgsql.yml -l pg-grafana    # Initialize pg-grafana cluster
```

This command is the Ansible Playbook [`pgsql.yml`](/docs/pgsql/playbook#pgsqlyml) for creating database clusters.

Cluster initialization automatically creates the users and databases in [`pg_users`](/docs/pgsql/param#pg_users) and [`pg_databases`](/docs/pgsql/param#pg_databases). After cluster creation, any of these connection strings provides [database access](/docs/concept/sec/ac) without DNS:

```bash
postgres://dbuser_grafana:DBUser.Grafana@10.10.10.11:5432/grafana # Direct primary connection
postgres://dbuser_grafana:DBUser.Grafana@10.10.10.11:5436/grafana # Direct default service
postgres://dbuser_grafana:DBUser.Grafana@10.10.10.11:5433/grafana # Primary read-write service

postgres://dbuser_grafana:DBUser.Grafana@10.10.10.12:5432/grafana # Direct replica connection
postgres://dbuser_grafana:DBUser.Grafana@10.10.10.12:5436/grafana # Direct default service
postgres://dbuser_grafana:DBUser.Grafana@10.10.10.12:5433/grafana # Primary read-write service
```

Pigsty defaults to a **single meta node**. The following steps use its existing `pg-meta` cluster for the Grafana user and database. They do not use the `pg-grafana` cluster created above.



--------

## Create Grafana Business User

Create the user before the database. A database with an `owner` depends on that user.

### Define User

To create user `dbuser_grafana` on the `pg-meta` cluster, first add this user definition to `pg-meta`'s [cluster definition](#define-cluster):

Location: `all.children.pg-meta.vars.pg_users`

```yaml
- name: dbuser_grafana
  password: DBUser.Grafana
  comment: admin user for grafana database
  pgbouncer: true
  roles: [ dbrole_admin ]
```

> If you define a different password here, replace the corresponding parameter in subsequent steps

### Create User

Use this command to create the `dbuser_grafana` user (either works):

```bash
bin/pgsql-user pg-meta dbuser_grafana # Create `dbuser_grafana` user on pg-meta cluster
```

This actually calls the Ansible Playbook [`pgsql-user.yml`](/docs/pgsql/playbook#pgsql-useryml) to create the user:

```bash
./pgsql-user.yml -l pg-meta -e pg_user=dbuser_grafana  # Ansible
```

The `dbrole_admin` role has permission to execute DDL changes in the database, which is exactly what Grafana needs.




--------

## Create Grafana Business Database

### Define Database

Creating a business database follows the same pattern as users. First add the new database `grafana` [definition](#define-cluster) to `pg-meta`'s cluster definition.

Location: `all.children.pg-meta.vars.pg_databases`

```yaml
- { name: grafana, owner: dbuser_grafana, revokeconn: true }
```

### Create Database

Use this command to create the `grafana` database (either works):

```bash
bin/pgsql-db pg-meta grafana # Create `grafana` database on `pg-meta` cluster
```

This actually calls the Ansible Playbook [`pgsql-db.yml`](/docs/pgsql/playbook#pgsql-dbyml) to create the database:

```bash
./pgsql-db.yml -l pg-meta -e pg_database=grafana # Actual Ansible playbook executed
```




--------

## Use Grafana Business Database

### Verify Connection String Reachability

You can access the database using different [services](/docs/concept/ha/svc) or [access](/docs/concept/sec/ac) methods, for example:

```bash
postgres://dbuser_grafana:DBUser.Grafana@pg-meta:5432/grafana # Direct connection
postgres://dbuser_grafana:DBUser.Grafana@pg-meta:5436/grafana # Default service
postgres://dbuser_grafana:DBUser.Grafana@pg-meta:5433/grafana # Primary service
```

Here, we'll use the [Default service](/docs/pgsql/service#default-service) that directly accesses the primary through load balancer.

First verify the connection string is reachable and has DDL execution permissions:

```bash
psql postgres://dbuser_grafana:DBUser.Grafana@pg-meta:5436/grafana -c \
  'CREATE TABLE t(); DROP TABLE t;'
```

### Directly Modify Grafana Config

To make Grafana use a Postgres datasource, edit `/etc/grafana/grafana.ini` and modify the config:

```ini
[database]
;type = sqlite3
;host = 127.0.0.1:3306
;name = grafana
;user = root
# If the password contains # or ; you have to wrap it with triple quotes. Ex """#password;"""
;password =
;url =
```

Change the default config to:

```ini
[database]
type = postgres
url = postgres://dbuser_grafana:DBUser.Grafana@pg-meta:5436/grafana
```

Then restart Grafana:

```bash
systemctl restart grafana-server
```

Activity in the new [`grafana`](http://i.pigsty/ui/d/pgsql-database/pgsql-database?var-cls=pg-meta&var-ins=pg-meta-1&var-datname=grafana) database indicates that Grafana now uses PostgreSQL as its main backend.

The original Grafana dashboards and datasources are absent from this new backend. Import the [dashboards](#manage-grafana-dashboards) and [Postgres datasources](#manage-postgres-datasources) again.




--------

## Manage Grafana Dashboards

As admin user, navigate to the `files/grafana` directory under the Pigsty directory and run `grafana.py init` to reload Pigsty dashboards.

```bash
cd ~/pigsty/files/grafana
./grafana.py init    # Initialize Grafana dashboards using Dashboards in current directory
```

Execution result:

```bash
vagrant@meta:~/pigsty/files/grafana
$ ./grafana.py init
Grafana API: admin:****** @ http://10.10.10.10:3000/ui
init dashboard : pigsty.json
init folder infra
init dashboard: infra / infra-overview.json
init dashboard: infra / nginx-instance.json
init dashboard: infra / grafana-instance.json
init dashboard: infra / vmetrics-instance.json
init dashboard: infra / vlogs-instance.json
...
init folder node
init dashboard: node / node-overview.json
init dashboard: node / node-cluster.json
init dashboard: node / node-instance.json
...
init folder pgsql
init dashboard: pgsql / pgsql-overview.json
init dashboard: pgsql / pgsql-cluster.json
init dashboard: pgsql / pgsql-instance.json
init dashboard: pgsql / pgsql-database.json
init dashboard: pgsql / pgcat-instance.json
init dashboard: pgsql / pgcat-database.json
init dashboard: pgsql / pgcat-table.json
...
```

The script imports dashboards through the Grafana API. You can set the connection variables and optionally override the documentation version with `PIGSTY_VERSION`. On an INFRA node the default comes from `/infra/dashboards/.pigsty-version`.

```bash
export GRAFANA_ENDPOINT=http://10.10.10.10:3000/ui
export GRAFANA_USERNAME=admin
export GRAFANA_PASSWORD=pigsty
# export PIGSTY_VERSION=v4.7.0
```

Use `grafana.py clean` to delete target dashboards. Use `grafana.py load` to load all dashboards from the current directory. When Pigsty dashboards change, use these two commands to upgrade all dashboards. Render a standalone JSON file for Grafana import with `./grafana.py render pigsty.json > /tmp/pigsty-home.json`. This also works with `pgsql/pgsql-pitr.json`.

## Manage Postgres Datasources

Pigsty registers PostgreSQL datasources in Grafana when [`pgsql.yml`](/docs/pgsql/playbook#pgsqlyml) creates a cluster or [`pgsql-db.yml`](/docs/pgsql/playbook#pgsql-dbyml) creates a business database. You can directly access target database instances through Grafana using the default monitoring user. Most `pgcat` application features depend on this.

To register Postgres databases, use the `add_ds` task (or the broader `pg_register`) in [`pgsql.yml`](/docs/pgsql/playbook#pgsqlyml):

```bash
./pgsql.yml -t add_ds             # Re-register all Postgres datasources in current environment
./pgsql.yml -t add_ds -l pg-test  # Re-register all databases in pg-test cluster
```





--------

## One-Step Grafana Upgrade

Change the Pigsty configuration to switch the Grafana backend database in one step. Edit the [`grafana_pgurl`](/docs/infra/param#grafana_pgurl) parameter in `pigsty.yml`:

```yaml
grafana_pgurl: postgres://dbuser_grafana:DBUser.Grafana@pg-meta:5436/grafana
```

Then re-run the `grafana` and `add_ds` tasks from [`infra.yml`](/docs/infra/playbook#infrayml) and re-register PostgreSQL datasources to complete the switch:

```bash
./infra.yml -t grafana,add_ds     # Reconfigure Grafana, import dashboards, and register Victoria datasources
./pgsql.yml -t add_ds             # Re-register all PostgreSQL database datasources
```
