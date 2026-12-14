---
title: "Kong: API Gateway"
weight: 610
date: 2022-05-21
description: Deploy Kong with Pigsty Compose templates and PostgreSQL backend storage.
module: [SOFTWARE]
categories: [Reference]
---

[Kong](https://konghq.com/) is an open-source API gateway.

Pigsty's `app/kong` template stores configuration in PostgreSQL. For a new empty database, explicitly run the one-time `kong-migration` initialization job. Normal startup does not run it automatically.

## Quick Start

By default, the template binds the Admin API to the host loopback address (`127.0.0.1:${KONG_ADMIN_PORT}:${KONG_ADMIN_PORT}`) and publishes only the HTTP/HTTPS proxy ports externally:

```bash
cd ~/pigsty/app/kong
vi .env         # check KONG_PG_* and port settings
make bootstrap  # only when initializing a new empty database
make up
```

Default ports:

- Proxy HTTP: `8800` (`KONG_PORT`)
- Proxy HTTPS: `8843` (`KONG_PORT_SSL`)
- Admin API: `127.0.0.1:8001`, host loopback only; use an SSH tunnel for remote administration

These are the standalone Kong defaults. Both proxy settings control the container listener and the published host port. Use numeric values and update clients, firewall rules, and reverse proxies together. The [Supabase gateway](/docs/app/supabase/) has separate settings.

`make bootstrap` runs `kong migrations bootstrap`; it is not an upgrade command for an existing database. The template defaults to `kong:latest`. Before upgrading, record the image version, back up the database, and follow the Kong migration procedure for that version.

## Database Preparation

```bash
bin/pgsql-user pg-meta dbuser_kong
bin/pgsql-db   pg-meta kong
```

Connection string example:

```bash
postgres://dbuser_kong:DBUser.Kong@10.10.10.10:5432/kong
```

## Common Commands

```bash
make health
make log
make stop   # Keep containers
make start  # Start and wait for readiness
make down   # Remove containers and the Compose network
```

## References

- Kong docs: https://docs.konghq.com/
- Pigsty template: https://github.com/pgsty/pigsty/tree/main/app/kong
