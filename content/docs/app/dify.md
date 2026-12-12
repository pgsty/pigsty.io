---
title: 'Dify: AI Workflow Platform'
weight: 565
date: 2024-06-23
description: Self-host Dify with Pigsty, external PostgreSQL, pgvector, and Redis storage.
module: [SOFTWARE]
categories: [Reference]
---

[**Dify**](https://dify.ai/) is an open-source platform for developing generative AI and LLM applications. It supports agent creation, AI workflows, RAG retrieval, and model management. These features help users build and operate generative AI applications.

Pigsty supports self-hosted Dify with single-command deployment. Critical state resides in externally managed PostgreSQL. You can use pgvector in the same PostgreSQL instance as the vector database to simplify deployment.

- [Quick Start](#quick-start)
- [Why Self-Host](#why-self-host)
- [Installation](#installation)
- [Configuration](#configuration)
- [Checklist](#checklist)
- [Domain and SSL](#domain-and-ssl)
- [Upgrading](#upgrading)
- [File Backup](#file-backup)

> The v4.7.0 template uses Dify `1.20.0`, plugin daemon `0.6.15-local`, and code execution sandbox `0.2.15`. The API and Socket.IO handshake passed the 2026-11-30 startup check on amd64 with PostgreSQL 18.7.

------

## Quick Start

On a fresh x86_64 or ARM64 host running a [supported Linux distribution](/docs/deploy/prepare/), [install Pigsty](/docs/deploy/install/) and run the following commands.

```bash
cd ~/pigsty
./bootstrap                # Install Pigsty dependencies
./configure -c app/dify    # Use Dify configuration template
vi pigsty.yml              # Edit passwords, domains, keys, etc.

./deploy.yml               # Install Pigsty
./docker.yml               # Install Docker and Compose
./app.yml                  # Install Dify
```

Dify listens on port `5001` by default. Access `http://<ip>:5001` in your browser and set up your initial user credentials to log in.

After Dify starts, install extensions and configure system models to begin using it.

------

## Why Self-Host

Data security is a primary reason to self-host Dify. Dify's Docker Compose template uses basic database images. It lacks enterprise features such as high availability, disaster recovery, monitoring, IaC, and PITR.

Pigsty provides declarative Dify deployment and image mirrors for access in China. The template places PostgreSQL and pgvector under Pigsty management. It deploys Compose Redis, VictoriaMetrics/Grafana monitoring, and an Nginx reverse proxy. After public DNS, ports, and ACME are configured, it can request a Let's Encrypt certificate. Files use `DIFY_DATA` (`/data/dify`) by default, with optional Silo/S3 object storage.

The template places PostgreSQL/pgvector in an externally managed Pigsty database. API files and plugin data use `DIFY_DATA`, which defaults to `/data/dify`. Compose Redis data remains in `/data/dify/redis/data`. Sandbox dependencies and Certbot data also use `/opt/dify/volumes/`. The Agent local sandbox also stores `/home/dify` and `/workspace` in separate named volumes. Backups must include these volumes as well as the database and host directories.

------

## Installation

Start with a single-node Dify deployment. Production high-availability deployment is covered later.

First, use Pigsty's [standard installation process](/docs/setup/install) to install the PostgreSQL instance required by Dify:

```bash
cd ~/pigsty
./bootstrap               # Prepare Pigsty dependencies
./configure -c app/dify   # Use Dify application template
vi pigsty.yml             # Edit configuration file, modify domains and passwords
./deploy.yml              # Install Pigsty and various databases
```

The `./configure -c app/dify` command generates configuration from [`conf/app/dify.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/dify.yml) and your current environment. Edit passwords, domains, and other required settings in `pigsty.yml`. Then run `./deploy.yml` to perform the standard installation.

Next, run [`docker.yml`](https://github.com/pgsty/pigsty/blob/main/docker.yml) to install Docker and Docker Compose, then use [`app.yml`](https://github.com/pgsty/pigsty/blob/main/app.yml) to complete Dify deployment:

```bash
./docker.yml -l dify      # Install Docker and Docker Compose on Dify nodes
./app.yml -l dify         # Deploy Dify application components with Docker
```

You can access the Dify Web admin interface at `http://<your_ip_address>:5001` on your local network.

The first login will prompt you to set up default username, email, and password.

You can also use the locally resolved placeholder domain `dify.pigsty`, or follow the configuration below to use a real domain with an HTTPS certificate.

------

## Configuration

When you run `./configure -c app/dify`, Pigsty generates the configuration from [`conf/app/dify.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/dify.yml) and the current environment. The complete template follows:

{{< include file="/docs/conf/yaml/app/dify.yml" code=true lang="yaml" >}}

The plugin debugging port binds to `127.0.0.1:5003` by default. For remote debugging, set `PLUGIN_DEBUGGING_BIND_IP` to a trusted interface address in `apps.dify.conf`. Keep `EXPOSE_PLUGIN_DEBUGGING_PORT` numeric and set the hostname advertised to clients with `EXPOSE_PLUGIN_DEBUGGING_HOST`.

------

## Checklist

Check these configuration items:

- Hardware/Software: [Prepare required machine resources](/docs/deploy/prepare): Linux `x86_64/arm64` server, fresh installation of a [mainstream Linux OS](/docs/deploy/prepare)
- Network/Permissions: [SSH](/docs/deploy/admin/#ssh) passwordless login access, user with [sudo privileges without password](/docs/deploy/admin/#user)
- Ensure the machine has a static IPv4 network address on the internal network and can access the internet
- If accessing via public network, ensure you have a domain pointing to the node's **public IP address**
- Ensure you use the `app/dify` configuration template and modify parameters as needed
  - `configure -c app/dify`, enter the node's internal primary IP address, or specify via `-i <primary_ip>` command line parameter
- In production, change every example password, application secret, and database credential. [Required]
  - [`grafana_admin_password`](/docs/infra/param/#grafana_admin_password): `pigsty`, Grafana admin password
  - [`pg_admin_password`](/docs/pgsql/param/#pg_admin_password): `DBUser.DBA`, PG superuser password
  - [`pg_monitor_password`](/docs/pgsql/param/#pg_monitor_password): `DBUser.Monitor`, PG monitoring user password
  - [`pg_replication_password`](/docs/pgsql/param/#pg_replication_password): `DBUser.Replicator`, PG replication user password
  - [`patroni_password`](/docs/pgsql/param/#patroni_password): `Patroni.API`, Patroni HA component password
  - [`haproxy_admin_password`](/docs/node/param/#haproxy_admin_password): `pigsty`, Load balancer admin password
- Change the PostgreSQL business user password and the application settings that use it.
  - Default username `dify` and password `difyai123456` are generated by Pigsty for Dify; modify according to your needs
  - In the Dify configuration block, modify `DB_USERNAME`, `DB_PASSWORD`, `PGVECTOR_USER`, `PGVECTOR_PASSWORD` accordingly
- Change Dify's default encryption key.
  - You can randomly generate a password string with `openssl rand -base64 42` and fill in the `SECRET_KEY` parameter
  - Also replace the three Agent development secrets: `DIFY_AGENT_API_TOKEN`, `DIFY_AGENT_SERVER_SECRET_KEY`, and `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN`. Generate independent random values; use the format produced by `secrets.token_urlsafe(32)` for the server secret.
  - Since Dify 1.18, the local Agent sandbox refuses to start with a blank `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN`. Generate it with `openssl rand -hex 32` and keep the same value across upgrades.
- Change the domain used by Dify.
  - Replace placeholder domain `dify.pigsty` with your actual domain, e.g., `dify.pigsty.io`
  - You can use `sed -ie 's/dify.pigsty/dify.pigsty.io/g' pigsty.yml` to modify Dify's domain

------

## Domain and SSL

To use a real domain with HTTPS, update these settings in `pigsty.yml`:

- The `dify` domain in the [`infra_portal`](/docs/infra/param/#infra_portal) parameter
- Configure Dify's `NGINX_SERVER_NAME` parameter to specify your actual domain

```yaml
all:
  children:                            # Cluster definitions
    dify:                              # Dify group
      vars:                            # Dify group variables
        apps:                          # Application configuration
          dify:                        # Dify application definition
            conf:                      # Dify application configuration
              NGINX_SERVER_NAME: dify.pigsty

  vars:                                # Global parameters
    #acme_sign: true                   # Request public certificates during deployment
    infra_portal:                      # Configure Nginx servers
      dify:                            # Dify server definition
        domain: dify.pigsty            # Replace with your public domain.
        endpoint: "10.10.10.10:5001"   # Specify Dify's IP and port here (auto-configured by default)
        websocket: true                # Dify requires websocket enabled
```

Public domain names enroll in ACME automatically. Once DNS and TCP port 80 reach the signing node, request the certificate.

```bash
# A single-node deployment can use make cert. With multiple INFRA nodes, select the HTTP-01 responder.
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true
```

Run the `app.yml` playbook to redeploy Dify service for the `NGINX_SERVER_NAME` configuration to take effect:

```bash
./app.yml -l dify -t app_config,app_launch
```

------

## Upgrading

The template stays on `1.20.0`. In a `1.21.0` test on PostgreSQL 18.7, migrations and API startup succeeded, but the human-input timeout task failed every minute because `form_id` (`varchar`) and `id` (`uuid`) have incompatible types. Verify that scheduled task in staging before upgrading. Restore a matching backup before rolling back a migrated instance.

Before upgrading, verify the PostgreSQL backup and back up the files and named volumes listed below. With `MIGRATION_ENABLED=true`, the API container runs database migrations at startup. After updating configuration, pulling the new images, and recreating the API container, confirm that it runs the new version before invoking migrations explicitly:

```bash
docker compose exec api flask db upgrade
```

**Upgrading from 1.19.0 to 1.20.0**

Use the matching Compose file to update the API, workers, Beat, web, Agent backend, and Agent local sandbox to `1.20.0` together. The code execution sandbox uses `0.2.15` and the plugin daemon uses `0.6.15-local`. The template supplies the web URL settings, removes the retired `EXPERIMENTAL_ENABLE_VINEXT` setting, and disables DeepEval telemetry by default. Verify a recent PostgreSQL backup and back up `/data/dify`, `/opt/dify/.env`, `/opt/dify/volumes`, and the two Agent sandbox named volumes. Stage the updated files with `./app.yml -l dify -t app_install,app_config`, optionally pre-pull images in `/opt/dify`, stop the running stack with `docker compose stop -t -1`, then rerun `./app.yml -l dify` to deploy `1.20.0` and `0.6.15-local`. Upgrades crossing 1.18 or 1.19 also need the migrations below. See the [Dify 1.20.0 release notes](https://github.com/langgenius/dify/releases/tag/1.20.0).

**Upgrading from 1.17.x to 1.19.0 (and 1.20.0).** Dify 1.19.0 (and the current 1.20.0 template) includes the 1.18.0 changes. Read the upgrade guides in the [1.18.0](https://github.com/langgenius/dify/releases/tag/1.18.0), [1.19.0](https://github.com/langgenius/dify/releases/tag/1.19.0), and [1.20.0](https://github.com/langgenius/dify/releases/tag/1.20.0) release notes. For this template:

- API, worker, Beat, web, Agent backend, and local sandbox must run the same coordinated stack version (`1.20.0` with plugin daemon `0.6.15-local` in the current template; `1.19.0` used `0.6.14-local`). The Agent backend uses a new run protocol, and older Agent runtimes cannot read session snapshots saved by 1.18 and later. Use a maintenance window: stop the old stack in `/opt/dify` with `docker compose stop -t -1`, then rerun `./app.yml -l dify`. Keep overrides in `apps.dify.conf`, because `app.yml` rewrites `/opt/dify/.env` from the template.
- Plugin daemon 0.6.12 and later run as the non-root `dify` user (uid 1001). The template's `init_permissions` service now also changes `/data/dify/plugin_daemon` to `1001:1001` once (recorded by a `.init_permissions` flag file there) before `plugin_daemon` starts; otherwise plugin installation fails with `permission denied`. The first start after upgrading can take a while on large plugin directories.
- The local sandbox now starts with `--require-auth-token`. Compose passes the same `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` value from `.env` to `agent_backend` and `local_sandbox`; it must not be blank. Keep an existing value unchanged.
- The template does not set `PASSWORD_PEPPER`. Leave it unset on existing installations: setting, changing, or removing it invalidates all stored password hashes.
- The bundled Nginx now replaces `X-Forwarded-For` with `$remote_addr`, and `api`/`api_websocket` default to `RESPECT_XFORWARD_HEADERS_ENABLED=true`. Behind Pigsty's portal Nginx, all visitors share the proxy's address for rate limiting unless you add an `nginx/conf.d/real-ip.conf` that trusts only that proxy with `set_real_ip_from`. Never trust `0.0.0.0/0`; set `RESPECT_XFORWARD_HEADERS_ENABLED: false` to opt out.
- New tracing tasks use the `ops_trace_v2` queue (`OPS_TRACE_QUEUE` application default). API, worker, and Beat share the same `.env`, so they agree. Custom `CELERY_QUEUES` or `CELERY_WORKER_QUEUES` lists must include `ops_trace_v2`, `human_input_delivery`, and `human_input_contact_sync`.
- Migrations run from 1.17.1 to `b9d3f7a5c102` (1.18.0) and then to `53c10126d551` (1.19.0). Several PostgreSQL indexes are built `CONCURRENTLY`, scanning large tables such as `workflow_runs` and `message_files`. If an index build is interrupted, confirm that no build is still running, drop only the invalid index with `DROP INDEX CONCURRENTLY`, and rerun `flask db upgrade`; never drop a healthy index. Revision `53c10126d551` deletes duplicate tracing configurations; a downgrade does not restore them.
- App exports now use `.ifpkg` package format v2, which older Dify installations may reject. v1 imports and explicit YAML export remain available.
- The Beta KnowledgeFS (Agent Knowledge Base) integration is not included. It requires a separate service and database and an amd64-only image. See the upstream [KnowledgeFS guide](https://github.com/langgenius/dify/blob/1.19.0/docker/README.md#enable-the-knowledgefs-integration) to add it with a Compose override.
- Upstream Compose now splits settings into `envs/**/*.defaults` and requires Compose 2.35.0 or later for that layout. Pigsty keeps a single `.env` generated from `apps.dify.conf` and does not use `envs/`.

Dify 1.17.1 includes the pre-1.15 legacy model type migration in this process. The separate `flask data-migrate legacy-model-types` command is no longer needed. Deployments upgrading from before 1.15 that have not completed the plugin auto-upgrade backfill must still run it once:

```bash
docker compose exec api flask backfill-plugin-auto-upgrade
```

When upgrading from 1.16, rename `EDITION` to `DEPLOYMENT_EDITION`, `DIFY_AGENT_SHELLCTL_AUTH_TOKEN` to `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN`, `DIFY_AGENT_SHELLCTL_ENTRYPOINT` to `DIFY_AGENT_LOCAL_SANDBOX_ENDPOINT`, and `AGENT_BACKEND_RUN_TIMEOUT_SECONDS` to `DIFY_AGENT_RUN_TIMEOUT_SECONDS` in deployment overrides. Use `DIFY_AGENT_RUNTIME_BACKEND=local` for the bundled self-hosted sandbox.

Version 1.17.1 fixes document extraction, Human Input workflows, collaboration, and Agent behavior. Re-import CSV, Notion, and XLS documents that were previously extracted incorrectly; replacing the image does not repair indexed text. See the [1.17.1 release notes](https://github.com/langgenius/dify/releases/tag/1.17.1).

The Agent feature remains Beta and should be exposed only to trusted users. `SSRF_PROXY_ALLOW_PRIVATE_IPS` and `SSRF_PROXY_ALLOW_PRIVATE_DOMAINS` apply to both workflow and Agent proxies. Leave them empty for the default private-network deny policy. Explicitly allowlisting `api`, `agent_backend`, or a network covering their addresses also allows their other ordinary paths; use precise targets. The Agent shellctl control network still permits direct access from the local sandbox to `agent_backend`.

------

## File Backup

Use `restic` to back up Dify file state. Include at least `/data/dify`, `/opt/dify/.env`, and `/opt/dify/volumes/`. The last directory contains Sandbox dependencies and any Certbot data, while Compose Redis data is stored under `/data/dify/redis/data`. Back up PostgreSQL separately with Pigsty/pgBackRest. Also back up the `dify_agent_local_sandbox_home` and `dify_agent_local_sandbox_workspace` named volumes, whose actual names include the Compose project prefix. The Restic commands below do not include these two volumes.

```bash
export RESTIC_REPOSITORY=/data/backups/dify   # Specify dify backup directory
export RESTIC_PASSWORD=some-strong-password   # Specify backup encryption password
mkdir -p ${RESTIC_REPOSITORY}                 # Create dify backup directory
restic init
```

After creating the Restic backup repository, you can backup Dify with:

```bash
export RESTIC_REPOSITORY=/data/backups/dify   # Specify dify backup directory
export RESTIC_PASSWORD=some-strong-password   # Specify backup encryption password

restic backup /data/dify /opt/dify/.env /opt/dify/volumes
restic snapshots                              # View backup snapshot list
restic restore 0b11f778 --target /tmp/dify-restore  # Restore to a temporary directory first, verify, then copy back
restic check                                  # Periodically check repository integrity
```

Another option is to place `/data/dify` on a shared filesystem managed by the [`JUICE`](/docs/juice/) module. File data can live in Silo/S3 or in a PostgreSQL `jfs_blob` table; the latter is not PostgreSQL large-object storage.

To store JuiceFS metadata and file data in PostgreSQL, declare a dedicated database and least-privilege user in `pg_databases`. Then declare the instance on the Dify node. The example passwords are placeholders. Do not use them in production.

```yaml
pg_databases:
  - { name: dify_fs, owner: dify, comment: JuiceFS metadata and data for Dify }

juice_instances:
  dify:
    path: /data/dify
    meta: postgres://dify:<password>@10.10.10.10:5432/dify_fs
    data: --storage postgres --bucket 10.10.10.10:5432/dify_fs --access-key dify --secret-key <password>
    owner: 1001
    group: 1001
    port: 9567
```

Handle database creation and JUICE deployment separately. After confirming the exact targets, run the playbooks:

```bash
./pgsql-db.yml -l pg-meta -e dbname=dify_fs
./juice.yml -l dify -e fsname=dify
```

Database creation, initial filesystem formatting, and mounting change the target environment. Confirm the backup, database name, and host group before execution. Start Dify only after the mount is ready. See [JUICE configuration](/docs/juice/config/) and its [PITR consistency boundary](/docs/juice/admin/#pitr-recovery). Before mounting over a nonempty `/data/dify`, stop Dify and plan migration of existing files.

------

## Reference

[Dify Self-Hosting FAQ](https://docs.dify.ai/learn-more/faq/install-faq)
