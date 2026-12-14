---
title: Use CMDB as Config Inventory
linkTitle: CMDB
weight: 216
description: Store and query the Pigsty inventory in PostgreSQL, check variable precedence, and switch between YAML and a dynamic CMDB inventory.
icon: fa-solid fa-database
module: [PIGSTY]
categories: [Concept]
---

## Overview

Pigsty reads its [inventory](/docs/concept/iac/inventory/) from `pigsty.yml` by default. Store it in the PostgreSQL `pigsty` schema to query configuration with SQL, grant access by role, or integrate with other systems. Ansible runs `inventory.sh` to read the dynamic inventory. A database change appears the next time Ansible reads the inventory. Run the relevant playbook to apply it to the servers.

[`conf/meta.yml`](https://github.com/pgsty/pigsty/blob/main/conf/meta.yml#L52) assigns the `cmdb.sql` baseline to the `meta` database on `pg-meta`. Check which objects already exist in the target database. For another database, configure and verify a libpq service name on the control node.

> [!CAUTION] What gets replaced
> With `baseline: cmdb.sql`, each provisioning pass for `meta` runs the file again. After initial setup, remove `baseline` from the database entry or [skip the baseline SQL](/docs/pgsql/config/db/#baseline) when updating it.
> `files/cmdb.sql` drops and recreates the `pigsty` and `pglog` schemas. `bin/inventory_load` replaces the contents of five inventory tables. `make cmdb` imports the inventory and then switches sources. Queries, source switches, and repairs to the dynamic inventory view do not require database initialization.


--------

## How It Works

`bin/inventory_load` imports YAML declarations. `bin/inventory_cmdb` writes an executable `inventory.sh` in the Pigsty directory and sets `inventory` in `ansible.cfg` to that script. On each read, the script runs `SELECT text FROM pigsty.inventory` to return the JSON Ansible expects.

```mermaid
flowchart LR
    yaml["pigsty.yml"] --> load["bin/inventory_load"]
    load --> db[("PostgreSQL")]
    db --> view["pigsty.inventory"]
    view --> script["inventory.sh"]
    script --> ansible["Ansible"]
    yaml --> ansible
```

The two sources do not synchronize automatically. Use `-i pigsty.yml` or `-i ./inventory.sh` to choose one for a command. `bin/inventory_conf` restores the local file as the default.


--------

## Data Model

[`files/cmdb.sql`](https://github.com/pgsty/pigsty/blob/main/files/cmdb.sql) defines the inventory tables, views, and [parameter catalog](/docs/ref/param/). The catalog holds 406 parameters in 54 registered sections across 12 modules.

### Core Tables

| Table | Contents | Primary key |
|:---|:---|:---|
| `pigsty.group` | Groups under `all.children` | `cls` |
| `pigsty.host` | Membership by group and host IP | `(cls, ip)` |
| `pigsty.global_var` | `all.vars` | `key` |
| `pigsty.group_var` | Group variables | `(cls, key)` |
| `pigsty.host_var` | Inline host variables within a group | `(cls, ip, key)` |
| `pigsty.default_var` | Defaults, types, levels, and descriptions | `key` |
| `pigsty.package_map` | OS package aliases | `key` |
| `pigsty.job` | Job records | `id` |
{.full-width}

### Table Structure Details

`host.ip` is an `inet` column. A group may declare an IP once, and multiple groups may declare the same IP. The `value` columns in the three inventory variable tables use `jsonb`. Preserve the types of strings, booleans, and numbers when writing them. Deleting a group cascades to its memberships and associated variables.

For each IP, the inventory merges global variables, group variables, and finally inline host variables. Later values replace earlier ones for the same key.

1. Groups merge in ascending `ansible_group_priority` order, defaulting to `1`. Ties use group names in `C` collation order.
2. Inline host variables merge by `pigsty.host.ctime` and then group name. The loader writes memberships in declaration order. Older imports can have identical timestamps. In a tie, the later group name wins.

### Core Views

| View | Purpose |
|:---|:---|
| `pigsty.inventory` | Ansible dynamic inventory in the `text` column |
| `pigsty.raw_config` | Reconstructed declarations in the `jsonb_build_object` column |
| `pigsty.global_config` | Explicit global variables and parameter defaults |
| `pigsty.group_config` | Hosts and variables by group |
| `pigsty.host_config` | Group memberships and merged group and host variables by IP |
| `pigsty.pg_cluster` | PostgreSQL clusters with a `pg_cluster` group variable |
| `pigsty.pg_instance` | Effective PostgreSQL instance settings by IP |
| `pigsty.pg_database`, `pigsty.pg_users`, `pigsty.pg_service` | Database, user, and service definitions |
| `pigsty.pg_hba`, `pigsty.pgb_hba`, `pigsty.pg_remote` | Authentication rules and remote databases |
{.full-width}

An empty inventory returns `[]` in `all.children` and `{}` in `_meta.hostvars`. When groups exist, `all.children` includes the legacy `meta` child. Each declared group with no hosts returns `"hosts": []`.

`pg_instance.ins` combines the effective `pg_cluster` and `pg_seq`. The merged settings also supply `role`, `offline_query`, `weight`, and `upstream`. The `instance` column contains the raw host variables for the chosen membership only. If an IP declares `pg_seq: 3` in its PostgreSQL group and later declares `pg_seq: 2` in another group, the view can return `seq = 2` alongside `instance->>'pg_seq' = '3'`.


--------

## Utility Scripts

### inventory_load

[`bin/inventory_load`](https://github.com/pgsty/pigsty/blob/main/bin/inventory_load) uses Python 3, PyYAML, and psycopg2. It reads `all.vars` and each group’s `vars` and `hosts` under `all.children`. Use IP addresses for hosts and include `hosts: {}` even for an empty group. Test nested groups, host aliases, and other inventory plugins in a separate database before relying on the import.

- `-p` selects the YAML file. The default is `$PIGSTY_HOME/pigsty.yml`, with `PIGSTY_HOME` defaulting to `~/pigsty`.
- `-d` selects a connection string. Without it the loader uses `METADB_URL`, falling back to libpq defaults when unset. The loader prints the connection string. Use a service name that contains no password.
- The parser accepts `-n`, but it provides no inventory isolation. Repeated imports into one database overwrite each other.

The loader parses YAML, then truncates and reloads `group`, `host`, `global_var`, `group_var`, and `host_var` in a single transaction. After commit, the loader uses a separate connection to refresh platform defaults in `default_var` and aliases in `package_map` when OS variables are available. Check skipped steps and warnings. A failure in this step leaves the committed inventory in place.

### inventory_cmdb

[`bin/inventory_cmdb`](https://github.com/pgsty/pigsty/blob/main/bin/inventory_cmdb) writes the current `METADB_URL` into `inventory.sh`, defaulting to `service=meta` if unset. Rerun the script to change the target after updating the environment. The generated script has mode `0755`. Use a simple `service=name` reference and keep authentication details in protected libpq files.

### inventory_conf

[`bin/inventory_conf`](https://github.com/pgsty/pigsty/blob/main/bin/inventory_conf) points `ansible.cfg` back to `pigsty.yml`. It leaves the database, `inventory.sh`, and the existing local YAML intact.


--------

## Usage Workflow

### First-time CMDB Setup

Run these commands in the Pigsty directory on the control node. Replace `cmdb_review` with your configured libpq service name. Verify the database, user, server, and existing objects first. For Unix socket connections, `inet_server_addr()` returns null.

```bash
cd ~/pigsty
export PIGSTY_HOME="$PWD"
export METADB_URL='service=cmdb_review'
psql -Xw -v ON_ERROR_STOP=1 -d "$METADB_URL" -c "
  SELECT current_database(), current_user, inet_server_addr(), current_setting('port'),
         to_regnamespace('pigsty'), to_regnamespace('pglog'), to_regclass('pigsty.inventory')"
```

**Only for a dedicated empty database where both schemas are absent**, initialize the baseline. Skip this step if `baseline: cmdb.sql` already initialized the database.

```bash
psql -Xw -1 -v ON_ERROR_STOP=1 -d "$METADB_URL" -f files/cmdb.sql
```

For an older database that mishandles empty inventories or groups, follow the [CMDB view migration guide](https://github.com/pgsty/pigsty/tree/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/migration/cmdb-inventory) on a copy first. Save the rollback SQL, review custom filters, migrate, and check the inventory. This migration replaces only `pigsty.inventory`. Other views keep their existing definitions.

**Before the initial import**, back up existing data and confirm that you can replace the five tables. Skip the import if the database already holds the desired inventory. Review the import log and compare groups and host counts with the static inventory.

```bash
ansible-inventory -i pigsty.yml --graph
bin/inventory_load -p "$PIGSTY_HOME/pigsty.yml" -d "$METADB_URL"
psql -Xw -v ON_ERROR_STOP=1 -d "$METADB_URL" -c "
  SELECT g.cls, count(h.ip) AS hosts
  FROM pigsty.group g LEFT JOIN pigsty.host h USING (cls)
  GROUP BY g.cls ORDER BY g.cls"
```

**Switch and verify**. Both switch scripts edit `ansible.cfg`. Save a copy of any customizations to it or `inventory.sh` first. Check that Ansible reads the configuration in this directory. Review group membership and the effective target scope. The example uses `pg-meta`.

```bash
bin/inventory_cmdb
ansible --version
ansible-inventory -i ./inventory.sh --graph
ansible-inventory --graph
ansible all -l pg-meta --list-hosts
```

### Query Configuration

Select only the fields you need. The complete `pigsty.inventory`, `pg_users`, and variable values can contain credentials.

```sql
SELECT cls, ins, ip, seq, role, offline_query, weight, upstream
FROM pigsty.pg_instance ORDER BY cls, seq;
SELECT cls, datname, owner, encoding FROM pigsty.pg_database;
SELECT cls, name, login, superuser FROM pigsty.pg_users;
SELECT ip, groups, vars->>'pg_seq' AS pg_seq FROM pigsty.host_config;
```

### Modify Configuration

The following transaction previews a group variable change and rolls it back. Check the group name, existing value, and host overrides before using it.

```sql
BEGIN;
INSERT INTO pigsty.group_var (cls, key, value)
VALUES ('pg-meta', 'pg_weight', '80'::jsonb)
ON CONFLICT (cls, key) DO UPDATE
SET value = EXCLUDED.value, mtime = now();
SELECT ins, weight FROM pigsty.pg_instance WHERE cls = 'pg-meta';
ROLLBACK;
```

### Switch Back to Static Configuration

Make sure the local YAML contains the changes you want to keep. Then switch back and verify the inventory.

```bash
ansible-inventory -i pigsty.yml --graph
bin/inventory_conf
ansible-inventory --graph
```


--------

## Advanced Usage

### Export Configuration

Export declarations to a private temporary directory. The JSON reconstructed by `raw_config` omits YAML comments, anchors, and the original declaration order. Empty groups and undefined variables may appear as `null`. Keep the source YAML and database backups. Check precedence for hosts in multiple groups. The effective inventory from `ansible-inventory --list` can also contain credentials.

```bash
umask 077
saved=$(mktemp -d)
psql -XqAtw -v ON_ERROR_STOP=1 -d "$METADB_URL" \
  -c 'SELECT jsonb_pretty(jsonb_build_object) FROM pigsty.raw_config' > "$saved/declarations.json"
```

### Configuration Auditing

Use `mtime` to locate recent writes. Set it explicitly when updating variables directly. A fresh import replaces records and timestamps. Keep a separate change log to track authors and history.

```sql
SELECT cls, key, mtime FROM pigsty.group_var ORDER BY mtime DESC LIMIT 10;
```

### Integration with External Systems

Create views with just the columns needed by reports or external systems and apply [least privilege](/docs/concept/sec/ac/). Writers should verify changes inside a transaction and avoid concurrent bulk imports.


--------

## Considerations

- Keep a working static inventory independent of the database. Before maintaining or restoring the cluster hosting the CMDB, verify targets with `-i pigsty.yml` and `--list-hosts`.
- Protect exports, connection profiles, and backups. Prefer `--graph` and `--list-hosts` when troubleshooting.
- The dynamic inventory script requires `psql` and the matching libpq service configuration in the environment that runs Ansible.


--------

## Summary

| Goal | Operation |
|:---|:---|
| Replace inventory data from YAML | `bin/inventory_load` |
| Use the dynamic inventory by default | `bin/inventory_cmdb` |
| Use YAML for one command | `-i pigsty.yml` |
| Restore YAML as the default | `bin/inventory_conf` |
{.full-width}
