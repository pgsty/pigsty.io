---
title: Supabase
date: 2024-06-23
weight: 2102
description: How to self-host Supabase with Pigsty, deploy an open-source Firebase alternative with a complete backend stack in one click.
icon: fas fa-bolt
module: [SOFTWARE]
categories: [Concept]
---

> [Supabase](https://supabase.com/) — Build in a weekend, Scale to millions

Supabase is an open-source Firebase alternative built on PostgreSQL.
It provides authentication, ready-to-use APIs, edge functions, real-time subscriptions, object storage, and vector embeddings.
The low-code backend platform can replace much of the backend development work.
Database design and frontend knowledge can be sufficient to build a product.

Supabase's motto is: "**Build in a weekend, Scale to millions**".
Its cloud service can be [cost-effective](https://supabase.com/pricing) for small deployments, such as 4c8g.
For millions of users, consider self-hosting to meet functionality, performance, and cost requirements.

Pigsty provides an automated solution to self-host the complete Supabase stack.
It includes PostgreSQL monitoring, IaC, PITR, and high availability.
Compared with Supabase cloud services, this solution provides up to [**{{< param pgext_count >}}**](/ext/list/) ready-to-use PostgreSQL extensions.
It can also make fuller use of the performance and cost advantages of modern hardware.

For the complete procedure, see: [**Supabase Self-Hosting Guide**](/docs/app/supabase)


![Supabase](/img/pigsty/supabase.webp)

-------

## Quick Start

Pigsty's default [`supabase.yml`](https://github.com/pgsty/pigsty/blob/main/conf/supabase.yml) configuration template defines a single-node Supabase.
The current application combination tracks `self-hosted/v0.8.6` (commit `d65dacd`), with Envoy and external Pigsty-managed PostgreSQL 18 as the defaults. The template still supports PostgreSQL 15–18. See the [self-hosting guide](/docs/app/supabase) for complete versions and the upgrade procedure for existing deployments. The template supports PG15–19, up to PG18 on EL8.

On a fresh host, follow the [standard installation process](/docs/setup/install/) to prepare Pigsty, generate the inventory, and review the [application settings](#configuration-details).

```bash
cd ~/pigsty
./configure -c supabase -g  # Fresh installations only
vi pigsty.yml               # Configure domains, public URLs, and certificates
./deploy.yml                # Install Pigsty, PostgreSQL, and Silo
./docker.yml -l supabase  # Install Docker on the supabase group
./app.yml -l supabase     # Start stateless containers on the supabase group
```

In China, configure Docker mirrors or proxy servers to bypass GFW restrictions when you pull DockerHub images.
[Professional subscriptions](/docs/about/service) include [offline installation](/docs/setup/offline) of Pigsty and Supabase without internet access.

Nginx proxies HTTPS requests to `127.0.0.1:8000` on the same host. Open Studio at your configured domain (default `https://supa.pigsty`). Sign in as `supabase` with `DASHBOARD_PASSWORD` from the inventory.

{{< asciinema file="demo/supabase.cast" markers="0:Check,11:Install,43:Config,307:Docker,321:Domain,340:App,350:Verify" theme="solarized-light" speed="1.3" autoplay="true" loop="true" >}}


-------

## Configuration Details

`./configure -c supabase -g` writes application credentials, the Vault root key, and backup encryption passwords to `~/pigsty/pigsty.yml`. Back up this inventory securely off the host and preserve its keys across upgrades. Public signup is disabled by default.

For complete configuration guidance, see the [Supabase Self-Hosting Guide](/docs/app/supabase).
