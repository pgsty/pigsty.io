---
title: Mimus
weight: 2118
description: Deploy Mimus 19 in Pigsty, identify the running PostgreSQL kernel, and enable MySQL access and transparent data encryption.
icon: fa-solid fa-microchip
module: [PGSQL]
categories: [Concept]
---

Mimus 19.0.1 is based on PostgreSQL 19.0. The `mimus-19` package installs the kernel under `/usr/mimus-19`. SQL `SELECT version();` returns a string beginning with `PostgreSQL 19.0 (Mimus 19.0.1)`, followed by the target architecture and compiler. [Full version strings on EL10 and Debian 13](/docs/pgsql/kernel/#mimus)

## Quick Start

Mimus 19 packages are available for EL 9/10, Debian 12/13, and Ubuntu 22.04/24.04/26.04 on `x86_64` and `aarch64`. From a Pigsty development checkout containing `conf/fork/mimus.yml`, deploy the [single-node template](/docs/conf/mimus/).

```bash
./bootstrap
./configure -c fork/mimus -g
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```

PostgreSQL now preloads `pg_tde`. New tables still default to `heap`. Follow the [single-node encryption guide](/docs/pgsql/admin/tde/) to run `vault.yml` and `pgsql-tde.yml`, then enable WAL encryption separately.

## Configuration and Operations

The `fork/mimus` template selects `pg_mode: mimus`, installs the kernel and common utilities (`pg_packages: [ mimus, pgsql-common ]`), and adds all 17 Mimus extension packages (`pg_extensions: [ mimus-extra ]`). Its single-node example enables `pg_tde` and `pg_mysql` in the `mimus` database (with MySQL listening on `127.0.0.1:3306`) so you can create an encrypted table with a MySQL client and read it over PostgreSQL. [Mimus configuration template](/docs/conf/mimus/)

The development templates apply the following settings for `pg_mode: mimus`.

- **Backup page checksums (`checksum-page=n`)**: Because `pg_tde` encrypts 8 KiB relation pages at the storage layer, `pgbackrest.conf` sets `checksum-page=n`. Differential and incremental backups inherit `checksum-page` from the prior backup; after changing this setting on an existing backup chain, take a new full backup (`/pg/bin/pg-backup full`) on the primary.
- Patroni uses `/pg/bin/pg-tde-basebackup` to create replicas. It selects `fetch` when the source reports `mimus_wal_requires_tde` as `on` and `stream` when it reports `off`. With `fetch`, give replicas access to the keys and size `wal_keep_size` on the source to retain WAL throughout the base backup. For encrypted WAL, protect the repository first and configure [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal).
- **Native `REPACK`**: Mimus 19 provides PostgreSQL 19's native `REPACK` command, so Pigsty omits the external `pg_repack` extension from `pg_default_extensions`.

The Mimus manual covers protocol compatibility, extensions, and kernel configuration. [Mimus manual](https://mimus.pgsty.com/docs/)
