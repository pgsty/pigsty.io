---
title: app/jumpserver
weight: 900
description: Deploy the JumpServer open-source bastion host with Pigsty-managed PostgreSQL
icon: fa-solid fa-shield-halved
categories: [Reference]
---

The `app/jumpserver` template deploys JumpServer Community Edition.
It uses Pigsty-managed PostgreSQL 18 as its external database.
A fresh amd64 deployment of `v5.1.1-ce` on PG18.7 passed the 2026-11-30 startup check. Database migrations completed, all seven long-running services were healthy, and the API responded through Nginx.


--------

## Overview

- Config Name: `app/jumpserver`
- Node Count: Single node
- Web Port: `8080`
- SSH Port: `2222`
- KoKo Website Proxy Port: `5001`
- Image Namespace: `registry.cn-beijing.aliyuncs.com/jumpservice`
- Tested Platform: Linux amd64; startup check on external PostgreSQL 18.7 (`v5.1.1-ce`), full M3 test on external PostgreSQL 18.6 (`v5.0.0-ce`)
- Related: [`meta`](/docs/conf/meta/)

Usage:

```bash
./configure -c app/jumpserver [-i <primary_ip>]
```


--------

## Content

Source: [`pigsty/conf/app/jumpserver.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/jumpserver.yml)

{{< include file="yaml/app/jumpserver.yml" code=true lang="yaml" >}}


--------

## Explanation

- Creates persistent directories under `/data/jumpserver` for Core, KoKo, Kael, Chen, Nginx, and Redis
- Uses the fixed Docker subnet `192.168.250.0/24` with matching PostgreSQL and PgBouncer HBA rules
- Creates the `pg-jumpserver` cluster and matching `jumpserver` database/service account
- Runs Redis inside the application Compose stack
- Proxies `jump.pigsty` to `10.10.10.10:8080`

Before deployment, replace `SECRET_KEY`, `BOOTSTRAP_TOKEN`, Redis and database passwords, the domain in `DOMAINS`, and the matching browser origins in `WS_ALLOWED_ORIGINS`.
After production data exists, keep `SECRET_KEY` unchanged.

The one-shot init service migrates the database and validates the host key before Core starts. Celery and connection components wait for Core health. `jms_init` should be `Exited (0)`. See the [JumpServer application guide](/docs/app/jumpserver/) for installation, the 5.0.0 and 4.10.19 upgrades, backup, recovery, and acceptance checks.
