---
title: pgtde
weight: 480
description: Percona PostgreSQL kernel, provides Transparent Data Encryption (pg_tde) capability
icon: fa-solid fa-lock
categories: [Reference]
---

The `pgtde` template (`conf/fork/pgtde.yml`, selected with `-c pgtde` or `-c fork/pgtde`) uses Percona PostgreSQL to provide Transparent Data Encryption (TDE).

--------

## Overview

- Config name: `pgtde` (explicit path: `fork/pgtde`)
- Node Count: Single node
- Description: Percona PostgreSQL transparent data encryption configuration
- OS Distro: `el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- OS Arch: `x86_64`, `aarch64`
- Related: [`meta`](/docs/conf/meta/)

Usage:

```bash
./bootstrap
./configure -c fork/pgtde -g
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```


--------

## Content

Source: [`pigsty/conf/fork/pgtde.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/pgtde.yml)

{{< include file="yaml/fork/pgtde.yml" code=true lang="yaml" >}}

--------

## Explanation

The `pgtde` template selects `pg_mode: pgtde` and installs the `pgtde` package
alias. The `/usr/pgsql` entry point links to the private prefix for the selected major, `/usr/pgtde-19` or `/usr/pgtde-18`.

## Store keys in OpenBao

The template preloads `pg_tde`, enables the extension in `meta`, and generates a separate passphrase for the local pgBackRest repository. Table and WAL encryption require separate steps.
Follow the [single-node encryption guide](/docs/pgsql/admin/tde/) to deploy OpenBao, provision keys, and reconnect to `meta` as `dbuser_meta`. Verify the `tde_heap` default before enabling WAL encryption and taking a new full backup.

## Try a local key file in a separate environment

Use another fresh installation for this example. Run the SQL in `meta` as a database administrator. Prepare a directory accessible only to `postgres`, substitute a path outside the data directory, and back up the key file separately. Do not run this example on an instance provisioned with `pgsql-tde.yml`.
See the [key management functions](https://docs.percona.com/pg-tde/functions.html).

```sql
CREATE EXTENSION IF NOT EXISTS pg_tde;

SELECT pg_tde_add_database_key_provider_file(
    'local-file',
    '/secure/path/pg_tde_keys'
);
SELECT pg_tde_create_key_using_database_key_provider('app-principal-key', 'local-file');
SELECT pg_tde_set_key_using_database_key_provider('app-principal-key', 'local-file');

-- Create encrypted table
CREATE TABLE sensitive_data (
    id SERIAL PRIMARY KEY,
    ssn VARCHAR(11)
) USING tde_heap;

-- Or enable encryption on existing table
-- ALTER TABLE existing_table SET ACCESS METHOD tde_heap;
```

**Notes**:
- `fork/pgtde` defaults to Percona Server for PostgreSQL 19.0.1 (PG19 with `pg_tde` 2.3). Use `./configure -c fork/pgtde -v 18` for PG18, including on EL8. The `pgsql` repository module supplies the kernel and matching contrib packages under `/usr/pgtde-$v`.
- For encrypted WAL, protect the repository first and configure [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal).
- `ALTER TABLE ... SET ACCESS METHOD tde_heap` rewrites existing tables. Budget for locks, disk space, and WAL volume.
- Encryption keys must be properly managed
- Both `x86_64` and `aarch64` packages are available on the listed distributions
