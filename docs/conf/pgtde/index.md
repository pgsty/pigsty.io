# pgtde

> Percona PostgreSQL kernel, provides Transparent Data Encryption (pg_tde) capability

---

LLMS index: [llms.txt](/llms.txt)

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

```yaml
---
#==============================================================#
# File      :   pgtde.yml
# Desc      :   Percona PostgreSQL with optional OpenBao-backed TDE
# Ctime     :   2025-07-04
# Mtime     :   2026-12-13
# Docs      :   https://pigsty.io/docs/conf/pgtde
# License   :   Apache-2.0 @ https://pigsty.io/docs/about/license/
# Copyright :   2018-2026  Ruohang Feng / Vonng (rh@vonng.com)
#==============================================================#

# This is the config template for Percona PostgreSQL Distribution
# with pg_tde. It defaults to PostgreSQL 19.
# tutorial: https://pigsty.io/docs/pgsql/kernel/percona
#
# Usage:
#   curl https://repo.pigsty.io/get | bash
#   ./configure -c fork/pgtde -g
#   ./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
#
# Optional after PG is running. New tables use heap until key provisioning succeeds.
#   ./vault.yml -i pigsty.yml -l vault
#   ./pgsql-tde.yml -i pigsty.yml -l pg-meta
#   Enable pg_tde.wal_encrypt below in pigsty.yml, apply pg_param, then restart.
# See conf/fork/tde.md for the commands, key custody and recovery.

all:
  children:
    infra: { hosts: { 10.10.10.10: { infra_seq: 1 }} ,vars: { repo_enabled: false }}
    etcd:  { hosts: { 10.10.10.10: { etcd_seq: 1  }} ,vars: { etcd_cluster: etcd  }}
    #minio: { hosts: { 10.10.10.10: { minio_seq: 1 }} ,vars: { minio_cluster: minio }}
    # Reserved for a separate vault.yml run after PostgreSQL is up.
    vault: { hosts: { 10.10.10.10: { vault_seq: 1 }} ,vars: { vault_cluster: vault }}

    #----------------------------------------------#
    # Percona Postgres Database Cluster
    #----------------------------------------------#
    pg-meta:
      hosts:
        10.10.10.10: { pg_seq: 1, pg_role: primary }
      vars:
        pg_mode: pgtde
        pg_cluster: pg-meta
        # Only pgsql-tde.yml uses these two settings.
        tde_database: meta
        tde_user: dbuser_meta
        pg_users:
          - { name: dbuser_meta ,password: DBUser.Meta   ,pgbouncer: true ,roles: [dbrole_admin   ] ,comment: pigsty admin user }
          - { name: dbuser_view ,password: DBUser.Viewer ,pgbouncer: true ,roles: [dbrole_readonly] ,comment: read-only viewer  }
        pg_databases:
          - name: meta
            baseline: cmdb.sql
            comment: pigsty tde database
            schemas: [pigsty]
            extensions: [ vector, postgis, pg_tde ,pgaudit, { name: pg_stat_monitor, schema: monitor } ]
        pg_hba_rules:   # https://pigsty.io/docs/pgsql/config/hba
          - { user: all ,db: all ,addr: intra ,auth: pwd ,title: 'everyone intranet access with password' ,order: 800 }
        pg_crontab:     # https://pigsty.io/docs/pgsql/admin/crontab
          - '00 01 * * * /pg/bin/pg-backup full'

        # Percona PostgreSQL TDE Kernel Settings
        pg_packages: [ pgtde, pgsql-common ]  # install Pigsty private-prefix Percona packages
        pg_libs: 'pg_tde, pgaudit, pg_stat_statements, pg_stat_monitor, auto_explain'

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

  vars:
    #----------------------------------------------#
    # INFRA : https://pigsty.io/docs/infra/param
    #----------------------------------------------#
    version: v4.7.0                   # pigsty version string
    admin_ip: 10.10.10.10             # admin node ip address
    region: default                   # upstream mirror region: default,china,europe
    infra_portal:                     # infra services exposed via portal
      home : { domain: i.pigsty }     # default domain name
    repo_extra_packages: [ pgtde, openbao, kes ] # extra packages for pg_tde + kms when building a local repo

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
    pg_version: 19                      # on EL8, use ./configure -c pgtde -v 18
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
