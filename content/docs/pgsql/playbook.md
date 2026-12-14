---
title: Playbook
weight: 2010
description: How to manage PostgreSQL clusters with Ansible playbooks
icon: fa-solid fa-scroll
module: [PGSQL]
categories: [Task]
---


> Pigsty provides playbooks for cluster provisioning, scaling, user and database management, monitoring, backup, recovery, and migration.

| Playbook                                     | Function                                                      |
|----------------------------------------------|---------------------------------------------------------------|
| [`pgsql.yml`](#pgsqlyml)                     | Initialize PostgreSQL cluster or add new replicas             |
| [`pgsql-rm.yml`](#pgsql-rmyml)               | Remove PostgreSQL cluster or specific instances               |
| [`pgsql-user.yml`](#pgsql-useryml)           | Add new business user to existing PostgreSQL cluster          |
| [`pgsql-db.yml`](#pgsql-dbyml)               | Add new business database to existing PostgreSQL cluster      |
| [`pgsql-monitor.yml`](#pgsql-monitoryml)     | Monitor remote PostgreSQL instances                           |
| [`pgsql-migration.yml`](#pgsql-migrationyml) | Generate migration manual and scripts for existing PostgreSQL |
| [`pgsql-pitr.yml`](#pgsql-pitryml)           | Perform Point-In-Time Recovery (PITR)                         |
| [`pgsql-tde.yml`](#pgsql-tdeyml) | Configure OpenBao-backed table encryption on single-node Mimus or Percona |


----------------

## Safeguard

Use [`PGSQL`](/docs/pgsql) playbooks **with care**.
Incorrect use of [`pgsql.yml`](#pgsqlyml) or [`pgsql-rm.yml`](#pgsql-rmyml) can accidentally delete databases.

* Always use `-l` to limit execution scope. Verify that the tasks and targets are correct.
* Limit execution to one cluster when possible. Running `pgsql.yml` without parameters in production is a high-risk operation. Review it carefully.
* Before removal, inspect `pig pg list <cluster>` and `pig pb info`. Verify a recent backup and have the operator enter the exact target.

The PGSQL module uses [`pg_safeguard`](/docs/pgsql/param#pg_safeguard) to prevent accidental deletion.
When `pg_safeguard` is `true`, [`pgsql-rm.yml`](#pgsql-rmyml) stops immediately to protect the cluster.

> [!WARNING] Removal has no interactive confirmation
> `pgsql-rm.yml` operates on inventory hosts with `pg_cluster` defined. Omitting `-l` includes all such hosts. By default `pg_safeguard=false` and removal of data, backups and packages is enabled. Verify the inventory, member roles and an independently restorable backup.

In addition to `pg_safeguard`, [`pgsql-rm.yml`](#pgsql-rmyml) provides finer-grained control parameters:

| Parameter                                        | Default | Description                                                           |
|--------------------------------------------------|---------|-----------------------------------------------------------------------|
| [`pg_safeguard`](/docs/pgsql/param#pg_safeguard) | `false` | Safeguard switch; when `true`, playbook aborts                        |
| `pg_rm_data`                                     | `true`  | Whether to remove PostgreSQL data directory                           |
| [`pg_rm_backup`](/docs/pgsql/param#pg_rm_backup) | `true` | The inventory primary attempts to stop pgBackRest and delete the stanza. Each target removes backup configuration and, for `local`, its local backup directory. |
| `pg_rm_pkg`                                      | `true`  | Whether to uninstall PostgreSQL packages                              |

The three removal switches are independent. Setting only `pg_rm_data=false` leaves backup and package removal enabled. Setting only `pg_rm_backup=false` leaves database removal enabled. To preserve backups, also check that the repository is outside any datadir being removed.


----------------

## `pgsql.yml`

Use [`pgsql.yml`](https://github.com/pgsty/pigsty/blob/main/pgsql.yml) to initialize PostgreSQL clusters or add replicas.

Here's a demo of initializing a PostgreSQL cluster in the sandbox environment:

[![asciicast](https://asciinema.org/a/566417.svg)](https://asciinema.org/a/566417)


**Basic Usage**

```bash
./pgsql.yml -l pg-meta            # Initialize cluster pg-meta
./pgsql.yml -l 10.10.10.13        # Initialize/add instance 10.10.10.13
./pgsql.yml -l pg-test -t pg_service  # Refresh services for cluster pg-test
./pgsql.yml -l pg-test -t pg_hba,pg_reload,pgbouncer_hba,pgbouncer_reload  # Reload HBA rules
```

**Wrapper Scripts**

Pigsty provides wrapper scripts for common operations:

```bash
bin/pgsql-add pg-meta             # Initialize pgsql cluster pg-meta
bin/pgsql-add 10.10.10.10         # Initialize pgsql instance 10.10.10.10
bin/pgsql-add pg-test 10.10.10.13 # Add 10.10.10.13 to cluster pg-test (auto refresh services)
bin/pgsql-svc pg-test             # Refresh haproxy services for pg-test (use after membership changes)
bin/pgsql-hba pg-test             # Reload pg/pgb HBA rules for pg-test
```


**Subtasks**

This playbook contains the following subtasks:

```yaml
# pg_install              : install postgres packages & extensions
#   - pg_dbsu             : setup postgres superuser
#     - pg_dbsu_create    : create dbsu user
#     - pg_dbsu_sudo      : configure dbsu sudo privileges
#     - pg_ssh            : exchange dbsu SSH public keys
#   - pg_pkg              : install postgres packages
#     - pg_pre            : pre-installation tasks
#     - pg_ext            : install postgres extension packages
#     - pg_post           : post-installation tasks
#   - pg_link             : link pgsql version bin to /usr/pgsql
#   - pg_path             : add pgsql bin to system path
#   - pg_dir              : create postgres directories and setup FHS
#   - pg_bin              : sync /pg/bin scripts
#   - pg_alias            : configure pgsql/psql aliases
#   - pg_dummy            : create dummy placeholder file
#
# pg_bootstrap            : bootstrap postgres cluster
#   - pg_config           : generate postgres config
#     - pg_conf           : generate patroni config
#       - pg_etcd         : create etcd user & role on primary
#     - pg_key            : generate server secret key (pg-getkey)
#   - pg_cert             : issue certificates for postgres
#     - pg_cert_private   : check pg private key existence
#     - pg_cert_issue     : sign pg server certificate
#     - pg_cert_copy      : copy key & certs to pg node
#   - pg_launch           : launch patroni primary & replicas
#     - pg_watchdog       : grant watchdog permission to postgres
#     - pg_primary        : launch patroni/postgres primary
#       - pg_restart      : restart via patroni after bootstrap (also usable alone)
#     - pg_init           : init pg cluster with roles/templates
#       - pg_init_exec    : execute pg-init script
#     - pg_pass           : write .pgpass file to pg home
#     - pg_replica        : launch patroni/postgres replicas
#     - pg_file           : copy pg_files (e.g. license/key) into PGDATA
#     - pg_hba            : generate pg HBA rules
#     - pg_param          : write pg_parameters to postgresql.auto.conf
#     - pg_reload         : reload PostgreSQL configuration (when pg_reload=true)
#     - patroni_reload    : reload patroni config (when pg_reload=true)
#     - pg_patroni        : pause or remove patroni if necessary
#
# pg_provision            : provision postgres business users & databases
#   - pg_user             : provision postgres business users
#     - pg_user_validate  : validate user definitions
#     - pg_user_drop      : drop absent users
#     - pg_user_config    : render create user SQL
#     - pg_user_create    : create user on postgres
#   - pg_db               : provision postgres business databases
#     - pg_db_drop        : drop database on postgres (state=absent/recreate)
#     - pg_db_config      : render create database SQL
#     - pg_db_create      : create database on postgres
#     - pg_db_baseline    : apply baseline schema SQL
#
# pg_backup               : init postgres PITR backup
#   - pgbackrest          : setup pgbackrest for backup
#     - pgbackrest_dir    : create /etc/pgbackrest directory
#     - pgbackrest_config : generate pgbackrest config
#     - pgbackrest_init   : init pgbackrest repo
#     - pgbackrest_backup : make initial backup after bootstrap
#
# pg_crontab              : configure postgres dbsu crontab
#
# pg_access               : init postgres service access layer
#   - pgbouncer           : deploy pgbouncer connection pooler
#     - pgbouncer_dir     : create pgbouncer directories
#     - pgbouncer_config  : generate pgbouncer config
#       - pgbouncer_hba   : generate pgbouncer HBA config
#       - pgbouncer_user  : generate pgbouncer userlist
#     - pgbouncer_launch  : launch pgbouncer service
#       - pgbouncer_restart : restart pgbouncer service (part of every launch)
#     - pgbouncer_reload  : reload pgbouncer config
#   - pg_vip              : bind VIP to primary with vip-manager
#     - pg_vip_config     : generate vip-manager config
#     - pg_vip_launch     : launch vip-manager to bind VIP
#   - pg_dns              : register DNS name to infra dnsmasq
#     - pg_dns_ins        : register pg instance name
#     - pg_dns_cls        : register pg cluster name
#   - pg_service          : expose pgsql service with haproxy
#     - pg_service_config : generate local haproxy config for pg services
#     - pg_service_reload : expose postgres services with haproxy
#
# pg_done                 : print connection details or a retry command on stanza or initial backup failure
#
# monitor                 : setup pgsql monitoring and register to infra
#   - pg_exporter         : configure and launch pg_exporter
#   - pgbouncer_exporter  : configure and launch pgbouncer_exporter
#   - pgbackrest_exporter : configure and launch pgbackrest_exporter
#   - pg_register         : register pgsql to monitoring/logging/datasource
#     - add_metrics       : register pg as VictoriaMetrics monitoring target
#     - add_logs          : register pg as Vector log source
#     - add_ds            : register pg database as Grafana datasource
```

**Related Administration Tasks**

- [Create Cluster](/docs/pgsql/admin/cluster/#create-cluster)
- [Add Instance](/docs/pgsql/admin/cluster/#expand-cluster)
- [Reload Service](/docs/pgsql/admin/cluster/#reload-service)
- [Reload HBA](/docs/pgsql/admin/cluster/#reload-hba)

**Notes**

* Before you run this playbook on one replica, verify that the **cluster primary is initialized**.
* After adding replicas, [reload services](/docs/pgsql/admin/cluster/#reload-service) on the existing members. The `bin/pgsql-add` wrapper runs `-t pg_service` on those members automatically. Run `./pgsql.yml -l <cls> -t pg_ssh` to exchange DBSU SSH keys across all cluster members if needed. The default HBA rules already cover new members in address ranges such as `intra`. If a custom rule uses `addr: cluster`, [reload HBA](/docs/pgsql/admin/cluster/#reload-hba) to include the new addresses.

During cluster expansion, the Ansible playbook may time out while Patroni creates a replica.
* The `wait for postgres/patroni replica` task typically runs for a long time before it stops.
* Replica creation continues in the background. For creation that takes more than a day, see the replica creation failure entry in [FAQ](/docs/pgsql/faq).



----------------

## `pgsql-rm.yml`

Use [`pgsql-rm.yml`](https://github.com/pgsty/pigsty/blob/main/pgsql-rm.yml) to remove PostgreSQL clusters or specific instances.

Here's a demo of removing a PostgreSQL cluster in the sandbox environment:

[![asciicast](https://asciinema.org/a/566418.svg)](https://asciinema.org/a/566418)


**Preview removal scope**

This example targets `pg-test`. To remove one instance, replace the group name in both commands with its verified address.

```bash
./pgsql-rm.yml -l pg-test --list-hosts
./pgsql-rm.yml -l pg-test --check
```

**Choose what to retain**

Preview with these switches to retain data, pgBackRest backups and packages. `--check` skips some external commands and cannot establish whether service stops, DCS cleanup or repository deletion will succeed.

```bash
./pgsql-rm.yml -l pg-test --check \
  -e pg_rm_data=false -e pg_rm_backup=false -e pg_rm_pkg=false
```

After verifying the targets and retention policy, remove `--check` from the chosen preview command to execute it. Clusters protected by `pg_safeguard` also require an explicit override. Retaining all three items still stops services, unregisters monitoring and removes related configuration and metadata.

**Wrapper Scripts**

```bash
bin/pgsql-rm pg-meta               # Remove pgsql cluster pg-meta
bin/pgsql-rm pg-test 10.10.10.13   # Remove instance 10.10.10.13 from cluster pg-test
```

**Subtasks**

This playbook contains the following subtasks:

```yaml
# pg-id (always)           : validate removal identity
# pg_safeguard (always)    : abort if pg_safeguard is enabled
#
# pg_monitor               : remove registration from monitoring system
#   - pg_deregister        : remove pg monitoring targets from infra
#     - rm_metrics         : remove targets from the VictoriaMetrics target directory
#     - rm_ds              : remove datasource from grafana
#   - pg_exporter          : remove pg_exporter
#   - pgbouncer_exporter   : remove pgbouncer_exporter
#   - pgbackrest_exporter  : remove pgbackrest_exporter
#
# pg_access                : remove pg service access layer
#   - dns / rm_dns         : remove pg DNS records
#   - vip                  : remove vip-manager
#   - pg_service / haproxy : remove pg service from haproxy
#   - pgbouncer            : remove pgbouncer connection middleware
#
# pg_crontab               : remove postgres dbsu crontab
#
# pg_bootstrap             : remove postgres instances
#   - postgres / patroni   : stop Patroni and PostgreSQL
#     - pg_replica         : remove all replicas
#     - pg_primary         : remove primary
#     - pg_meta            : remove metadata from etcd
#
# pg_backup                : remove backup repo (disable with pg_rm_backup=false)
#   - pgbackrest           : delete pgBackRest stanza (primary only) and local backup dir/config
# pg_data                  : remove postgres data (disable with pg_rm_data=false)
# pg_pkg                   : uninstall pg packages (enabled by default; disable with pg_rm_pkg=false)
#   - pg_ext               : uninstall postgres extensions alone
#
# rm_logs                  : remove log targets from vector (also tagged pg_monitor / pg_deregister)
```

**Related Administration Tasks**

- [Remove Instance](/docs/pgsql/admin/cluster/#shrink-cluster)
- [Remove Cluster](/docs/pgsql/admin/cluster/#remove-cluster)

**Notes**

* **Do not remove a primary while replicas remain.** The remaining replicas will trigger automatic failover. Remove all replicas before the primary. Whole-cluster removal already handles this order.
* **Refresh services after instance removal.** A removed replica remains in the load balancer configuration, but failed health checks prevent it from affecting services. [Reload services](/docs/pgsql/admin/cluster/#reload-service) at an appropriate time to keep the production environment consistent with the inventory.



----------------

## `pgsql-user.yml`

Use [`pgsql-user.yml`](https://github.com/pgsty/pigsty/blob/main/pgsql-user.yml) to add business users to an existing PostgreSQL cluster.

**Basic Usage**

```bash
./pgsql-user.yml -l pg-meta -e username=dbuser_meta
```

**Wrapper Scripts**

```bash
bin/pgsql-user pg-meta dbuser_meta  # Create user dbuser_meta on cluster pg-meta
```

**Workflow**

1. Define user in the config inventory: `all.children.<pg_cluster>.vars.pg_users[i]`
2. Execute playbook specifying cluster and username: `pgsql-user.yml -l <pg_cluster> -e username=<name>`

The playbook will:
1. Generate user creation SQL at `/pg/tmp/pg-user-{{ user.name }}.sql`
2. Execute user creation/update SQL on the cluster primary
3. If `pgbouncer_enabled: true` and the user defines `pgbouncer: true`, update `/etc/pgbouncer/userlist.txt` and `useropts.txt`
4. Reload pgbouncer to apply configuration

**User Definition Example**

```yaml
pg_users:
  - name: dbuser_meta               # Required, username is the only mandatory field
    password: DBUser.Meta           # Optional, can be scram-sha-256 hash or plaintext
    login: true                     # Optional, can login, default: true
    superuser: false                # Optional, is superuser, default: false
    createdb: false                 # Optional, can create database, default: false
    createrole: false               # Optional, can create role, default: false
    inherit: true                   # Optional, inherit privileges, default: true
    replication: false              # Optional, can replicate, default: false
    bypassrls: false                # Optional, bypass RLS, default: false
    pgbouncer: true                 # Optional, add to pgbouncer userlist, default: false
    connlimit: -1                   # Optional, connection limit, -1 means unlimited
    expire_in: 3650                 # Optional, expire in N days (overrides expire_at)
    expire_at: '2030-12-31'         # Optional, specify expiration date
    comment: pigsty admin user      # Optional, user comment
    roles: [dbrole_admin]           # Optional, roles to grant
    parameters: {}                  # Optional, role-level parameters
    pool_mode: transaction          # Optional, pgbouncer user-level pool mode
    pool_connlimit: 100             # Optional, user-level max connections; omitted values inherit global default 100
```

For details, see: [Admin SOP: Create User](/docs/pgsql/admin/user/#create-user)


----------------

## `pgsql-db.yml`

Before updating a database, check `state` and [`baseline`](/docs/pgsql/config/db/#baseline). Each run of `cmdb.sql` drops and recreates `pigsty` and `pglog`. Define `appdb` in `pg_databases`, then use either command below.

Use [`pgsql-db.yml`](https://github.com/pgsty/pigsty/blob/main/pgsql-db.yml) to add business databases to an existing PostgreSQL cluster.

**Basic Usage**

```bash
./pgsql-db.yml -i pigsty.yml -l pg-meta -e dbname=appdb
```

**Wrapper Scripts**

```bash
bin/pgsql-db pg-meta appdb
```

**Workflow**

1. Define database in the config inventory: `all.children.<pg_cluster>.vars.pg_databases[i]`
2. Execute playbook specifying cluster and database name: `pgsql-db.yml -l <pg_cluster> -e dbname=<name>`

When creating or updating a database, the playbook runs these steps.

1. Generate `/pg/tmp/pg-db-{{ database.name }}.sql` on the primary.
2. Apply the creation or update SQL, then run the `baseline` file if defined.
3. Register the Grafana data source on INFRA nodes by default. Set `register_datasource: false` to skip registration.
4. When PgBouncer is enabled and the database participates in the pool, update `/etc/pgbouncer/database.txt` and reload PgBouncer.

**Database Definition Example**

```yaml
pg_databases:
  - name: appdb                     # Required, database name is the only mandatory field
    pgbouncer: true                 # Optional, add to pgbouncer, default: true
    schemas: [app]                  # Optional, additional schemas to create
    extensions:                     # Optional, extensions to install
      - { name: postgis, schema: public }
      - { name: timescaledb }
    comment: application database   # Optional, database comment
    owner: postgres                 # Optional, database owner
    template: template1             # Optional, template database
    encoding: UTF8                  # Optional, character encoding
    locale: C                       # Optional, locale setting
    tablespace: pg_default          # Optional, default tablespace
    allowconn: true                 # Optional, allow connections
    revokeconn: false               # Optional, revoke public connect privilege
    register_datasource: true       # Optional, register as Grafana datasource
    connlimit: -1                   # Optional, connection limit
    pool_auth_user: dbuser_meta     # Optional, auth query user (with pgbouncer_auth_query)
    pool_mode: transaction          # Optional, pgbouncer pool mode
    pool_size: 50                   # Optional, pgbouncer default pool size
    pool_reserve: 30                # Optional, pgbouncer reserve pool size
    pool_size_min: 0                # Optional, pgbouncer minimum pool size
    pool_connlimit: 100             # Optional, pgbouncer max database connections
```

For details, see: [Admin SOP: Create Database](/docs/pgsql/admin/db/#create-database)


----------------

## `pgsql-monitor.yml`

Use [`pgsql-monitor.yml`](https://github.com/pgsty/pigsty/blob/main/pgsql-monitor.yml) to add remote PostgreSQL instances to Pigsty monitoring.

**Basic Usage**

```bash
./pgsql-monitor.yml -e clsname=pg-foo  # Monitor remote cluster pg-foo
```

**Wrapper Scripts**

```bash
bin/pgmon-add pg-foo              # Monitor a remote pgsql cluster pg-foo
bin/pgmon-add pg-foo pg-bar       # Monitor multiple clusters simultaneously
```

**Configuration**

First, define `pg_exporters` in the `infra` group variables:

```yaml
infra:
  hosts:
    10.10.10.10:
      pg_exporters:  # List all remote instances, assign unique unused local ports
        20001: { pg_cluster: pg-foo, pg_seq: 1, pg_host: 10.10.10.10 }
        20002: { pg_cluster: pg-foo, pg_seq: 2, pg_host: 10.10.10.11 }
```

**Architecture Diagram**

```text
     ------ infra ------
     |                 |
     | victoria-metrics|            v---- pg-foo-1 ----v
     |       ^         |  metrics   |         ^        |
     |   pg_exporter <-|------------|----  postgres    |
     |   (port: 20001) |            | 10.10.10.10:5432 |
     |       ^         |            ^------------------^
     |       ^         |                      ^
     |       ^         |            v---- pg-foo-2 ----v
     |       ^         |  metrics   |         ^        |
     |   pg_exporter <-|------------|----  postgres    |
     |   (port: 20002) |            | 10.10.10.11:5433 |
     -------------------            ^------------------^
```

**Configurable Parameters**

```yaml
pg_exporter_config: pg_exporter.yml    # pg_exporter config file name
pg_exporter_cache_ttls: '1,10,60,300'  # pg_exporter collector TTL stages
pg_exporter_port: 9630                 # pg_exporter listen port
pg_exporter_params: 'sslmode=disable'  # DSN extra URL parameters
pg_exporter_url: ''                    # Directly override auto-generated DSN
pg_exporter_auto_discovery: true       # Enable auto database discovery
pg_exporter_exclude_database: 'template0,template1,postgres'  # Databases to exclude
pg_exporter_include_database: ''       # Databases to include only
pg_exporter_connect_timeout: 200       # Connection timeout (milliseconds)
pg_monitor_username: dbuser_monitor    # Monitor username
pg_monitor_password: DBUser.Monitor    # Monitor password
```

Remote `pg_exporter_<cls>-<seq>.service` instances on Infra nodes run as `prometheus:prometheus`, without requiring a `postgres` user there. Credentials are stored in `/etc/default/pg_exporter_<cls>-<seq>` (`0600`); collector configuration is rendered to `/etc/pg_exporter/pg_exporter_<cls>-<seq>.yml`, owned by `prometheus:infra` with mode `0644`.

**Remote Database Setup**

Create the monitoring user in the exporter’s main database (usually `postgres`). Replace the example password with the one in your inventory. This example assumes `pg_stat_statements` is preloaded. If the extension is already installed in another schema, use that schema in `GRANT USAGE` and `search_path`.

```sql
CREATE USER dbuser_monitor;
COMMENT ON ROLE dbuser_monitor IS 'system monitor user';
ALTER USER dbuser_monitor PASSWORD 'DBUser.Monitor';
GRANT pg_monitor TO dbuser_monitor;
CREATE SCHEMA IF NOT EXISTS monitor;
CREATE EXTENSION IF NOT EXISTS "pg_stat_statements" WITH SCHEMA "monitor";
GRANT USAGE ON SCHEMA monitor TO dbuser_monitor;
ALTER ROLE dbuser_monitor SET search_path = monitor, public;
```

For a dedicated monitoring login, set `pg_stat_statements.track` to `none` if your provider permits it. See [Monitor User](/docs/pgsql/monitor/#monitor-user).

**Limitations**

* Only postgres metrics available
* node, pgbouncer, patroni, haproxy metrics not available

For details, see: [Admin SOP: Monitor RDS](/docs/pgsql/monitor#monitor-rds)


----------------

## `pgsql-migration.yml`

[`pgsql-migration.yml`](https://github.com/pgsty/pigsty/blob/main/pgsql-migration.yml) generates migration manuals and scripts for existing PostgreSQL clusters.
They use logical replication for migration without downtime.

**Basic Usage**

```bash
./pgsql-migration.yml -e@files/migration/pg-meta.yml
```

**Workflow**

1. Define a migration task file, such as `files/migration/pg-meta.yml`.
2. Run the playbook to generate the migration manual and scripts.
3. Follow the manual and run the scripts in order.

**Migration Task Definition Example**

```yaml
# files/migration/pg-meta.yml
context_dir: ~/migration           # Migration manual and scripts output directory
src_cls: pg-meta                   # Source cluster name (required)
src_db: meta                       # Source database name (required)
src_ip: 10.10.10.10                # Source cluster primary IP (required)
dst_cls: pg-test                   # Target cluster name (required)
dst_db: test                       # Target database name (required)
dst_ip: 10.10.10.11                # Target cluster primary IP (required)

# Optional parameters
pg_dbsu: postgres
pg_replication_username: replicator
pg_replication_password: DBUser.Replicator
pg_admin_username: dbuser_dba
pg_admin_password: DBUser.DBA
pg_monitor_username: dbuser_monitor
pg_monitor_password: DBUser.Monitor
```

For details, see: [Admin SOP: Migrate Cluster](/docs/pgsql/migration/)


----------------

## `pgsql-tde.yml`

On a fresh single-node `fork/mimus` or `fork/pgtde` installation, deploy PostgreSQL with `deploy.yml`, verify the initial backup and save the pgBackRest repository passphrase separately. To use OpenBao for key management, run these commands on the admin node in order.

```bash
./vault.yml -i pigsty.yml -l vault
./pgsql-tde.yml -i pigsty.yml -l pg-meta --check
./pgsql-tde.yml -i pigsty.yml -l pg-meta
```

The check requires a running database, inventory and local files. After applying the playbook, reconnect application sessions and recycle pooled connections. New tables created by the configured login in the target database default to `tde_heap`. Migrate existing heap tables separately. Use a separate installation for the local file provider example.

`pgbackrest_tde_wal` controls archive and restore helpers. To encrypt WAL, configure `pg_tde.wal_encrypt`, apply `pg_param`, restart, verify encryption and take a new full backup. If the first write must be protected, keep application traffic off until verification succeeds. See the [full procedure](/docs/pgsql/admin/tde/).

--------

## `pgsql-pitr.yml`

The [`pgsql-pitr.yml`](https://github.com/pgsty/pigsty/blob/main/pgsql-pitr.yml) playbook performs PostgreSQL Point-In-Time Recovery (PITR).

Select every member of the destination cluster with `-l`. Provide `pg_pitr` in the inventory or with `-e @pitr.yml`. This plan pauses at the requested time for a data check.

```yaml
pg_pitr:
  time: "2025-07-13 10:00:00+00"
  action: pause
  replica: preserve
```

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml --list-hosts
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml --check
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t down
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t pitr
# Inspect the recovery log and application rows on the destination primary
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t up
```

| Stage | Work |
|:---|:---|
| `down` | Pause HA and stop Patroni and PostgreSQL on every member |
| `pitr` | Restore the primary by checksum and verify an explicit target. Replicas with `replica: delta` can start restoring in parallel |
| `up` | Finish at the verified position, clear old etcd metadata, start the Patroni leader, rebuild replicas, and verify streaming on the new timeline |
{.full-width}

Omitting `-t` runs all three stages in sequence. Choose at most one of `time`, `lsn`, `xid`, and `name`. Use `type: immediate` for the selected backup’s first consistent point, or `pg_pitr: {}` for the end of continuously readable WAL.

Replicas keep their old data until `up` by default. With archiving enabled and a compatible destination chain, all replicas restoring from the repository share one incremental backup on the new timeline. Set `replica: basebackup` to stream from the new primary. See [Restore Operations](/docs/pgsql/backup/restore/) and the [Manual PITR Drill](/docs/pgsql/tutorial/pitr/).
