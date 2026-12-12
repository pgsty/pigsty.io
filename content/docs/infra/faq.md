---
title: FAQ
weight: 3070
description: Frequently asked questions about the Pigsty INFRA infrastructure module
icon: fa-solid fa-circle-question
module: [PIGSTY]
categories: [Reference]
---



----------------

## What components are included in the INFRA module?

The current `infra` role directly manages these components:

- **Nginx**: Exposes Grafana, VictoriaMetrics (VMUI), Alertmanager, and other WebUIs, and hosts local YUM/APT repositories.
- **DNSMasq**: Provides DNS registration and resolution.
- **VictoriaMetrics suite**: VictoriaMetrics, VMAlert, VictoriaLogs, and VictoriaTraces.
- **Alertmanager, Blackbox Exporter, and Grafana**: Alert dispatch, blackbox probing, and visualization.

`infra.yml` also runs the CA, repository, NODE, HAProxy, and node-monitoring roles. These configure supporting services such as the self-signed CA, Chronyd, Node Exporter, and Vector on Infra nodes.

ETCD, PostgreSQL, and Docker are separate modules. The `infra.yml` playbook does not deploy them. Use `etcd.yml`, `pgsql.yml`, and `docker.yml`, respectively.



----------------

## How to re-register monitoring targets to VictoriaMetrics?

VictoriaMetrics uses static service discovery through the `/infra/targets/<job>/*.yml` directory. If target files are accidentally deleted, use the following commands to re-register:

```bash
./infra.yml  -t infra_register   # Re-render Infra self-monitoring targets
./node.yml   -t node_register    # Re-render node / HAProxy / Vector targets
./etcd.yml   -t etcd_register    # Re-render Etcd targets
./minio.yml  -t minio_register   # Re-render Silo module targets
./pgsql.yml  -t pg_register      # Re-render PGSQL/Patroni targets
./redis.yml  -t redis_register   # Re-render Redis targets
```

Other modules (such as `pgsql-monitor.yml` and `mysql.yml`) also provide corresponding `*_register` tags that can be executed as needed.






----------------

## How to re-register PostgreSQL datasources to Grafana?

PGSQL databases defined in [`pg_databases`](/docs/pgsql/param#pg_databases) are registered as Grafana datasources by default (for use by PGCAT applications).

If you accidentally delete postgres datasources registered in Grafana, you can register them again using the following command:


```bash
# Register all pgsql databases (defined in pg_databases) as grafana datasources
./pgsql.yml -t add_ds
```






----------------

## How to re-register node HAProxy admin pages to Nginx?

If you accidentally delete the registered haproxy proxy settings in `/etc/nginx/conf.d/haproxy`, you can restore them using the following command:

```bash
./node.yml -t register_nginx     # Register all haproxy admin page proxy settings to nginx on infra nodes
```






----------------

## How to restore DNS registration records in DNSMASQ?

PGSQL cluster/instance domains are registered by default to `/etc/dnsmasq.d/pigsty/<name>` on infra nodes. You can restore them using the following command:

```bash
./pgsql.yml -t pg_dns    # Register pg DNS names to dnsmasq on infra nodes
```




----------------

## What if dnsmasq on an infra node forwards queries to itself and lookups time out?

When the infra node address lives on an interface that comes up after dnsmasq (an overlay network such as WireGuard or Tailscale, or a VIP used as the node address), dnsmasq fails to recognize its own address in `/etc/resolv.conf` at start and uses it as an upstream server.
During a burst of queries, `apt update` for example, internal and external names can time out together for tens of seconds up to a minute, then recover on their own. The dnsmasq log confirms it:

```bash
journalctl -u dnsmasq | grep nameserver    # "using nameserver <node address>#53" means this problem
```

Give dnsmasq explicit upstream servers to fix it. Set [`dns_upstreams`](/docs/infra/param#dns_upstreams) in the inventory to the IP addresses of DNS servers reachable from your site:

```yaml
dns_upstreams: [ 10.0.0.53 ]
```

Then render the config again and restart dnsmasq:

```bash
./infra.yml -t dns_config,dns_launch
```

If you placed `no-resolv` and `server=` lines under `/etc/dnsmasq.d/` by hand before, remove that file after switching to the parameter, so that `server=` lines from both places do not add up.




----------------

## How to expose new upstream services via Nginx?

You can access services directly through IP:Port. However, we recommend domain names and the Nginx proxy for WebUI access. This centralizes access, reduces exposed ports, and simplifies access control and auditing.

If you want to expose new WebUI services through the Nginx portal, you can add service definitions to the [`infra_portal`](/docs/infra/param#infra_portal) parameter.
This example runs Nginx on the same host as Supabase and Keycloak. Nginx terminates TLS directly. Replace the example domains and certificates with your own.

```yaml
infra_portal:
  home         : { domain: home.pigsty.io }
  grafana      : { domain: demo.pigsty.io ,endpoint: "${admin_ip}:3000" ,websocket: true }
  vmetrics     : { domain: p.pigsty.io ,endpoint: "${admin_ip}:8428" }
  alertmanager : { domain: a.pigsty.io ,endpoint: "${admin_ip}:9059" }
  blackbox     : { endpoint: "${admin_ip}:9115" }
  vmalert      : { endpoint: "${admin_ip}:8880" }
  # Additional web portals
  minio        : { domain: m.pigsty.io ,endpoint: "${admin_ip}:9001" ,scheme: https ,websocket: true }
  postgrest    : { domain: api.pigsty.io  ,endpoint: "127.0.0.1:8884"   }
  pgadmin      : { domain: adm.pigsty.io  ,endpoint: "127.0.0.1:8885"   }
  pgweb        : { domain: cli.pigsty.io  ,endpoint: "127.0.0.1:8886"   }
  bytebase     : { domain: ddl.pigsty.io  ,endpoint: "127.0.0.1:8887"   }
  gitea        : { domain: git.pigsty.io  ,endpoint: "127.0.0.1:8889"   }
  wiki         : { domain: wiki.pigsty.io ,endpoint: "127.0.0.1:9002"   }
  noco         : { domain: noco.pigsty.io ,endpoint: "127.0.0.1:9003"   }
  supa         : { domain: supa.pigsty.io ,endpoint: "127.0.0.1:8000" ,websocket: true ,enforce_https: true ,overwrite_forwarded_headers: true ,proxy_read_timeout: 300 }
  keycloak     : { domain: sso.pigsty.io  ,endpoint: "127.0.0.1:8891" ,enforce_https: true ,overwrite_forwarded_headers: true }
```

After updating the Nginx upstream service definitions, regenerate and reload the Nginx configuration:

```bash
./infra.yml -t nginx_config,nginx_reload  # Regenerate Nginx config files and safely reload Nginx
```

For self-signed HTTPS on new domains, remove `files/pki/nginx/pigsty.{key,crt}` on the control node and run `./infra.yml -t nginx_cert,nginx_reload` to reissue certificates including the new domains.
For public domains, use lego ACME to issue Let's Encrypt certificates (run `make cert` on single-node deployments, or `./infra.yml -l <ip> -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true` on multi-node deployments). To use existing CA-signed certificates, specify `cert` and `key` directly in [`infra_portal`](/docs/infra/param#infra_portal) instead of manually editing `/etc/nginx/conf.d/<name>.conf`, then run `./infra.yml -t nginx_config,nginx_reload`.



----------------

## How to manually add upstream repo files to nodes?

Pigsty has a built-in wrapper script `bin/repo-add` that calls the ansible playbook `node.yml` to add repo files to corresponding nodes.

```bash
bin/repo-add <selector> [modules]
bin/repo-add 10.10.10.10           # Add local repo (default) for node 10.10.10.10
bin/repo-add infra   node,infra    # Add node and infra repos for infra group
bin/repo-add infra   node,local    # Add node repo and local pigsty repo for infra group
bin/repo-add pg-test node,pgsql    # Add node and pgsql repos for pg-test group
```
