---
title: Keycloak Identity and Access Management
weight: 619
description: Deploy Keycloak on one Pigsty host, configure HTTPS and PostgreSQL, and set up the first permanent administrator.
module: [SOFTWARE]
categories: [Reference]
---

[Keycloak](https://www.keycloak.org/) provides single sign-on, user management, and authentication. Pigsty’s [`app/keycloak` template](/docs/conf/keycloak/) deploys Nginx, Keycloak `26.8.2`, and PostgreSQL 18 on one host. Keycloak runs in production mode (`start`). Pigsty manages the database.

Use this layout where a maintenance outage is acceptable. Users cannot sign in while the only Keycloak instance is down, even if PostgreSQL has replicas.

## Fresh installation

[Install Pigsty](/docs/deploy/install/) on a fresh host and generate the inventory.

```bash
cd ~/pigsty
./configure -c app/keycloak -g
vi pigsty.yml
```

`-g` generates separate passwords for the database owner (`keycloak_db_password`) and the temporary administrator (`KC_BOOTSTRAP_ADMIN_PASSWORD`). Both fields are blank in the original template. Back up the generated inventory securely.

Replace `sso.pigsty` in `KC_HOSTNAME`, `infra_portal.keycloak.domain`, and `node_etc_hosts` before deployment. Set `KC_HOSTNAME` to the full HTTPS URL. Configure DNS and a [trusted certificate](/docs/infra/admin/cert/) so clients can verify the token issuer at that URL.

```bash
./deploy.yml
./docker.yml -l keycloak
./app.yml -l keycloak
```

## Set up a permanent administrator

1. Restrict access to the management network during setup. Open `https://sso.pigsty/admin/` with your actual domain and sign in as `temp-admin` using the temporary password from the inventory.
2. Create a named administrator in the `master` realm and require multifactor authentication. Verify administrative access in a separate session, then delete the temporary account.
3. Set `apps.keycloak.conf.KC_BOOTSTRAP_ADMIN_PASSWORD` to `""` in the inventory and run `./app.yml -l keycloak -t app_config,app_launch` to recreate the container. Clearing the setting does not delete the account. Bootstrap only runs when Keycloak creates the `master` realm. For an existing installation, follow the [administrator recovery procedure](https://www.keycloak.org/server/bootstrap-admin-recovery).
4. Run `cd /opt/keycloak && make info` on the application host to check container health. Fetch `/realms/master/.well-known/openid-configuration` over HTTPS and verify the `issuer`. Test sign-in, token refresh, and logout in a separate application realm.

## Network and database

- The [Nginx portal](/docs/infra/admin/portal/) terminates TLS, rewrites forwarding headers, and proxies to `127.0.0.1:8891`. It also serves the admin console and REST API. Restrict access to `/admin/` before opening the site. Health checks and metrics listen on port `9000` inside the container on loopback only.
- Keycloak connects to the PostgreSQL primary service on `5436` using a dedicated `keycloak` database and a non-superuser role. `KC_DB_TLS_MODE=verify-server` verifies the CA and server identity. Every potential primary needs a certificate covering `KC_DB_URL_HOST`. `KEYCLOAK_CA_FILE` defaults to `/etc/pki/ca.crt` on the host.
- The template limits container memory to `2 GiB` and the connection pool to `20` connections. Plan for load balancing, cache discovery, and database connection capacity when adding instances.

## Upgrade and rollback

Keycloak applies database migrations at startup. Back up PostgreSQL, the inventory, certificates, custom themes, and providers. Rehearse on a restored copy. Stop the old instance before connecting the new version to the production database. To roll back, restore the matching database, configuration, and image together.
