---
title: Module Management
description: 'INFRA module management SOP: define, create, destroy, scale out, scale
  in'
weight: 3106
icon: fa-solid fa-building-columns
categories: [Task]
---


Use this guide for daily INFRA administration. It covers installation, removal, scaling, and component maintenance.


----------------

## Install INFRA Module

Use the [`infra.yml`](/docs/infra/playbook/#infrayml) playbook to install the INFRA module on the `infra` group:

```bash
./infra.yml     # Install INFRA module on infra group
```


----------------

## Uninstall INFRA Module

Use the [`infra-rm.yml`](/docs/infra/playbook/#infra-rmyml) playbook to uninstall the INFRA module from the `infra` group:

```bash
./infra-rm.yml -l infra # Full removal: deregister, stop, remove config/environment/data, and uninstall packages
```

This playbook has no deletion safeguard. Full execution removes `infra_data`, `nginx_data`, `nginx_home` (default: `/www`), and `/var/lib/grafana`.
If you only need to stop services or deregister targets, use `-t service` or `-t deregister`. Read the [complete removal scope](/docs/infra/playbook/#infra-rmyml) and back up required data before running it.


----------------

## Scale Out INFRA Module

Assign [`infra_seq`](/docs/infra/param/#infra_seq) to new nodes and add them to the `infra` group in the inventory:

```yaml
all:
  children:
    infra:
      hosts:
        10.10.10.10: { infra_seq: 1 }  # Existing node
        10.10.10.11: { infra_seq: 2 }  # New node
```

Use the `-l` limit option to execute the playbook on the new node only:

```bash
./infra.yml -l 10.10.10.11    # Install INFRA module on new node
```


----------------

## Manage Local Repository

Local repository management tasks:

```bash
./infra.yml -t repo              # Create repo from internet or offline packages
./infra.yml -t repo_upstream     # Add upstream repositories
./infra.yml -t repo_pkg          # Download packages and dependencies
./infra.yml -t repo_create       # Create local yum/apt repository
```

Complete subtask list:

```bash
./infra.yml -t repo_dir          # Create local repository directory
./infra.yml -t repo_check        # Check if local repo exists
./infra.yml -t repo_prepare      # Use existing repo directly
./infra.yml -t repo_build        # Build repo from upstream
./infra.yml -t repo_upstream     # Add upstream repositories
./infra.yml -t repo_remove       # Delete existing repo files
./infra.yml -t repo_add          # Add repo to system directory
./infra.yml -t repo_url_pkg      # Download packages from internet
./infra.yml -t repo_cache        # Create metadata cache
./infra.yml -t repo_boot_pkg     # Install bootstrap packages
./infra.yml -t repo_pkg          # Download packages and dependencies
./infra.yml -t repo_create       # Create local repository
./infra.yml -t repo_use          # Add new repo to system
./infra.yml -t repo_nginx        # Start Nginx file server
```


----------------

## Manage Nginx

Nginx management tasks:

```bash
./infra.yml -t nginx                       # Reset Nginx component
./infra.yml -t nginx_index                 # Re-render homepage
./infra.yml -t nginx_config,nginx_reload   # Re-render config and reload
```

Request HTTPS certificate:

```bash
# A single-node deployment can use make cert. With multiple INFRA nodes, select the HTTP-01 responder.
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true
```


----------------

## Manage Infrastructure Components

Management commands for various infrastructure components:

```bash
./infra.yml -t infra           # Configure infrastructure
./infra.yml -t infra_user      # Set up OS user
./infra.yml -t infra_dir       # Create infrastructure directories
./infra.yml -t infra_env       # Configure environment variables
./infra.yml -t infra_pkg       # Install packages
./infra.yml -t infra_cert      # Issue certificates
./infra.yml -t dns             # Configure DNSMasq
./infra.yml -t nginx           # Configure Nginx
./infra.yml -t victoria        # Configure VictoriaMetrics/Logs/Traces
./infra.yml -t alertmanager    # Configure AlertManager
./infra.yml -t blackbox        # Configure Blackbox Exporter
./infra.yml -t grafana         # Configure Grafana
./infra.yml -t infra_register  # Register to VictoriaMetrics/Grafana
```

Common maintenance commands:

```bash
./infra.yml -t nginx_index                        # Re-render homepage
./infra.yml -t nginx_config,nginx_reload          # Reconfigure and reload
./infra.yml -t vmetrics_config,vmetrics_launch    # Regenerate VictoriaMetrics config and restart
./infra.yml -t vlogs_config,vlogs_launch          # Update VictoriaLogs config
./infra.yml -t grafana_provision                  # Sync and reload Grafana dashboards only (for datasources, use grafana_config,grafana_launch and add_ds)
```

For changes to recording or alerting rules, see [Update and reload rules](/docs/infra/monitor/#update-and-reload-rules).


----------------

## Manage Grafana Anonymous Access

Grafana permits anonymous `Viewer` access by default. To require login, set [`grafana_anon_enabled`](/docs/infra/param#grafana_anon_enabled) in `all.vars` or the `infra` group's variables:

```yaml
grafana_anon_enabled: false
```

Then render the configuration and restart Grafana:

```bash
./infra.yml -l infra -t grafana_config,grafana_launch
```

Running `grafana_config` alone does not apply the change immediately. Replace `-l infra` with `-l <infra-node>` to target a single node.
The inventory setting persists across subsequent playbook runs. Direct edits to `/etc/grafana/grafana.ini` are overwritten by the template.
This switch is independent of [`grafana_auth_proxy`](/docs/infra/param#grafana_auth_proxy) and only protects Grafana access.

----------------

## Manage Grafana Passwords

Grafana uses two password parameters. [**`grafana_admin_password`**](/docs/infra/param/#grafana_admin_password) defaults to the public value `pigsty`. [**`grafana_view_password`**](/docs/infra/param/#grafana_view_password) defaults to `DBUser.Viewer`.

| Parameter | Rendered configuration |
|:----------|:-----------------------|
| `grafana_admin_password` | `/etc/grafana/grafana.ini` and `~/.pigsty` |
| `grafana_view_password` | `/etc/grafana/provisioning/datasources/pigsty.yml` |
{.full-width}

Change the public defaults before production. After initialization, a change to `grafana_admin_password` in the inventory does not reset the live Grafana account password. Change it through Grafana or a supported administration interface. Keep the inventory consistent and regenerate the environment when needed:

```bash
./infra.yml -t env_var            # Re-render environment variables
```

`grafana_view_password` is the password used by the default PostgreSQL metadb data source as `dbuser_view`. If the database role password changes, update `grafana_view_password`, render the datasource configuration, and restart Grafana. A change on only one side breaks the dashboard connection. This is not a visitor login password.
