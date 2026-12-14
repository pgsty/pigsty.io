---
title: mimus
weight: 495
description: Install Mimus 19, contrib, and all 17 extension packages on one node and enable pg_tde and pg_mysql in the demo database
icon: fa-solid fa-microchip
categories: [Reference]
---

The `mimus` template installs Mimus 19, contrib, and all 17 Mimus extension packages. The `mimus` demo database enables `pg_tde` and `pg_mysql`. PostgreSQL uses port 5432 and MySQL listens on `127.0.0.1:3306`.

--------

## Overview

- Config name: `mimus` (explicit path: `fork/mimus`)
- Node Count: Single node
- Description: Full Mimus 19 installation with an encrypted table shared by MySQL and PostgreSQL
- OS Distro: `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- OS Arch: `x86_64`, `aarch64`
- Related: [`pg19`](/docs/conf/pg19/), [`meta`](/docs/conf/meta/)

The Pigsty `pgsql` repository provides `mimus-19`, `mimus-19-contrib`, and all 17 `mimus-extra` packages on the 14 OS and architecture combinations above. Run these commands from a Pigsty development checkout that contains `conf/fork/mimus.yml`.

```bash
./bootstrap
./configure -c fork/mimus -g
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```

Mimus has a single major version, PostgreSQL 19, so `-v` accepts only `19`. With OS detection enabled, `configure` rejects this template on EL8.


--------

## Content

The full inventory from `conf/fork/mimus.yml` is included below.

{{< include file="yaml/fork/mimus.yml" code=true lang="yaml" >}}

--------

## Explanation

The template sets `pg_mode: mimus`. In `pg_packages`, the `mimus` alias installs `mimus-19` and `mimus-19-contrib`. In `pg_extensions`, `mimus-extra` installs the 17 extension packages built for `/usr/mimus-19`. Pigsty points the `/usr/pgsql` symlink at that directory.

**Differences from vanilla PostgreSQL 19**:

- Mimus 19 provides native `REPACK`, so the default extension list omits `pg_repack`.
- The instance preloads `pg_tde`, `pg_mysql`, `pg_stat_statements`, and `auto_explain`. The other native packages are available on demand. For example, run `CREATE EXTENSION vector` in a database that needs it.
- Patroni uses `/pg/bin/pg-tde-basebackup` to create replicas. It selects `fetch` when the source reports `mimus_wal_requires_tde` as `on` and `stream` when it reports `off`. For encrypted WAL, protect the repository first and configure [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal).
- The `mimus` mode sets `checksum-page=n` in pgBackRest. Run `pg-backup full` after changing this option. [Backup configuration](/docs/pgsql/backup/mechanism/)
- When building a local repository, the template uses `repo_extra_packages` to fetch both the `mimus` and `mimus-extra` groups. [Parameter reference](/docs/infra/param/#repo_extra_packages)

## Write an encrypted table from MySQL

> To use OpenBao, follow the [single-node encryption guide](/docs/pgsql/admin/tde/) for `dbuser_mimus` in `mimus`. Skip the local key file steps and start with the MariaDB client connection. Use separate instances for the two providers.

Check the new instance. The three settings should read `tde,mysql`, `heap`, and `off`. The inventory declares the required features through `mimus_required_features`. Ordinary tables use `heap` by default, and WAL encryption is off.

```bash
sudo -iu postgres psql -X -d mimus -c 'SHOW mimus_required_features' -c 'SHOW default_table_access_method' -c 'SHOW pg_tde.wal_encrypt'
```

Run the following commands once on the demo node. The file provider creates and stores the database principal key outside the data directory. Keep the keyring separately when backing up the demo. Recovery requires it.

```bash
sudo install -d -m 0700 -o postgres -g postgres /var/lib/mimus-keys
sudo -iu postgres psql -X -v ON_ERROR_STOP=1 -d mimus <<'SQL'
SELECT pg_tde_add_database_key_provider_file('demo', '/var/lib/mimus-keys/demo.per');
SELECT pg_tde_create_key_using_database_key_provider('demo_key', 'demo');
SELECT pg_tde_set_key_using_database_key_provider('demo_key', 'demo');
SQL
```

This example uses the template’s password authentication rules and verifies the server certificate. Install the MariaDB command-line client on the same node (`mariadb-client` on Debian and Ubuntu). At the prompt, enter the password for `dbuser_mimus` from the generated `pigsty.yml`. The listener connects to the PostgreSQL database named by `mysql.database`, here `mimus`. The MySQL database name `app` selects the schema owned by this role.

```bash
mariadb --protocol=TCP -h 127.0.0.1 -P 3306 -u dbuser_mimus -p \
  --ssl-ca=/etc/pki/ca.crt --ssl-verify-server-cert app
```

```sql
CREATE TABLE payments (id INT PRIMARY KEY) ENCRYPTION='Y';
INSERT INTO payments VALUES (42);
```

Read the same row through PostgreSQL. Expect `id = 42` and `encrypted = t`.

```bash
sudo -iu postgres psql -X -d mimus -c \
  "SELECT id, pg_tde_is_encrypted('app.payments'::regclass) AS encrypted FROM app.payments"
```
