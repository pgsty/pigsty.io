# Applications

> Pigsty application templates and data applets: run stateless apps with Docker Compose and host state in external PostgreSQL and S3-compatible storage.

---

LLMS index: [llms.txt](/llms.txt)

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

---

Section pages:

- [Enterprise Self-Hosted Supabase](/docs/app/supabase/): Self-host enterprise-grade Supabase with Pigsty, featuring monitoring, high availability, PITR, IaC, and access to 637 packaged PostgreSQL extensions.
- [Odoo: Self-Hosted Open Source ERP](/docs/app/odoo/): Deploy Odoo Community 19 with Pigsty-managed PostgreSQL.
- [Dify: AI Workflow Platform](/docs/app/dify/): Self-host Dify with Pigsty, external PostgreSQL, pgvector, and Redis storage.
- [InsForge: AI Backend-as-a-Service](/docs/app/insforge/): Self-host InsForge OSS with Pigsty and let Pigsty manage PostgreSQL, backups, monitoring, and ingress.
- [Hindsight: AI Long-Term Memory](/docs/app/hindsight/): Self-host Hindsight with Pigsty and store long-term memory in external PostgreSQL.
- [FerretDB: MongoDB Protocol](/docs/app/ferretdb/): Deploy a stateless FerretDB proxy on PostgreSQL and DocumentDB managed by Pigsty.
- [Hermes: AI Agent](/docs/app/hermes/): Install a pinned Hermes Agent release in a Python virtual environment on a Pigsty host and connect it to an external model provider.
- [Enterprise Software](/docs/app/_div_enterprise/)
- [NocoDB: Open-Source Airtable](/docs/app/nocodb/): Use NocoDB to transform PostgreSQL databases into smart spreadsheets, a no-code database application platform.
- [Teable: AI No-Code Database](/docs/app/teable/): Self-host Teable with Pigsty, external PostgreSQL, and Silo.
- [Gitea: Self-Hosted Git Service](/docs/app/gitea/): Deploy Gitea with Pigsty's Compose template and connect it to external PostgreSQL.
- [Wiki.js: OSS Wiki Software](/docs/app/wiki/): Self-host Wiki.js with Pigsty-managed PostgreSQL as its backend database.
- [Mattermost: Open-Source Team Collaboration](/docs/app/mattermost/): Deploy Mattermost with Pigsty and store state in external PostgreSQL.
- [Discourse: Open-Source Community Forum](/docs/app/discourse/): Deploy Discourse with Pigsty-managed PostgreSQL and a single Redis instance embedded in the application container.
- [Maybe: Self-Hosted Personal Finance](/docs/app/maybe/): Self-host the Maybe personal finance application with Pigsty and let Pigsty manage PostgreSQL, backups, monitoring, and ingress.
- [Immich: Self-Hosted Photo and Video Library](/docs/app/immich/): Self-host Immich, the open-source Google Photos alternative, with Pigsty managing its metadata, vector search, backups, and ingress.
- [Metabase: BI Analytics Tool](/docs/app/metabase/): Use Metabase for rapid business intelligence analysis with a user-friendly interface for team self-service data exploration.
- [Kong: API Gateway](/docs/app/kong/): Deploy Kong with Pigsty Compose templates and PostgreSQL backend storage.
- [Registry: Container Image Cache](/docs/app/registry/): Deploy a Docker Registry pull-through cache and optional web UI with Pigsty.
- [Silo: S3 Object Storage](/docs/app/silo/): Deploy standalone Silo object storage with Docker Compose, providing an S3 API and web console.
- [JumpServer: Open-Source Bastion Host](/docs/app/jumpserver/): Self-host JumpServer Community Edition with Pigsty managing its PostgreSQL backend, backups, ingress, and operations.
- [Keycloak Identity and Access Management](/docs/app/keycloak/): Deploy Keycloak on one Pigsty host, configure HTTPS and PostgreSQL, and set up the first permanent administrator.
- [Database Tools](/docs/app/_div_tools/)
- [ByteBase: Schema Migration](/docs/app/bytebase/): Deploy Bytebase with Pigsty's Docker Compose template and connect it to external PostgreSQL.
- [pgAdmin: PostgreSQL GUI](/docs/app/pgadmin/): Deploy pgAdmin4 with Pigsty's Docker Compose template and safely load the PostgreSQL server inventory.
- [PGWeb: Browser-based PostgreSQL Client](/docs/app/pgweb/): Run the bundled pgweb Docker application for small, interactive PostgreSQL queries from a browser.
- [PostgREST: Auto-Generated API](/docs/app/postgrest/): Deploy PostgREST with Pigsty Compose templates and auto-generate REST APIs from PostgreSQL schema.
- [Electric: PostgreSQL Sync Engine](/docs/app/electric/): Self-host Electric with Pigsty to sync PostgreSQL data to frontend apps with partial replication and real-time delivery.
- [Jupyter: Notebooks and Data Analysis](/docs/app/jupyter/): Run JupyterLab with Pigsty's standalone Docker Compose template and access PostgreSQL safely.
- [PG Exporter: Containerized Metrics](/docs/app/pg-exporter/): Run PG Exporter with a standalone Docker Compose template and configure its database connection, listening port, and metrics path.
- [Data Applications](/docs/app/_div_applet/)
- [PGLOG: PostgreSQL Log Analysis Application](/docs/app/pglog/): A sample Applet included with Pigsty for analyzing PostgreSQL CSV log samples
- [NOAA ISD Global Weather Station Historical Data Query](/docs/app/isd/): Demonstrate how to import data into a database using the ISD dataset as an example
- [WHO COVID-19 Pandemic Dashboard](/docs/app/covid/): Visualize World Health Organization COVID-19 data in PostgreSQL and Grafana
- [StackOverflow Global Developer Survey](/docs/app/sf-survey/): Analyze database-related data from StackOverflow's global developer survey over the past seven years
- [DB-Engines Database Popularity Trend Analysis](/docs/app/db-engine/): Analyze database management systems on DB-Engines and browse their popularity evolution
- [AWS & Aliyun Server Pricing](/docs/app/cloud/): Analyze compute and storage pricing on Aliyun / AWS (ECS/ESSD)
