---
title: Install
weight: 2205
description: Install extension packages on cluster nodes
icon: fas fa-box-open
module: [PGSQL]
categories: [Tutorial]
---

Pigsty uses the operating system's package manager (yum/apt) to install extension packages.


--------

## Related Parameters

Use these two parameters to specify which extensions to install:

| Parameter | Purpose | Default Behavior |
|:-----|:-----|:---------|
| [`pg_packages`](/docs/pgsql/param#pg_packages) | Global common packages | Ensure present (no upgrade) |
| [`pg_extensions`](/docs/pgsql/param#pg_extensions) | Cluster-specific extensions | Install latest version |

Use `pg_packages` for essential extensions and base components that all clusters need.
Typical components include the PostgreSQL kernel, Patroni, and pgBouncer.

Use `pg_extensions` for extensions that specific clusters need.

```yaml
pg_packages:                           # Global base packages
  - pgsql-main pgsql-common
pg_extensions:                         # Cluster extensions
  - postgis timescaledb pgvector
```


--------

## Install During Cluster Initialization

Declare extensions in the cluster configuration.
Pigsty installs them automatically during initialization:

```yaml
pg-meta:
  hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
  vars:
    pg_cluster: pg-meta
    pg_extensions: [ postgis, timescaledb, pgvector, pg_duckdb ]
```

When you run `./pgsql.yml` to initialize the cluster, Pigsty installs the extensions automatically.


--------

## Install Extensions on Existing Cluster

For an initialized cluster, use one of these methods to install extensions:

### Using Pigsty Playbook

```bash
# Install using playbook after modifying configuration
./pgsql.yml -l pg-meta -t pg_extension

# Or specify extensions directly on command line
./pgsql.yml -l pg-meta -t pg_extension -e '{"pg_extensions":["pg_duckdb"]}'
```

### Using pig Package Manager

These examples target PG 18. [Select the major](https://pig.pgsty.com/ext/#select-a-postgresql-installation) that matches the cluster’s `pg_version`, especially on a new host or one with several PostgreSQL installations.

```bash
# Install extension using pig
pig install pg_duckdb -v 18

# Batch install
ansible pg-meta -b -a 'pig install pg_duckdb pgvector -v 18'
```

### Using Package Manager Directly

```bash
# EL systems
sudo yum install -y pg_duckdb_18*

# Debian/Ubuntu systems
sudo apt install -y postgresql-18-pg-duckdb
```


--------

## Using Package Aliases

Pigsty supports standard package aliases.
It converts each alias to the package name for the applicable PostgreSQL version. These examples use `pg_version: 18`, with `el9.x86_64` for EL and `u24.x86_64` for Debian-based systems:

```yaml
pg_extensions:
  - pgvector           # Auto-translates to pgvector_18 (EL) or postgresql-18-pgvector (Debian)
  - postgis            # Auto-translates to postgis37_18 (EL) or postgresql-18-postgis-3 (Debian)
  - pgsql-gis          # Category alias, installs the platform's GIS package group
```

You can also use raw package names directly:

```yaml
pg_extensions:
  - pgvector_18*                    # EL system raw package name
  - postgresql-18-pgvector          # Debian system raw package name
```

For package alias definitions, see:

- [EL8 Extension List](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el8.x86_64.yml)
- [EL9 Extension List](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el9.x86_64.yml)
- [EL10 Extension List](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el10.x86_64.yml)
- [D12 Extension List](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/d12.x86_64.yml)
- [D13 Extension List](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/d13.x86_64.yml)
- [U22 Extension List](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u22.x86_64.yml)
- [U24 Extension List](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u24.x86_64.yml)
- [U26 Extension List](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u26.x86_64.yml)


--------

## Verify Installation

After installation, run these checks in the database:

```sql
-- Check installed extensions
SELECT * FROM pg_available_extensions WHERE name = 'vector';

-- Check if extension files exist
\dx
```
