---
title: Nginx Management
weight: 3103
description: Nginx management, web portal configuration, web server, upstream services
icon: fa-solid fa-door-open
categories: [Task]
---


Pigsty installs Nginx on INFRA nodes as the entry point for all web services. It listens on standard ports 80/443.

In Pigsty, you can configure Nginx to provide various services through inventory:

- Expose web interfaces for monitoring components like Grafana, VictoriaMetrics (VMUI), Alertmanager, and VictoriaLogs
- Serve static files (software repos, documentation sites, websites, etc.)
- Proxy custom application services (internal apps, database management UIs, Docker application interfaces, etc.)
- Use HTTPS certificates issued by the local CA, or use lego to obtain free Let's Encrypt certificates
- Expose services through a single port using different subdomains for unified access


----------------

## Basic Configuration

Customize Nginx behavior via [`infra_portal`](/docs/infra/param#infra_portal) parameter:

```yaml
infra_portal:
  home: { domain: i.pigsty }
```

`infra_portal` is a dictionary where each key defines a service and the value is the service configuration.
Pigsty generates Nginx configuration files only for services with a defined `domain`.

- **`home`**: Special default server for homepage and built-in monitoring component reverse proxies
- **Reverse proxy**: `endpoint` selects an upstream. The default `endpoint.conf` forwards `Host $host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Host $http_host`, and `X-Forwarded-Proto $scheme`, preserving the public hostname, nonstandard port, and protocol.
- **Static services**: Specify local directory via `path` for static file serving

----------------

## Server Parameters

### Basic Parameters

| Parameter  | Description                                  |
|------------|----------------------------------------------|
| `domain`   | Optional proxy domain                        |
| `endpoint` | Upstream service address (IP:PORT or socket) |
| `path`     | Local directory for static content           |
| `scheme`   | Protocol type (http/https), default http     |
| `domains`  | Additional domain list (aliases)             |

### SSL/TLS Options

| Parameter       | Description                                              |
|-----------------|----------------------------------------------------------|
| `acme` | Public domains enroll automatically. Set a group name to share a SAN certificate, or `false` to opt out. |
| `cert`          | Custom certificate file path                             |
| `key`           | Custom private key file path                             |
| `enforce_https` | Force HTTPS redirect (301)                               |

### Advanced Settings

| Parameter   | Description                           |
|-------------|---------------------------------------|
| `conf` | Select a template in `roles/infra/templates/nginx` |
| `cache_dir` | Portal cache directory; when nonempty, the role creates it as `nginx:nginx` with mode `0750` |
| `config` | Custom Nginx snippet in a generic template |
| `index`     | Enable directory listing (for static) |
| `log`       | Custom log file name                  |
| `websocket` | Enable WebSocket support              |
| `overwrite_forwarded_headers` | Rebuild forwarding headers from the local request (default `false`) |
| `proxy_read_timeout` | Seconds between upstream reads (default `120`) |
| `auth`      | Enable Basic Auth                     |
| `realm`     | Basic Auth prompt message             |
{.full-width}

----------------

When `conf` is set, that template takes precedence. Otherwise, the role selects a generic template based on `home`, `path`, and `endpoint`.

By default, `endpoint.conf` preserves `$http_host` and appends the client address to `X-Forwarded-For`.
The [Keycloak](/docs/app/keycloak/) and [Supabase](/docs/app/supabase/) templates enable `overwrite_forwarded_headers` because Pigsty Nginx terminates client TLS directly. Nginx sets `X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Forwarded-Port`, and `X-Forwarded-For` to `$host`, `$scheme`, `$server_port`, and `$remote_addr` respectively and clears `X-Forwarded-Prefix`.
If a load balancer terminates TLS first, review the proxy chain to avoid sending the wrong scheme, port, or client address to the application.

`proxy_read_timeout` limits the idle interval between reads. The Supabase portal uses `300` seconds to match Envoy's idle timeout.

## Configuration Examples

### Reverse Proxy Services

```yaml
grafana: { domain: g.pigsty, endpoint: "${admin_ip}:3000", websocket: true }
pgadmin: { domain: adm.pigsty, endpoint: "127.0.0.1:8885" }
```

### Static Files and Directory Listing

```yaml
repo: { domain: repo.pigsty.io, path: "/www/repo", index: true }
```

### Custom SSL Certificate

```yaml
secure_app:
  domain: secure.pigsty.io
  endpoint: "${admin_ip}:8443"
  cert: "/etc/ssl/certs/custom.crt"
  key: "/etc/ssl/private/custom.key"
```

### Using Let's Encrypt Certificates

```yaml
grafana:
  domain: demo.pigsty.io
  endpoint: "${admin_ip}:3000"
  websocket: true
  acme: pigsty.demo    # Cert name, multiple domains can share one cert
```

### Force HTTPS Redirect

```yaml
web.io:
  domain: en.pigsty.io
  path: "/www/web.io"
  acme: pigsty.doc
  enforce_https: true
```

### Custom Config Snippet

```yaml
web.cc:
  domain: pigsty.io
  path: "/www/web.io"
  domains: [ en.pigsty.io ]
  acme: pigsty.doc
  config: |
    # rewrite /en/ to /
        location /en/ {
            rewrite ^/en/(.*)$ /$1 permanent;
        }
```


----------------

## Management Commands

```bash
./infra.yml -t nginx           # Full Nginx reconfiguration
./infra.yml -t nginx_config    # Regenerate config files
./infra.yml -t nginx_launch    # Start Nginx or reload the running service
./infra.yml -t nginx_cert      # Issue and copy self-signed SSL certs (skips issuance if files/pki/nginx/pigsty.{key,crt} exist on control node; remove them first to force reissuance)
# A single-node deployment can use make cert. With multiple INFRA nodes, select the HTTP-01 responder.
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true
./infra.yml -t nginx_reload    # Reload Nginx configuration
```


----------------

## Domain Resolution

Three ways to resolve domains to Pigsty servers:

1. **Public domains**: Configure via DNS provider
2. **Internal DNS server**: Configure internal DNS resolution
3. **Local hosts file**: Modify `/etc/hosts`

For local development, add to `/etc/hosts`:

```text
<your_public_ip_address> i.pigsty
```

Pigsty includes dnsmasq service, configurable via [`dns_records`](/docs/infra/param#dns_records) parameter for internal DNS resolution.


----------------

## HTTPS Configuration

Configure HTTPS via [`nginx_sslmode`](/docs/infra/param#nginx_sslmode) parameter:

| Mode      | Description                                                    |
|-----------|----------------------------------------------------------------|
| `disable` | Listen HTTP only (`nginx_port`)                                |
| `enable`  | Also listen HTTPS (`nginx_ssl_port`), default self-signed cert |
| `enforce` | Generic static and reverse-proxy portals redirect ordinary HTTP traffic to HTTPS. HTTP-01 stays accessible, and the default home portal serves both HTTP and HTTPS. |

For self-signed certificates, several access options:

- Trust the self-signed CA in browser (download at `http://<ip>/ca.crt`)
- Use browser security bypass (type "thisisunsafe" in Chrome)
- Configure proper CA-signed certs or Let's Encrypt for production


----------------

## ACME Certificates {#certbot-certificates}

Public portals without a custom `cert` or `key` enroll with lego by default. Set `acme: false` to opt out, or give multiple portals the same `acme` string to share a SAN certificate. Point public DNS for all names at the node that will answer HTTP-01 challenges on TCP port 80.

```bash
# A single-node deployment can use make cert. With multiple INFRA nodes, select the HTTP-01 responder.
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true
```

[`acme_sign`](/docs/infra/param/#acme_sign) enables issuance during deployment. After first issuance, `lego.timer` checks twice daily. See [certificate verification and migration from Certbot](/docs/infra/admin/cert/#nginx-and-lets-encrypt).

----------------

## Default Homepage

Pigsty's default `home` server provides these built-in routes:

| Path                  | Description                       |
|-----------------------|-----------------------------------|
| `/`                   | Homepage navigation               |
| `/zh`                 | Chinese homepage                  |
| `/ui/`                | Grafana monitoring dashboards     |
| `/vmetrics/`          | VictoriaMetrics VMUI              |
| `/vlogs/`             | VictoriaLogs log query            |
| `/vtraces/`           | VictoriaTraces tracing            |
| `/vmalert/`           | VMAlert alerting rules            |
| `/alertmgr/`          | AlertManager alert management     |
| `/blackbox/`          | Blackbox Exporter                 |
| `/code/`              | Code-Server (default port 8443)   |
| `/jupyter/`           | JupyterLab (default port 8888)    |
| `/pev`                | PostgreSQL Explain visualization  |
| `/haproxy/<cluster>/` | HAProxy admin interface (if any)  |
{.wide .expand}

These routes provide one entry point for all monitoring and developer components without configuring multiple domains. Starting in v4.7.0, the default homepage (`/` and `/zh`) also includes a built-in light/dark theme switcher and versioned documentation and release-note links (`https://doc.pigsty.io/v4.7/...`).


----------------

## Best Practices

- Use domain names instead of IP:PORT for service access
- Properly configure DNS resolution or hosts file
- Enable WebSocket for real-time apps (e.g., Grafana, Jupyter)
- Enable HTTPS for production
- Use meaningful subdomains to organize services
- Monitor Let's Encrypt certificate expiration
- Use `config` parameter for custom Nginx configurations


----------------

## Full Example

This example runs Nginx on the same host as Supabase and Keycloak. Nginx terminates TLS directly. Replace the example domains and certificates with your own.

```yaml
infra_portal:
  home         : { domain: i.pigsty }
  io           : { domain: pigsty.io      ,path: "/www/pigsty.io"   ,cert: /etc/cert/pigsty.io.crt ,key: /etc/cert/pigsty.io.key }
  minio        : { domain: m.pigsty.io    ,endpoint: "${admin_ip}:9001" ,scheme: https ,websocket: true }
  postgrest    : { domain: api.pigsty.io  ,endpoint: "127.0.0.1:8884" }
  pgadmin      : { domain: adm.pigsty.io  ,endpoint: "127.0.0.1:8885" }
  pgweb        : { domain: cli.pigsty.io  ,endpoint: "127.0.0.1:8886" }
  bytebase     : { domain: ddl.pigsty.io  ,endpoint: "127.0.0.1:8887" }
  jupyter      : { domain: lab.pigsty.io  ,endpoint: "127.0.0.1:8888" ,websocket: true }
  gitea        : { domain: git.pigsty.io  ,endpoint: "127.0.0.1:8889" }
  wiki         : { domain: wiki.pigsty.io ,endpoint: "127.0.0.1:9002" }
  noco         : { domain: noco.pigsty.io ,endpoint: "127.0.0.1:9003" }
  supa         : { domain: supa.pigsty.io ,endpoint: "127.0.0.1:8000" ,websocket: true ,enforce_https: true ,overwrite_forwarded_headers: true ,proxy_read_timeout: 300 }
  keycloak     : { domain: sso.pigsty.io  ,endpoint: "127.0.0.1:8891" ,enforce_https: true ,overwrite_forwarded_headers: true }
  dify         : { domain: dify.pigsty.io ,endpoint: "10.10.10.10:8001" ,websocket: true }
  odoo         : { domain: odoo.pigsty.io ,endpoint: "127.0.0.1:8069"   ,websocket: true }
  mm           : { domain: mm.pigsty.io   ,endpoint: "10.10.10.10:8065" ,websocket: true }
```

----------------

## Dedicated Site Templates

Besides the generic `home.conf`, `path.conf`, and `endpoint.conf`, `roles/infra/templates/nginx/` includes dedicated templates for public repositories, mirror caches, and community sites. Ordinary portals can use the generic configuration above.

<details>
<summary>Specialized site templates and migration notes</summary>

| `conf` | Purpose and Configuration |
|:---|:---|
| `repo.conf` | Public package repository; `path` selects the publication directory. Exposes only listed directories/files, disables directory listings, and rejects unknown Host / SNI |
| `beta.conf` | Proxy cache for Pigsty, PGDG, distribution, and Docker repositories; `cache_dir` selects the cache directory, with an 80 GiB cache limit and at least 100 GiB free space |
| `demo.conf` | Demo reverse proxy using `endpoint`, WebSocket support, one-hour read/write timeouts, and disabled response buffering |
| `pgext.conf` | Extension catalog reverse proxy using `endpoint`, connection reuse, and response buffering |
| `pgweb.conf` | Chinese PostgreSQL community website using `endpoint`; optional static directories `admin_static`, `media_root`, and `files_root` |
{.full-width}

These templates reside in `roles/infra/templates/nginx/`, redirect HTTP to HTTPS by default, and retain ACME validation paths. `beta.conf` defines its upstream domain, cache limits, and CA path internally. Its default CA is EL's `/etc/pki/tls/certs/ca-bundle.crt`; adapt this before using Debian/Ubuntu. `pgweb.conf` serves the community website, not the PostgreSQL browser application with the same name.

`repo.conf` includes a default server and the `127.0.0.1:9180/nginx` status endpoint. Do not also generate a `home.conf` default server on the same listening address. Set `nginx_exporter_scrape_uri: http://127.0.0.1:9180/nginx` for this template. If overriding `nginx_status_port`, update the scrape URL too.

```yaml
# Dedicated public repository node
nginx_exporter_scrape_uri: http://127.0.0.1:9180/nginx
infra_portal:
  repo:
    domain: repo.example.com
    conf: repo.conf
    path: /data/nginx/repo
    acme: repo.example.com
```

The role creates the cache directory only when configuration explicitly provides a nonempty `cache_dir`. Set it explicitly for `beta.conf`, for example `/data/beta`, and verify sufficient data-disk space first.

</details>
