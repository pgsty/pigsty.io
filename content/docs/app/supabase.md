---
title: "Enterprise Self-Hosted Supabase"
weight: 555
description: Self-host enterprise-grade Supabase with Pigsty, featuring monitoring, high availability, PITR, IaC, and access to 637 packaged PostgreSQL extensions.
module: [SOFTWARE]
categories: [Reference]
---

Pigsty can deploy Supabase on your physical, virtual, or cloud servers with a single command. Self-hosting provides more extensions, performance options, control, and potential cost savings.

> As of August 2026, the [official Supabase self-hosting guide](https://supabase.com/docs/guides/self-hosting) recommends Docker and classifies other implementations as community projects. Pigsty is an independent community integration and is not currently listed on that page.

This tutorial requires basic Linux knowledge. Otherwise, consider using Supabase cloud or plain Docker Compose self-hosting.

The commands below use the matching [**application files**](https://github.com/pgsty/pigsty/tree/main/app/supabase) and [**configuration template**](https://github.com/pgsty/pigsty/blob/main/conf/supabase.yml), with Envoy (`api-gw`) and external PG18 by default.

The template tracks Supabase [`self-hosted/v0.8.6`](https://github.com/supabase/supabase/tree/d65dacdb74d173f73839c98c09d74ddcc88a6502/docker). The commands below are for fresh installations only. For an existing deployment, read the [upgrade procedure](#upgrading-existing-deployments) first and keep your current credentials and encryption keys.

--------

## TL;DR

[Install Pigsty](/docs/deploy/install/) on a [supported Linux host](/docs/deploy/prepare), then configure and deploy it with the `supabase` template.

```bash
cd ~/pigsty
./configure -c supabase -g # Generate credentials for a fresh installation
vi pigsty.yml              # Configure domains, public URLs, and certificates
./deploy.yml               # Standard single-node Pigsty deployment
./docker.yml -l supabase   # Install Docker on the supabase group
./app.yml -l supabase      # Start stateless containers on the supabase group (may be slow)
```

Open Studio through the configured HTTPS portal (default `https://supa.pigsty`). Sign in as `supabase` with `DASHBOARD_PASSWORD` from the inventory. By default the gateway only listens on `127.0.0.1:8000` and public signup is disabled.

![Supabase](/img/pigsty/supabase.webp)

{{< asciinema file="demo/supabase.cast" markers="0:Check,11:Install,43:Config,307:Docker,321:Domain,340:App,350:Verify" theme="solarized-light" speed="1.3" autoplay="true" loop="true" >}}



--------

## Checklist

- [ ] At least one 2-core/4 GB server; 4 cores/8 GB or more is recommended for the full stack
- [ ] Static internal IPv4 address
- [ ] [**Supported Linux distro**](/docs/ref/linux) installed
- [ ] [**Standard Pigsty installation**](/docs/setup/install)
- [ ] Configure DNS, trusted certificates, and public URLs. Back up the generated inventory securely off the host.
- [ ] [**Docker module installed**](/docs/docker), ensure proxy/mirror available
- [ ] Use Pigsty's [`app.yml`](/docs/docker/playbook) to start Supabase


------

## Table of Contents

- [What is Supabase?](#what-is-supabase)
- [Why Self-Host?](#why-self-host)
- [Single-Node Quick Start](#single-node-quick-start)
- [Upgrading Existing Deployments](#upgrading-existing-deployments)
- [Advanced: Security Hardening](#advanced-security-hardening)
- [Advanced: Domain Configuration](#advanced-domain-configuration)
- [Advanced: External Object Storage](#advanced-external-object-storage)
- [Advanced: Using SMTP](#advanced-using-smtp)
- [Advanced: True High Availability](#advanced-true-high-availability)

------

## What is Supabase?

[Supabase](https://supabase.com/) is an open-source Backend as a Service (BaaS) and Firebase alternative. It is widely used for AI agent database and backend services. Supabase adds authentication, messaging, edge functions, and object storage to PostgreSQL. It generates REST APIs from the database schema. Enable `pg_graphql` when you need GraphQL APIs.

Supabase combines backend services to reduce development and infrastructure maintenance work. Developers can focus on database design and the frontend to build applications quickly. Vibe coding can help create the frontend and schema for complete applications.

Supabase is one of the most popular open-source projects in the [PostgreSQL ecosystem](https://ossrank.com/cat/368-postgresql-ecosystem). As of August 2026, its [GitHub repository](https://github.com/supabase/supabase/) has more than 100,000 stars.
Supabase also offers a free hosted tier. The current [Free plan](https://supabase.com/pricing) includes shared CPU, 500 MB of RAM, a 500 MB database quota, and 1 GB of file storage; consult the official page for later changes.

------

## Why Self-Host?

Self-hosting can address cost, functionality, and control requirements.

Costs can rise quickly when data, compute, or availability requirements exceed a managed-service tier. See [Is Cloud Database an IQ Tax?](https://vonng.com/cloud/rds/). Reliable [local enterprise NVMe SSDs](https://vonng.com/cloud/bonus/) have a cost advantage of three to four orders of magnitude over [cloud storage](https://vonng.com/cloud/ebs/). Self-hosting can use this advantage.

**Functionality** is another reason. Multi-tenant security and licensing constraints exclude many PostgreSQL extensions from cloud services. Although [extensions are a core PostgreSQL feature](https://vonng.com/pg/pg-eat-db-world), Supabase promises [more than 50 preconfigured extensions](https://supabase.com/docs/guides/database/extensions). The exact list changes with platform releases. Self-hosting with Pigsty provides up to [**{{< param pgext_count >}}**](/ext/list) ready-to-use extensions.

Self-hosting gives users control and helps avoid vendor lock-in. Supabase aims to provide an open-source Firebase alternative without vendor lock-in, but enterprise self-hosting still requires work. Supabase develops and maintains PostgreSQL extensions. It acquired the Oriole team in 2024 and offers [**OrioleDB**](/docs/pgsql/kernel/orioledb) as an optional Public Alpha. OrioleDB is not the production default or a confirmed replacement for native PostgreSQL. Some Supabase extensions and patched kernels are absent from the official PGDG repository.

Missing packages create a dependency on the supabase/postgres Docker image for self-hosting. Pigsty provides these packages for other deployment methods. The 10 missing Supabase extensions are available as RPM/DEB packages for the `supabase` template matrix. This covers EL 8/9/10, Debian 12/13, and Ubuntu 22.04/24.04/26.04 on x86_64 and aarch64. See [supported Linux distributions](/docs/ref/linux).

| Extension | Description |
|---|---|
| [`pg_graphql`](/ext/e/pg_graphql/) | GraphQL support in PostgreSQL (Rust), provided by PIGSTY, enabled on demand |
| [`pg_jsonschema`](/ext/e/pg_jsonschema/) | JSON Schema validation (Rust), provided by PIGSTY |
| [`wrappers`](/ext/e/wrappers/) | Supabase foreign data wrapper bundle (Rust), provided by PIGSTY |
| [`index_advisor`](/ext/e/index_advisor/) | Query index advisor (SQL), provided by PIGSTY |
| [`pg_net`](/ext/e/pg_net/) | Async non-blocking HTTP/HTTPS requests (C), provided by PIGSTY |
| [`vault`](/ext/e/supabase_vault/) | Store encrypted credentials in Vault (`supabase_vault`, C), provided by PIGSTY (preloaded by default) |
| [`pgjwt`](/ext/e/pgjwt/) | JSON Web Token API implementation (SQL), provided by PIGSTY |
| [`pgsodium`](/ext/e/pgsodium/) | Column encryption extension, provided by PIGSTY (deprecated upstream; replaced by `supabase_vault`) |
| [`supautils`](/ext/e/supautils/) | Security utilities for cloud environments (C), provided by PIGSTY |
| [`pg_plan_filter`](/ext/e/plan_filter/) | Filter queries by execution plan cost (C), provided by PIGSTY |
{.wide .expand}

Supabase deployments [install](/docs/pgsql/ext/install) most extensions by default. [Enable](/docs/pgsql/ext/create) them as needed. Newer templates install the `pg_graphql` package without creating its extension object. For GraphQL APIs, run `CREATE EXTENSION IF NOT EXISTS pg_graphql;` in the target database. The template event trigger rebuilds `graphql_public.graphql` and its permissions.

Pigsty manages the [highly available](/docs/concept/ha/) [PostgreSQL](/docs/pgsql/) and [Silo](/docs/minio/) object storage clusters. It also manages [Docker](/docs/docker/), the [Nginx](/docs/infra/admin/portal) reverse proxy, [domains](/docs/infra/admin/domain), and [HTTPS certificates](/docs/infra/admin/cert). Run any number of stateless Supabase container clusters with Docker Compose. Store their state in external Pigsty-managed database services.

The current template supports PostgreSQL 15–19, with 18 as the default and the maximum on EL8. You can install [**{{< param pgext_count >}}**](/ext/list/) extensions and scale Supabase, PostgreSQL, and Silo independently. You are responsible for operating and securing this infrastructure.


------

## Single-Node Quick Start

Start with single-node deployment. Multi-node high availability is covered later.

[Prepare](/docs/deploy/prepare) a fresh [Linux server](/docs/deploy/prepare), use the Pigsty [`supabase`](/docs/conf/supabase/) configuration template for [standard installation](/docs/setup/install),
then run [`docker.yml`](/docs/docker/playbook#dockeryml) and `app.yml` to start the Supabase containers. Nginx on the same host terminates TLS and redirects HTTP to HTTPS.

```bash
cd ~/pigsty
./configure -c supabase -g # Generate credentials for a fresh installation
vi pigsty.yml              # Configure domains, public URLs, and certificates
./deploy.yml               # Install Pigsty
./docker.yml -l supabase   # Install Docker on the supabase group
./app.yml -l supabase      # Start stateless containers on the supabase group
```

Before running `./deploy.yml`, review the [domain and certificate settings](#advanced-domain-configuration) in `pigsty.yml`. Set `SUPABASE_PUBLIC_URL` to the HTTPS gateway URL, `SITE_URL` to the frontend URL, and `API_EXTERNAL_URL` to the Auth URL including `/auth/v1`. The Silo endpoint also needs working DNS and a matching certificate.

`-g` generates application credentials and encryption keys. Omitting it leaves public demo credentials in place. After deployment, sign in to Studio at `SUPABASE_PUBLIC_URL`. Restrict access to Studio and management routes.

![Supabase](/img/pigsty/supabase.webp)

**Notes:**

- In mainland China, Pigsty uses 1Panel and 1ms DockerHub mirrors by default, which may be slow.
- You can configure your own [proxy](/docs/docker/usage#proxy) and [registry mirror](/docs/docker/usage/#registry-mirrors), then manually pull images with `cd /opt/supabase; make pull`. Before exporting offline images, run `make pull` and then `make save`. The image set depends on the Compose version in use. We also offer expert consulting services including complete offline installation packages.
- The offline bundle includes both Envoy and Kong. Pull both sets of images even when deploying only one gateway.
- The inventory sets `DISABLE_SIGNUP: true` and disables email auto-confirmation, phone signup, and phone auto-confirmation. The standalone demo `.env` still auto-confirms email and phone accounts.




------

## Key Technical Decisions

Here are some key technical decisions for self-hosting Supabase:

**Single-node deployment** does not provide PostgreSQL/Silo high availability. Compared with the official Docker Compose setup, it provides monitoring, extension installation, independent component scaling, and point-in-time recovery.

Pigsty's Supabase template does not start the upstream Compose `db` or `supavisor` containers, and does not use Supabase's bundled connection pooler.
Stateless containers connect directly to the PostgreSQL service managed by Pigsty; the single-node template uses service port `5436` by default, which always routes to the current primary.

Logflare / Analytics uses `_analytics` in the separate `_supabase` database instead of `postgres._analytics` in the application database. This keeps internal tables such as `oban_jobs` and `oban_peers` out of the project database's `public` schema. It prevents Supabase Advisor RLS warnings about those tables. `LOGFLARE_DB` and `LOGFLARE_SCHEMA` control these locations.

The Query Performance page in Supabase Studio accesses `pg_stat_statements` with a `public, extensions` search path.
Pigsty keeps the `pg_stat_statements` extension objects in the `monitor` schema for compatibility with `pg_exporter` and existing monitoring dashboards. The template creates a compatibility view and functions in the `extensions` schema for Studio.

The gateway service `api-gw` runs Envoy `1.39.6` by default. Kong `3.9.5` is available as a transition option. The Studio image tag is `2026.11.30-sha-2135b29`.

<details>
<summary>Gateway selection</summary>

To switch to Kong, run the following command in the deployed `/opt/supabase` directory. Keep the same override files for subsequent starts and upgrades.

```bash
docker compose -f docker-compose.yml -f docker-compose.kong.yml up -d --wait
```

Both gateways publish HTTP through `API_GW_HTTP_PORT`, set to `127.0.0.1:8000` in the inventory. Only Kong also publishes `KONG_HTTPS_PORT`, which defaults to `127.0.0.1:8844`.

</details>

For one server or cloud-hosted servers, Pigsty recommends external S3 instead of local Silo for PostgreSQL backups and Supabase Storage. This supports recovery on an hour scale after single-node failure. Actual RPO depends on the latest recoverable backup, WAL archives, and object-storage availability. The topology does not guarantee a fixed RPO.

For production, Pigsty recommends at least 3-4 nodes with multi-node high availability for Silo and PostgreSQL. This requires more nodes and disks. Update `pigsty.yml` and Supabase configuration to use high-availability endpoints.

Some Supabase features require sending emails, so SMTP service is needed. Unless purely for internal use, production deployments should use SMTP cloud services. Self-hosted mail servers' emails are often marked as spam.

If your service is directly exposed to the public internet, we strongly recommend using real domain names and HTTPS certificates via [Nginx Portal](/docs/infra/admin/portal).

Next, we'll discuss advanced topics for improving Supabase security, availability, and performance beyond single-node deployment.


------

## Upgrading Existing Deployments

Use `app.yml`, `app/supabase/`, `conf/supabase.yml`, and SQL files from the same release. Review the earlier migration steps below if you are upgrading from an older version.

### From 0.8.4 to 0.8.6

**Realtime and Logflare apply one-way migrations at startup.** Schedule downtime and stop writes. Verify that you can restore `postgres`, `_supabase`, Silo or S3 objects, functions, snippets, the inventory, `.env`, certificates, and local overrides. Rehearse on a copy first. Rollback requires the previous images and their matching data and configuration.

1. Merge the new settings into your existing inventory and retain all credentials and encryption keys. Do not rerun `configure -g`, `deploy.yml`, or the fresh-install baseline `files/supabase.sql` during an upgrade.
2. If the gateway and Nginx share a host, set `API_GW_HTTP_PORT` to `"127.0.0.1:8000"` and `KONG_HTTPS_PORT` to `"127.0.0.1:8844"`. Old numeric overrides publish on all interfaces. Update the [Nginx portal](#advanced-domain-configuration) separately. Review the upstream address, HTTPS redirect, and signup policy.
3. Back up custom functions and local changes. Deploy the Compose files, Realtime entrypoint, gateway templates, complete Edge Functions worker, and Vector configuration together. Run `./app.yml -l supabase` for the default Envoy and HS256 stack. For custom overrides, run `./app.yml -l supabase -t app_install,app_config` first. Then start the stack in `/opt/supabase` with your original `-f` combination and wait for readiness.
4. Verify login, PostgREST, Realtime subscriptions, file uploads and downloads, Edge Functions, and Studio logs. The portal and Envoy use 300-second idle timeouts. Check the gateway’s content security policy (CSP) on Storage, REST, and function responses. Signed upload URLs now expire after 7200 seconds by default. Set `UPLOAD_SIGNED_URL_EXPIRATION_TIME: 60` to keep the old window.

The [template upgrade notes](https://github.com/pgsty/pigsty/tree/main/app/supabase#existing-deployments) cover isolated migration and restore tests for Realtime `v2.148.3 → v2.177.1` and Logflare `1.50.15 → 1.56.0` on PostgreSQL 18.7. Rehearse your full stack separately.

<details>
<summary>0.8.4 upgrade notes: security updates, one-way Storage migration, and Edge Functions</summary>

`self-hosted/v0.8.4` is a security update. It fixes Storage signed resumable (TUS) upload URLs that bypass RLS, a multipart-upload denial of service, and replayable presigned URLs. It also fixes forged Realtime broadcasts and cross-tenant channel access, and includes security fixes for Envoy, imgproxy, and Edge Runtime.

**Back up the database first.** Storage `v1.89.12` runs one-way migrations on the `storage` schema at startup. After that, rolling back to Storage `v1.74.0` makes every upload fail. Check `pig pb info` for a recent recoverable backup before you recreate the containers. If the instance ever ran Storage `v1.72.0`-`v1.72.3` through a manually pinned image, apply the fix from [storage#1394](https://github.com/supabase/storage/issues/1394) first.

No SQL changes are required on existing databases: upstream `docker/volumes/db/` and the bundled `supabase/postgres` image are identical in 0.8.2 and 0.8.4, and Auth, Storage, and Realtime apply their own schema migrations at startup. Fresh installs now preload `supabase_vault` (`0.3.2+`) via `/pg/bin/pg-getkey` instead of `pgsodium`, while existing clusters running `pgsodium` require no database extension changes for `0.8.4`. Databases that have not reached 0.8.2 still need the 0.8.2 steps below first.

Review these behavior changes:

- The gateway no longer answers preflights or adds CORS headers on `/functions/v1/`. Edge Functions called from a browser must [handle CORS](https://supabase.com/docs/guides/functions/cors) themselves. Both gateways translate `sb_` publishable/secret keys on this route.
- `FUNCTIONS_MEMORY_LIMIT` (default `2g`) limits the functions container. Workers share that memory, with up to 256 MiB per worker. In 0.8.4 the request idle timeout was 150 seconds and the Pigsty portal read timeout was 120 seconds.
- The bare `/.well-known/oauth-authorization-server` route is removed. Use `/.well-known/oauth-authorization-server/auth/v1`, or the `/auth/v1/.well-known/oauth-authorization-server` and `/auth/v1/.well-known/openid-configuration` routes, which no longer require an API key.
- Realtime runs as UID 65534. Mounted files must be readable by that user. Postgres Changes subscriptions match schema and table names exactly.
- Version 0.8.4 used Logflare `1.50.15`. Follow the steps above for the analytics database migration in 0.8.6.

The service names are unchanged. Update the files, then recreate the stack with the same Compose override combination. See the [template upgrade notes](https://github.com/pgsty/pigsty/tree/main/app/supabase#existing-deployments) for the complete list.

</details>

<details>
<summary>0.8.2 upgrade notes: gateway, JWT settings, and authorization</summary>

Back up PostgreSQL, object storage, and application volumes, and review local customizations before upgrading. The old gateway service was named `kong`; the new service is `api-gw`. **Before replacing the old Compose files**, run `docker compose down` in the old application directory, without `-v`. This stops the old gateway and releases its ports while preserving volumes and external data. Running only `up -d` with the new files can leave the old `kong` container behind and cause port or container-name conflicts.

`files/supabase.sql` is a fresh-install baseline. **Do not replay it over an existing database.** Updating containers alone does not apply new SQL grants or remove old database settings. Version `0.8.2` removes the SQL-visible `app.settings.jwt_secret` and PostgREST's `PGRST_APP_SETTINGS_JWT_SECRET`. Application-level JWT verification settings and `app.settings.jwt_exp` remain in place.

First review custom SQL functions that depend on `current_setting('app.settings.jwt_secret')`. If they still need a signing key, migrate them to a restricted Vault secret as described in the [upstream migration guidance](https://github.com/supabase/supabase/pull/45003). Allow only the function owner to read it, and avoid exposing the decrypted key through a public RPC.

After preparing matching files, dependencies, and backups, connect as a database administrator and run the narrow SQL migration below (it does not upgrade the application on its own):

```bash
psql -X -v ON_ERROR_STOP=1 -d '<target-supabase-database>' <<'SQL'
BEGIN;
DO $$
BEGIN
    EXECUTE format('ALTER DATABASE %I RESET "app.settings.jwt_secret"', current_database());
END
$$;
GRANT USAGE ON SCHEMA extensions TO supabase_functions_admin;
COMMIT;
SQL
```

This migration resets only the old database-level secret setting in the current database and grants the webhook owner `supabase_functions_admin` `USAGE` on the `extensions` schema. It preserves JWT expiration and existing data. Also remove the old parameter from the deployment inventory, update Compose, and recreate PostgREST. If you injected the same secret through `ALTER ROLE`, server settings, or session SQL, review and remove those sources separately. Existing connections may retain the old value. Reconnect and verify as an ordinary application role in a new session without printing the secret:

```sql
SELECT nullif(current_setting('app.settings.jwt_secret', true), '') IS NULL
       AS jwt_secret_removed;
SELECT has_schema_privilege('supabase_functions_admin', 'extensions', 'USAGE')
       AS webhook_extensions_usage;
```

For older deployments, also check that `supabase_storage_admin` has `CREATE` on the target database and that the upstream [2026-07-30 pg_cron privilege migration](https://github.com/supabase/postgres/blob/develop/migrations/db/migrations/20260730000000_revoke_trigger_on_cron_tables_from_postgres.sql) has been applied. See the [template upgrade notes](https://github.com/pgsty/pigsty/tree/main/app/supabase#existing-deployments) for the checks and remedies. Fresh-install and same-version container recreation tests do not replace an upgrade rehearsal for an existing application database.

</details>


------

## Advanced: Security Hardening

**Pigsty Components**

For a new installation, run `./configure -c supabase -g`. The generated mode-`0600` `pigsty.yml` contains database passwords, Silo and S3 credentials, the [`pg_secret_key`](/docs/pgsql/param/#pg_secret_key), and pgBackRest encryption passwords. Back it up off the host. Keep the original Vault root key and backup passwords for as long as the encrypted data exists.

Several roles share `POSTGRES_PASSWORD`, including the `supabase_admin` superuser. Use a dedicated cluster and narrow HBA rules to the actual container subnets. Vector has access to the Docker socket, which grants control over the host even when mounted read-only. Run only trusted function code.

**Supabase Keys**

`-g` generates the signing secret and two five-year JWTs for the default HS256 mode, along with Studio, Realtime, and Logflare credentials. Plan rotation before expiry. Keep `SERVICE_ROLE_KEY` out of browser clients.

- [`JWT_SECRET`](/docs/conf/supabase/): JWT signing key, at least 32 characters
- [`ANON_KEY`](/docs/conf/supabase/): Anonymous user JWT credential
- [`SERVICE_ROLE_KEY`](/docs/conf/supabase/): Service role JWT credential
- [`SUPABASE_PUBLISHABLE_KEY`](/docs/conf/supabase/) / [`SUPABASE_SECRET_KEY`](/docs/conf/supabase/): New opaque API keys, can be left empty if not enabled
- [`JWT_KEYS`](/docs/conf/supabase/) / [`JWT_JWKS`](/docs/conf/supabase/): Asymmetric JWT keys and JWKS, can be left empty if not enabled
- [`ANON_KEY_ASYMMETRIC`](/docs/conf/supabase/) / [`SERVICE_ROLE_KEY_ASYMMETRIC`](/docs/conf/supabase/): Asymmetric signing JWTs, can be left empty if not enabled
- [`PG_META_CRYPTO_KEY`](/docs/conf/supabase/): PostgreSQL Meta service encryption key, at least 32 characters
- [`SECRET_KEY_BASE`](/docs/conf/supabase/): Random secret used by Realtime
- [`REALTIME_DB_ENC_KEY`](/docs/conf/supabase/): Realtime database encryption key
- [`DASHBOARD_USERNAME`](/docs/conf/supabase/): Supabase Studio web UI default username, default `supabase`
- [`DASHBOARD_PASSWORD`](/docs/conf/supabase/) is the Studio password generated by `-g`.
- [`LOGFLARE_PUBLIC_ACCESS_TOKEN`](/docs/conf/supabase/): Logflare public access token, at least 32 random characters
- [`LOGFLARE_PRIVATE_ACCESS_TOKEN`](/docs/conf/supabase/): Logflare private access token, at least 32 random characters
- [`LOGFLARE_DB`](/docs/conf/supabase/) / [`LOGFLARE_SCHEMA`](/docs/conf/supabase/): Internal database and schema used by Logflare / Analytics, defaulting to `_supabase` / `_analytics`

For manual configuration, check the dependencies in the [Supabase configuration guide](https://supabase.com/docs/guides/self-hosting/docker#generate-api-keys).

- Sign `ANON_KEY` and `SERVICE_ROLE_KEY` with the same random `JWT_SECRET`. Update all three together.
- If you use newer opaque API keys or asymmetric JWTs, also generate and fill `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `JWT_KEYS`, `JWT_JWKS`, and the corresponding asymmetric `ANON_KEY` / `SERVICE_ROLE_KEY`.
- Specify a random string of at least 32 characters for `PG_META_CRYPTO_KEY` to encrypt Studio UI and meta service interactions.
- `SECRET_KEY_BASE` must be at least 64 characters; `REALTIME_DB_ENC_KEY` must be exactly 16 characters.
- Generate separate random credentials for `S3_PROTOCOL_ACCESS_KEY_ID` and `S3_PROTOCOL_ACCESS_KEY_SECRET`; do not reuse an object-storage administrator password.
- If using different PostgreSQL business user passwords, modify [`POSTGRES_PASSWORD`](/docs/conf/supabase/) accordingly.
- If your object storage uses different passwords, modify [`S3_ACCESS_KEY`](/docs/conf/supabase/) and [`S3_SECRET_KEY`](/docs/conf/supabase/) accordingly.
- `FUNCTIONS_VERIFY_JWT` defaults to `false`. Enable verification or enforce authorization in each function before exposing Edge Functions. Test browser preflight requests and webhooks.
- Keep the `/auth/v1` suffix in `API_EXTERNAL_URL`, for example `https://supa.pigsty.io/auth/v1`. Set `SITE_URL` to the frontend URL and `SUPABASE_PUBLIC_URL` to the gateway root.
- The current template defaults [`PGRST_DB_SCHEMAS`](/docs/conf/supabase/) to `public,graphql_public`; the `storage` schema is used by the Storage API and is no longer exposed through PostgREST by default.

To enable asymmetric authentication, configure `JWT_KEYS`, `JWT_JWKS`, and all four opaque/asymmetric API-key variables together, then enable the corresponding Compose override. Without the override, the default remains HS256:

```bash
docker compose -f docker-compose.yml -f docker-compose.asymmetric.yml up -d
```

If you also use Kong, insert `-f docker-compose.kong.yml` before `-f docker-compose.asymmetric.yml`. Edge Functions receive `JWT_JWKS` through `SUPABASE_JWKS` and fall back to HS256 when it is empty. Update the [complete Functions directory](https://github.com/supabase/supabase/tree/d65dacdb74d173f73839c98c09d74ddcc88a6502/docker/volumes/functions), including the worker, logging and event modules, and shared `deno.jsonc` import map. Preserve your custom functions.

After changing Supabase credentials, update configuration and recreate the containers. The commands below and later startup examples without Compose overrides apply only to the default **Envoy + HS256** stack:

```bash
./app.yml -l supabase -t app_config,app_launch   # Using playbook
cd /opt/supabase; make up            # Manual execution
```

For Kong or asymmetric JWTs, first update configuration with `./app.yml -l supabase -t app_config`, then enter `/opt/supabase` and run `up -d` with the same `-f` file combination shown above to retain the gateway and JWT overrides.


------

## Advanced: Domain Configuration

The gateway binds only to loopback by default. Point your domain to the Nginx host. Replace `supa.pigsty` in `infra_portal`, `node_etc_hosts`, and the application URLs. Configure a certificate that clients trust.

The example below assumes that Nginx shares the gateway host and terminates client TLS directly. If another proxy terminates TLS first, review the [forwarding header settings](/docs/infra/admin/portal/).

For a single host using public certificates, run the following commands after updating the inventory.

```bash
make cert       # Request a public HTTPS certificate with lego (single-node deployment)
./app.yml -l supabase -t app_config,app_launch  # Reload Supabase configuration
```

The modified configuration should look like:

```yaml
all:
  vars:
    acme_sign: true                   # Request public certificates during deployment
    infra_portal:
      home: { domain: i.pigsty.io }   # Replace with your domain!
      supa:
        domain: supa.pigsty.io        # Replace with your public domain for automatic enrollment.
        endpoint: "127.0.0.1:8000"
        enforce_https: true
        overwrite_forwarded_headers: true
        proxy_read_timeout: 300
        websocket: true

  children:
    supabase:
      vars:
        apps:
          supabase:                                         # Supabase app definition
            conf:                                           # Override /opt/supabase/.env
              API_GW_HTTP_PORT: "127.0.0.1:8000"
              KONG_HTTPS_PORT: "127.0.0.1:8844"
              SITE_URL: https://supa.pigsty.io              # <------- Change to your external domain name
              API_EXTERNAL_URL: https://supa.pigsty.io/auth/v1 # <--- Auth external URL; keep /auth/v1
              SUPABASE_PUBLIC_URL: https://supa.pigsty.io   # <------- Don't forget to set this in infra_portal!
```

For complete domain/HTTPS configuration, see [Certificate Management](/docs/infra/admin/cert). You can also use Pigsty's built-in local static resolution and self-signed HTTPS certificates as fallback.




------

## Advanced: External Object Storage

You can use S3 or S3-compatible services for PostgreSQL backups and Supabase object storage. Here we use Alibaba Cloud OSS as an example.

> Pigsty provides a [`terraform/spec/aliyun-s3.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aliyun-s3.tf) template for provisioning a server and OSS bucket on Alibaba Cloud.

First, modify the S3 configuration in `all.children.supabase.vars.apps.supabase.conf` to point to Alibaba Cloud OSS:

```yaml
# if using s3/minio as file storage
GLOBAL_S3_BUCKET: pigsty-supa              # Bucket actually used by Supabase Storage
S3_ENDPOINT: https://oss-cn-beijing.aliyuncs.com
S3_ACCESS_KEY: <your_access_key>
S3_SECRET_KEY: <your_secret_key>
S3_FORCE_PATH_STYLE: false                 # Alibaba Cloud OSS uses host-style URIs
REGION: oss-cn-beijing                     # Region actually used by Supabase Storage
STORAGE_TENANT_ID: pigsty                  # Supabase Storage tenant id
S3_PROTOCOL_ACCESS_KEY_ID: <independent_access_key>
S3_PROTOCOL_ACCESS_KEY_SECRET: <independent_secret_key>
```

Reload Supabase configuration:

```bash
./app.yml -l supabase -t app_config,app_launch
```

You can also use S3 as PostgreSQL backup repository. Add an `aliyun` backup repository definition in `all.vars.pgbackrest_repo`:

```yaml
all:
  vars:
    pgbackrest_method: aliyun          # pgbackrest backup method: local,minio,[user-defined repos...]
    pgbackrest_repo:                   # pgbackrest backup repo: https://pgbackrest.org/configuration.html#section-repository
      aliyun:                          # Define new backup repo 'aliyun'
        type: s3                       # Alibaba Cloud OSS is S3-compatible
        s3_endpoint: oss-cn-beijing-internal.aliyuncs.com
        s3_region: oss-cn-beijing
        s3_bucket: pigsty-oss
        s3_key: xxxxxxxxxxxxxx
        s3_key_secret: xxxxxxxx
        s3_uri_style: host
        path: /pgbackrest
        bundle: y                         # bundle small files into a single file
        bundle_limit: 20MiB               # Limit for file bundles, 20MiB for object storage
        bundle_size: 128MiB               # Target size for file bundles, 128MiB for object storage
        cipher_type: aes-256-cbc          # enable AES encryption for remote backup repo
        cipher_pass: pgBackRest.MyPass    # Set encryption password for pgBackRest backup repo
        retention_full_type: time         # retain full backups by time in this S3 repository
        retention_full: 14                # keep full backup for the last 14 days
```

Select `aliyun` with `all.vars.pgbackrest_method`. Check the current backup and run check mode first. After explicit authorization, regenerate pgBackRest configuration on the named cluster, initialize the stanza, and create a new full recovery point:

```bash
pig pb info
./pgsql.yml -t pg_backup -l pg-meta
pg-backup full
```

The new repository does not automatically receive old backups. A recovery-window gap remains until its first full backup succeeds. See [Switching Repositories](/docs/pgsql/backup/repository/#switch-repositories) for the complete procedure.



------

## Advanced: Using SMTP

Public signup is disabled by default. To allow email registration, configure SMTP and an allowlist of redirect URLs before setting `DISABLE_SIGNUP` to `false`. Keep `ENABLE_EMAIL_AUTOCONFIRM: false` and test delivery of confirmation messages. Phone signup requires a separate SMS provider.

```yaml
all:
  children:
    supabase:        # supa group
      vars:          # supa group vars
        apps:        # supa group app list
          supabase:  # the supabase app
            conf:    # the supabase app conf entries
              SMTP_HOST: smtpdm.aliyun.com
              SMTP_PORT: 80
              SMTP_USER: no_reply@mail.your.domain.com
              SMTP_PASS: your_email_user_password
              SMTP_SENDER_NAME: MySupabase
              SMTP_ADMIN_EMAIL: adminxxx@mail.your.domain.com
              ENABLE_ANONYMOUS_USERS: false
```

Reload the configuration with `./app.yml -l supabase -t app_config,app_launch`.


------

## Advanced: True High Availability

These steps provide a single-node Supabase setup with a public domain, HTTPS, SMTP, PITR backups, monitoring, and IaC. It can use {{< param pgext_count >}} PostgreSQL extensions. See other Pigsty documentation for high availability. Hands-on Supabase self-hosting consulting is available for $400 USD.

Single-node RTO/RPO depends on external object storage for recovery. After node failure, redeploy Supabase on a new node and restore from external S3 backups. This provides an hour-scale [recovery fallback](/docs/pgsql/backup). RPO depends on actual backups and WAL archives and must be verified with restore drills. “MB-level” is not a fixed guarantee.

For RTO below 30 seconds with acknowledged transactions preserved, use [multiple nodes](/docs/deploy/install). Explicitly select the `fast` RTO preset and `crit.yml` strict-synchronous policy. Validate them with failure drills. The default `norm` preset targets RTO below 45 seconds. Asynchronous replication does not promise RPO=0:

- [ETCD](/docs/etcd/): DCS needs three or more nodes to tolerate one node failure.
- [PGSQL](/docs/pgsql/): PostgreSQL synchronous commit (no data loss) mode recommends at least three nodes.
- [INFRA](/docs/infra/): Monitoring infrastructure failure has less impact; production recommends dual replicas.
- Deploy multiple Supabase instances and test their availability separately. Realtime generates a fresh Erlang cookie on each start. Clustering requires a shared `RELEASE_COOKIE`, node discovery, and network configuration.

In this case, you also need to modify PostgreSQL and Silo endpoints to use DNS / L2 VIP / HAProxy [high availability endpoints](/docs/pgsql/service#access-service).
For these parts, follow the documentation for each Pigsty module.
Reference [`conf/ha/trio.yml`](https://github.com/pgsty/pigsty/blob/main/conf/ha/trio.yml) and [`conf/ha/safe.yml`](https://github.com/pgsty/pigsty/blob/main/conf/ha/safe.yml) for upgrading to three or more nodes.
