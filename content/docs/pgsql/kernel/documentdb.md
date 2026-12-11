---
title: DocumentDB
weight: 2117
description: DocumentDB and FerretDB provide MongoDB wire-protocol compatibility
icon: fa-solid fa-leaf
module: [PGSQL]
categories: [Concept]
aliases: [/docs/ferret/]
---

Microsoft maintains [**DocumentDB**](/ext/e/documentdb), an open-source PostgreSQL document database extension.
[**FerretDB**](https://github.com/FerretDB/FerretDB) is a stateless protocol translation proxy built on DocumentDB.
Together, they provide a MongoDB wire-compatible endpoint for a standard PostgreSQL kernel.
Applications can connect directly with MongoDB drivers.
FerretDB translates their requests into PostgreSQL operations.

This stack is not a standalone PostgreSQL fork.
The `PGSQL` module manages the native PostgreSQL data layer. The `fork/mongo` template supports PG16–19, defaults to PG18, and supports up to PG18 on EL8.
PostgreSQL provides persistence, transactions, high availability, backup, monitoring, and access control.
FerretDB runs as a Pigsty Docker APP and handles only protocol translation. [DocumentDB 1.2 manual](https://doc.pg.center/documentdb/v1.2/)

Pigsty is a FerretDB community partner.
It provides binary packages for FerretDB and the DocumentDB extensions.
Use the [**`mongo`**](/docs/conf/mongo/) configuration template to deploy the complete stack.


------

## Quick Start

Follow Pigsty's [**standard installation**](/docs/setup/install) with the [`fork/mongo`](/docs/conf/mongo/) template ([`conf/fork/mongo.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/mongo.yml)); `-c mongo` and `-c fork/mongo` are equivalent:

```bash
cd ~/pigsty
./configure -c fork/mongo # use the Mongo (DocumentDB + FerretDB) template
./deploy.yml            # Install; change passwords in pigsty.yml first for production
./docker.yml -l pg-meta # Install Docker on the pg-meta node
./app.yml -l pg-meta    # Deploy the FerretDB Docker APP
```

By default, FerretDB listens on the local loopback address at port `27017`.
Connect with `mongosh` or any MongoDB-compatible client:

```bash
mongosh 'mongodb://mongod:DBUser.Mongo@127.0.0.1:27017/'
```


------

## Configuration

Source: [`pigsty/conf/fork/mongo.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/mongo.yml). See the [**Mongo configuration template**](https://github.com/pgsty/pigsty/blob/main/conf/fork/mongo.yml) documentation for the complete template.

The key PostgreSQL settings are the `documentdb` extension and its preload libraries, plus the backend superuser used by FerretDB:

```yaml
pg-meta:
  hosts:
    10.10.10.10: { pg_seq: 1, pg_role: primary }
  vars:
    pg_cluster: pg-meta
    pg_users:
      - { name: mongod ,password: DBUser.Mongo ,superuser: true ,comment: FerretDB backend user }
    pg_databases:
      - { name: postgres, extensions: [ documentdb, postgis, vector, pg_cron, rum ]}
    pg_extensions: [ documentdb, postgis, pgvector, pg_cron, rum ]
    pg_libs: 'pg_documentdb, pg_documentdb_core, pg_documentdb_extended_rum, pg_cron, pg_stat_statements, auto_explain'
```

FerretDB runs as a Docker APP.
Set its configuration overrides under `apps.ferretdb.conf`.
The container connects to the local primary service on port `5436` through `host.docker.internal`:

```yaml
docker_enabled: true
app: ferretdb
apps:
  ferretdb:
    conf:
      FERRETDB_IMAGE: ghcr.io/ferretdb/ferretdb:2.7.0
      FERRETDB_POSTGRESQL_URL: 'postgres://mongod:DBUser.Mongo@host.docker.internal:5436/postgres?pool_min_conns=1&pool_max_conns=20'
      FERRETDB_BIND_ADDR: 127.0.0.1
      FERRETDB_PORT: 27017
      FERRETDB_AUTH: true
      FERRETDB_TELEMETRY: disabled
```


------

## High Availability

FerretDB is fully stateless, so its HA topology follows the standard PostgreSQL cluster pattern.
The template includes a commented three-node `pg-mongo` example.
Each node runs a FerretDB container on local port `27018`.
HAProxy routes access to these containers through the floating endpoint `10.10.10.4:27017` (`mongo.pigsty`).

Patroni and etcd manage PostgreSQL failover.
The Mongo endpoint automatically recovers after the primary switches.


------

## Notes

- FerretDB enables authentication by default (`FERRETDB_AUTH: true`). It does not yet implement MongoDB authorization roles. PostgreSQL users and HBA rules control access.
- Client-side MongoDB TLS is disabled by default. The Mongo endpoint is not exposed to the network. Change `FERRETDB_BIND_ADDR` only when remote access is required.
- The backend cluster uses standard PostgreSQL parameters, playbooks, and dashboards. There is no independent FERRET module or `mongo_*` parameter group.
- Repeat an authenticated CRUD smoke test after upgrading FerretDB or DocumentDB.
