---
title: supabase
aliases: [/docs/conf/supa/]
weight: 805
description: Self-host Supabase using Pigsty-managed PostgreSQL, an open-source Firebase alternative
icon: fa-solid fa-bolt
categories: [Reference]
---

The `supabase` template provides a reference configuration to self-host Supabase. It uses PostgreSQL managed by Pigsty for the underlying storage.

For more details, see **[Supabase Self-Hosting Tutorial](/docs/app/supabase/)**


--------

## Overview

- Config name: `supabase` (aliases: `supa`, `app/supa`)
- Node Count: Single node
- Description: Self-host Supabase using Pigsty-managed PostgreSQL
- OS Distro: `el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- OS Arch: `x86_64`, `aarch64`
- PostgreSQL: `15`, `16`, `17`, `18` (template default: `18`)
- Supabase: the application image set for `self-hosted/v0.8.6`
- API gateway: Envoy (`api-gw`) by default, with an optional Kong override
- Related: [`meta`](/docs/conf/meta/), [`rich`](/docs/conf/rich/)

Usage:

```bash
./configure -c supabase -g [-i <primary_ip>]
```

Use `-g` only on a fresh installation. The example below contains public demo values before credential generation. Keep a secure off-host backup of the generated `pigsty.yml` and retain its credentials during upgrades.


--------

## Content

Source: [`pigsty/conf/supabase.yml`](https://github.com/pgsty/pigsty/blob/main/conf/supabase.yml). Use it with `app/supabase/` from the same release. See the [**application guide**](/docs/app/supabase/) for gateway switching and upgrades.

{{< include file="yaml/supabase.yml" code=true lang="yaml" >}}

--------

## Installation Demo

{{< asciinema file="demo/supabase.cast" markers="0:Check,11:Install,43:Config,307:Docker,321:Domain,340:App,350:Verify" theme="solarized-light" speed="1.3" autoplay="true" loop="true" >}}


--------

## Explanation

The `supabase` template provides a complete self-hosted Supabase configuration. Run this open-source Firebase alternative on your own infrastructure.

**Architecture**:
- **PostgreSQL**: Production-grade Pigsty-managed PostgreSQL (with HA support)
- **Docker Containers**: Supabase stateless services (Auth, Storage, Realtime, Edge Functions, etc.)
- **API Gateway**. The `api-gw` service runs Envoy on `127.0.0.1:8000` behind local Nginx with HTTPS. The optional Kong override also binds `127.0.0.1:8844`.
- **Silo**: S3-compatible object storage deployed by the MINIO module for file storage and PostgreSQL backup
- **Nginx**: Reverse proxy and HTTPS termination

**Key Features**:
- Uses Pigsty-managed PostgreSQL instead of Supabase's built-in database container
- Uses external PG18 by default and supports PG15–19 (up to PG18 on EL8)
- Supports PostgreSQL high availability (can be expanded to three-node cluster)
- Installs extension packages such as pg_net, pgjwt, pg_graphql, and vector. Enable `pg_graphql` on demand.
- Stores internal analytics data in the dedicated `_supabase` database and advances processing with the scheduled `supa-kick` task
- Integrated Silo object storage for file uploads and backups
- HTTPS support with Let's Encrypt automatic certificates

**Deployment Steps**:

[Install Pigsty](/docs/deploy/install/) on the admin node.

```bash
cd ~/pigsty
./configure -c supabase -g         # PG18 by default
# ./configure -c supabase -g -v 19  # Alternative for a new PG19 installation
vi pigsty.yml                             # Review domains, public URLs, and certificates
./deploy.yml                              # Install Pigsty, PostgreSQL, Silo
./docker.yml -l supabase                  # Install Docker on the supabase group
./app.yml -l supabase                     # Start containers on the supabase group
```

**Access**

Open Studio at the configured HTTPS URL (default `https://supa.pigsty`) and sign in as `supabase` with `DASHBOARD_PASSWORD` from the inventory. The gateway only listens on host loopback.
To connect directly to the database, run `psql -h 10.10.10.10 -U supabase_admin -d postgres -W` and enter the password at the prompt.


**Use Cases**:
- Need to self-host BaaS (Backend as a Service) platform
- Want full control over data and infrastructure
- Need enterprise-grade PostgreSQL HA and backups
- Compliance or cost concerns with Supabase cloud service

**Notes**:
- `-g` generates `JWT_SECRET` and matching `ANON_KEY` and `SERVICE_ROLE_KEY` tokens. Both HS256 tokens are valid for five years. Keep the service-role key on the server.
- Retain the generated [`pg_secret_key`](/docs/pgsql/param/#pg_secret_key) and pgBackRest encryption passwords for as long as the encrypted data exists.
- Set `SUPABASE_PUBLIC_URL` to the HTTPS gateway root and `SITE_URL` to the frontend URL. Keep the `/auth/v1` suffix in `API_EXTERNAL_URL`.
- The inventory disables public signup, email auto-confirmation, phone signup, and phone auto-confirmation. Set up SMTP and an allowlist of redirect URLs before allowing signups.
- The Docker network must reach PostgreSQL. The template's Docker HBA range is `172.16.0.0/12`; adjust it to match the actual container network.
- Check migration steps for the target version before upgrading. Do not replay the fresh-install baseline `files/supabase.sql` on an existing database.
