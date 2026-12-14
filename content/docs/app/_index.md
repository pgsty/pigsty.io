---
title: Applications
weight: 550
description: >
  Pigsty application templates and data applets: run stateless apps with Docker Compose and host state in external PostgreSQL and S3-compatible storage.
icon: fa-solid fa-chart-line
module: [APP]
categories: [Reference]
---

Pigsty applications have two categories:

- **Software Templates**: Deployment resources under `~/pigsty/app/<name>`, mainly using Docker Compose. [Hermes](/docs/app/hermes/) provides a separate source installation guide.
- **Data Applets**: PostgreSQL + Grafana analytics demos, mainly for learning and showcase use.

Use `app.yml`, `app/<name>/`, and `conf/` from the same release to keep templates and initialization scripts compatible.

## Application Model

For a fresh [Keycloak](/docs/app/keycloak/) installation, prepare the Pigsty directory on the admin node. Review and validate the inventory, then run the playbooks in dependency order.

```bash
cd ~/pigsty
./bootstrap
./configure -c app/keycloak -g
vi pigsty.yml
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,all'
./docker.yml -i pigsty.yml -l keycloak
./app.yml -i pigsty.yml -l keycloak
```

When switching apps, change both the template and the target group. `app.yml` checks `app` and `docker_enabled` on every selected host. Set `docker_enabled: true` in the inventory. For example, `app/electric` uses `infra`, and `fork/mongo` deploys FerretDB to `pg-meta`. On existing installations, run only the steps for missing components.

`app.yml` copies `app/<name>` to `/opt/<name>` (or `apps.<name>.dest`), prepares directories from `apps.<name>.file`, then runs `make`. Use `apps.<name>.args` to select other Make targets. Startup inherits `proxy_env`. Check mode (`--check`) skips startup.

### Updating application settings

- **Install or upgrade files.** When a bundled template includes `.env` and `apps.<name>.conf` is nonempty, `app_install` merges the template defaults and inventory overrides into a single mode-`0600` write. Even `-t app_install` alone replaces local edits. A custom `src` or a template without `.env` still uses recursive copy, with `app_config` applying overrides separately.
- **Change settings only.** On an installed application, `-t app_config` updates only the keys in the inventory and preserves other lines. For the default Supabase stack, `./app.yml -l supabase -t app_config,app_launch` also recreates affected containers.

Values in `apps.<name>.conf` are written deterministically to `.env` as **literals**: `null` becomes an empty value, booleans become lowercase `true` / `false`, and `$` is escaped as `$$`. Strings containing `$`, whitespace, quotes, `#`, `\`, or non-ASCII characters are enclosed in JSON double quotes. Passwords, hashes, and `${OTHER_VARIABLE}` in this configuration therefore **do not** undergo a second round of Docker Compose expansion. Evaluate dynamic connection strings through Ansible/Jinja first, with special characters in passwords still URL-encoded. Compose interpolation remains available only in unescaped lines edited directly in `.env`.

### Start, verify, and stop an app

Pigsty ships 27 Compose templates. In the installed directory, such as `/opt/keycloak`, validate local settings with `docker compose config -q` and review images with `docker compose config --images`. To pin an image, use the full reference supported by that template. For example, set `apps.pgweb.conf.PGWEB_IMAGE` to a repository and tag or digest.

| Command | Behavior |
|:---|:---|
| `make up` | Apply configuration and wait for readiness. Templates with `WAIT_TIMEOUT` accept `make up WAIT_TIMEOUT=900` for a longer wait. |
| `make health` | Check the main service. Inspect workers and one-shot jobs with `docker compose ps -a` and test an application request through the portal. |
| `make stop` / `make start` | Stop while retaining containers. Use `make up` to apply configuration changes. |
| `make down` | Stop and remove containers. Check backups for host directories and volumes separately. |

Most templates use `docker compose up --wait`. Discourse handles its own build and readiness checks. PG Exporter probes its HTTP endpoint from the host. For services without health checks, Compose can confirm only that the process is running. Follow the individual guides for Kong bootstrap and Odoo initialization.

### Share a host between apps

Container ports and published host ports can differ. These host defaults avoid common conflicts. Existing overrides remain in effect during upgrades. Check firewall rules, clients, and Nginx upstreams together.

| Service | Host port | Setting |
|:---|:---|:---|
| [JumpServer](/docs/app/jumpserver/) KoKo | `5005` | `KOKO_WEB_PROXY_PORT` |
| [Hindsight](/docs/app/hindsight/) API | `8892` | `HINDSIGHT_API_PUBLISH_PORT` |
| Standalone [Kong](/docs/app/kong/) HTTP / HTTPS | `8800` / `8843` | `KONG_PORT` / `KONG_PORT_SSL` |
| [Supabase](/docs/app/supabase/) optional Kong HTTPS | `127.0.0.1:8844` | `KONG_HTTPS_PORT` |

## Maintained Config Templates

The following app config templates are actively maintained (`conf/app/*.yml`, `conf/supabase.yml`, and the `conf/app/supa.yml` symlink):

- `app/dify`
- `app/odoo`
- `app/teable`
- `app/mattermost`
- `app/electric`
- `app/maybe`
- `app/immich`
- [`app/keycloak`](/docs/app/keycloak/)
- `app/jumpserver`
- `app/registry`
- `app/insforge`
- `app/hindsight`
- `app/discourse`
- `supabase`

These templates use the `./configure -c ...` and `./app.yml` workflow. Check database, directory, and image requirements on the application page before deploying.

## Lightweight Compose Apps

For `bytebase`, `gitea`, `jupyter`, `kong`, `metabase`, `nocodb`, `pgadmin`, `pgweb`, `postgrest`, [`pg_exporter`](/docs/app/pg-exporter/), and `wiki`, you can also use the Compose templates directly. See the [**MINIO module**](/docs/minio/) for HA object storage across multiple nodes, or [`app/silo`](/docs/app/silo/) for object storage in a container on one node.
[FerretDB](/docs/app/ferretdb/) supplies the Docker APP protocol layer for [PostgreSQL Mongo mode](/docs/conf/mongo/). Deploy it with the `mongo` (`fork/mongo`) template, `docker.yml`, and `app.yml`.

```bash
cd ~/pigsty/app/<name>
make up
```

To manage these apps with Pigsty IaC, run:

```bash
cd ~/pigsty
./app.yml -i pigsty.yml -l <host> -e app=<name>
```

See each application page for database, directory, and initialization requirements. Hermes uses a Python virtual environment and has no Compose or `app.yml` deployment entry point.

## Legacy Applets

Data applets like `pglog`, `covid`, `db-engine`, `sf-survey`, `cloud`, and `isd` are kept as reference examples for data modeling and visualization ideas.

They are no longer the primary application delivery path. Prefer the software template workflow above.
