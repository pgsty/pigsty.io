---
title: app/keycloak
weight: 902
description: Run Keycloak, Nginx, and Pigsty-managed PostgreSQL on one host.
icon: fa-solid fa-key
categories: [Reference]
---

Use [`app/keycloak`](/docs/app/keycloak/) to deploy a single-node identity service on a fresh host. The template defaults to PostgreSQL 18. Standard Linux deployments support PG15–18.

```bash
./configure -c app/keycloak -g
```

## Configuration

`-g` generates separate passwords for the database owner and temporary administrator in the inventory based on [`conf/app/keycloak.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/keycloak.yml). Set the actual domain and certificate before deployment.

{{< include file="yaml/app/keycloak.yml" code=true lang="yaml" >}}

## How it works

- The `keycloak` group runs Docker Compose. Nginx proxies `https://sso.pigsty` to `127.0.0.1:8891` on the same host.
- The `pg-meta` group provides a dedicated UTF-8 database and owner, both named `keycloak`. The application uses the primary service on `5436` and bypasses PgBouncer. When separating hosts, check HAProxy source addresses, HBA rules, and PostgreSQL certificates.
- [`files/keycloak.sql`](https://github.com/pgsty/pigsty/blob/main/files/keycloak.sql) restricts shared role privileges before the first migration. Update the baseline SQL if you rename the database or role. Review grants on existing objects separately when importing a database.

See the [Keycloak guide](/docs/app/keycloak/) for deployment and temporary account cleanup.
