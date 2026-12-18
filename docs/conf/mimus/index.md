# mimus

> Install Mimus 19, contrib, and all 17 extension packages on one node and enable pg_tde and pg_mysql in the demo database

---

LLMS index: [llms.txt](/llms.txt)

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

The Pigsty `pgsql` repository provides `mimus-19`, `mimus-19-contrib`, and all 17 `mimus-extra` packages on the 14 OS and architecture combinations above. Run these commands from a Pigsty v4.7 checkout that contains `conf/fork/mimus.yml`.

```bash
./bootstrap
./configure -c fork/mimus -g
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```

Mimus has a single major version, PostgreSQL 19, so `-v` accepts only `19`. With OS detection enabled, `configure` rejects this template on EL8.


--------

## Content

The full inventory from `conf/fork/mimus.yml` is included below.

```yaml
---
#==============================================================#
# File      :   mimus.yml
# Desc      :   Mimus 19 with MySQL and optional OpenBao-backed TDE
# Ctime     :   2026-12-11
# Mtime     :   2026-12-13
# Docs      :   https://pigsty.io/docs/conf/mimus
# License   :   Apache-2.0 @ https://pigsty.io/docs/about/license/
# Copyright :   2018-2026  Ruohang Feng / Vonng (rh@vonng.com)
#==============================================================#

# This is the config template for the Mimus 19 PostgreSQL kernel (/usr/mimus-19)
# packaged for EL 9/10, Debian 12/13, and Ubuntu 22.04/24.04/26.04 (x86_64, aarch64).
# It installs the Mimus kernel, contrib, and all 17 Mimus extension packages (mimus-extra),
# and loads pg_tde and pg_mysql in the mimus database (MySQL listens on 127.0.0.1:3306).
#
# From a Pigsty v4.7.0 checkout:
#   ./bootstrap
#   ./configure -c fork/mimus -g
#   ./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
#
# Optional after PG is running. New tables use heap until key provisioning succeeds.
#   ./vault.yml -i pigsty.yml -l vault
#   ./pgsql-tde.yml -i pigsty.yml -l pg-meta
#   Enable pg_tde.wal_encrypt below in pigsty.yml, apply pg_param, then restart.
# See conf/fork/tde.md for the commands, key custody and recovery.
#
# Check:
#   sudo -iu postgres psql -d mimus -c 'SELECT version()' -c 'SHOW mimus_required_features'
#   mariadb --protocol=TCP -h 127.0.0.1 -P 3306 --ssl-ca=/etc/pki/ca.crt --ssl-verify-server-cert -u dbuser_mimus -p app

all:
  children:
    infra: { hosts: { 10.10.10.10: { infra_seq: 1 }} ,vars: { repo_enabled: false }}
    etcd:  { hosts: { 10.10.10.10: { etcd_seq: 1  }} ,vars: { etcd_cluster: etcd  }}
    #minio: { hosts: { 10.10.10.10: { minio_seq: 1 }} ,vars: { minio_cluster: minio }}
    # Reserved for a separate vault.yml run after PostgreSQL is up.
    vault: { hosts: { 10.10.10.10: { vault_seq: 1 }} ,vars: { vault_cluster: vault }}

    #----------------------------------------------#
    # Mimus Postgres Database Cluster
    #----------------------------------------------#
    pg-meta:
      hosts:
        10.10.10.10: { pg_seq: 1, pg_role: primary }
      vars:
        pg_mode: mimus
        pg_cluster: pg-meta
        # Only pgsql-tde.yml uses these two settings.
        tde_database: mimus
        tde_user: dbuser_mimus
        pg_users:
          - { name: dbuser_mimus ,password: DBUser.Meta   ,pgbouncer: true ,roles: [dbrole_admin   ] ,comment: mimus admin user }
          - { name: dbuser_view  ,password: DBUser.Viewer ,pgbouncer: true ,roles: [dbrole_readonly] ,comment: read-only viewer }
        pg_databases:
          - name: mimus
            owner: dbuser_mimus
            comment: mimus demo database
            schemas: [ { name: app, owner: dbuser_mimus } ]
            extensions: [ pg_tde, pg_mysql ]
        pg_hba_rules:   # https://pigsty.io/docs/pgsql/config/hba
          - { user: all ,db: all ,addr: intra ,auth: pwd ,title: 'everyone intranet access with password' ,order: 800 }
        pg_crontab:     # https://pigsty.io/docs/pgsql/admin/crontab
          - '00 01 * * * /pg/bin/pg-backup full'

        # Mimus PostgreSQL Kernel Settings
        pg_packages: [ mimus, pgsql-common ]  # install Mimus kernel, contrib, and common utilities
        pg_extensions: [ mimus-extra ]        # install all 17 Mimus extension packages
        pg_libs: 'pg_tde, pg_mysql, pg_stat_statements, auto_explain'
        # The archive helper decrypts WAL. Use a separate, persistent repository secret.
        pgbackrest_tde_wal: true
        pgbackrest_repo:
          local:
            path: /pg/backup
            retention_full_type: count
            retention_full: 2
            cipher_type: aes-256-cbc
            # Keep the repository usable before Vault exists. Never replace a lost file.
            cipher_pass: >-
              {%- set dir = playbook_dir + '/files/pki/pgbackrest/' + pg_cluster -%}
              {{ lookup('ansible.builtin.file', dir + '/cipher') if dir is directory else
                 lookup('ansible.builtin.password', dir + '/cipher', length=48, chars=['ascii_letters', 'digits']) }}
        pg_parameters:
          pg_tde.cipher: aes_256
          # pg_tde.wal_encrypt: 'on'  # only after provisioning and verifying the server key
          mimus_required_features: 'tde,mysql'
          mysql.listen_addresses: '127.0.0.1'
          mysql.database: mimus

  vars:
    #----------------------------------------------#
    # INFRA : https://pigsty.io/docs/infra/param
    #----------------------------------------------#
    version: v4.7.0                   # pigsty version string
    admin_ip: 10.10.10.10             # admin node ip address
    region: default                   # upstream mirror region: default,china,europe
    infra_portal:                     # infra services exposed via portal
      home : { domain: i.pigsty }     # default domain name
    repo_extra_packages: [ mimus, mimus-extra, openbao ] # include Mimus packages when building a local repo

    #----------------------------------------------#
    # NODE : https://pigsty.io/docs/node/param
    #----------------------------------------------#
    nodename_overwrite: false             # do not overwrite node hostname on single node mode
    node_repo_modules: node,infra,pgsql
    node_etc_hosts: ["10.10.10.10 vault.pigsty"] # TLS name in the OpenBao certificate
    node_tune: oltp

    #----------------------------------------------#
    # PGSQL : https://pigsty.io/docs/pgsql/param
    #----------------------------------------------#
    pg_version: 19                      # Mimus requires PostgreSQL 19 (not available on EL8)
    pg_conf: oltp.yml                   # pgsql tuning specs: {oltp,olap,tiny,crit}.yml

    #----------------------------------------------#
    # PASSWORD : https://pigsty.io/docs/setup/security/
    #----------------------------------------------#
    grafana_admin_password: pigsty
    grafana_view_password: DBUser.Viewer
    pg_admin_password: DBUser.DBA
    pg_monitor_password: DBUser.Monitor
    pg_replication_password: DBUser.Replicator
    patroni_password: Patroni.API
    haproxy_admin_password: pigsty
    minio_secret_key: S3User.MinIO
    etcd_root_password: Etcd.Root
...
```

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
