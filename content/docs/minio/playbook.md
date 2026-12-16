---
title: Playbook
weight: 3640
description: Deploy or remove Silo object-storage clusters with the built-in Ansible playbooks.
icon: fa-solid fa-scroll
module: [MINIO]
categories: [Task]
---


The MINIO module provides two built-in playbooks:

- [`minio.yml`](#minioyml): Install and configure Silo
- [`minio-rm.yml`](#minio-rmyml): Remove Silo, its configuration, and optionally its data


--------

## `minio.yml`

[`minio.yml`](https://github.com/pgsty/pigsty/blob/main/minio.yml) runs with `hosts: all`, but its pre-tasks skip hosts where [`minio_cluster`](/docs/minio/param#minio_cluster) is undefined. The role then validates that:

- `minio_cluster` is defined and non-empty
- `minio_seq` is defined and is a non-negative integer
- `minio_type` must equal `silo`

Thus, `minio_cluster` determines module membership. Invalid `minio_seq` or `minio_type` values cause identity validation to fail. Do not define `minio_cluster` in `all.vars`.

The main task tags are:

- `minio-id` (`always`): Validate identity and compute actual members, node names, and volume parameters from `minio_cluster` across the inventory
- `minio_install`: Create the `minio` OS user, install Silo and `mcli`, and prepare data directories
  - `minio_os_user`: Create the `minio` system user
  - `minio_pkg`: Install `silo` and `mcli` packages
  - `minio_dir`: Create data and configuration directories
- `minio_config`: Render `/etc/default/silo`, `/etc/systemd/system/silo.service`, certificates, and DNS
  - `minio_conf`: Render environment config and systemd service unit
  - `minio_cert`: Issue and distribute TLS certificates
    - `minio_cert_issue`: Sign certificates with Pigsty CA on the control node
    - `minio_cert_copy`: Copy certificates and private keys to target nodes
  - `minio_dns`: Configure DNS resolution
    - `minio_dns_local`: Write `/etc/hosts` entries on cluster nodes
    - `add_dns` (alias `register`): Register dnsmasq records on Infra nodes
- `minio_launch`: Start or restart `silo.service`
- `minio_register` (aliases `register`, `add_metrics`): Write VictoriaMetrics FileSD targets
- `minio_provision`: Have the cluster's first member provision resources once
  - `minio_check`: Wait for `silo healthcheck ... cluster`
  - `minio_alias`: Configure `mcli` aliases
  - `minio_bucket`: Create buckets
  - `minio_user`: Create users and access policies

`minio_launch` restarts cluster members in parallel, waits for services to start, and checks cluster readiness before provisioning buckets and users. If startup times out, check service logs and connectivity between members.

<details>
<summary>Startup timeout troubleshooting: readiness checks</summary>

The role checks for `ActiveState=active` and a new `InvocationID` every 5 seconds, up to 120 retries. Before provisioning, `silo healthcheck --url <local-endpoint> cluster` retries up to 5 times at 5-second intervals.

</details>

A full rerun of `minio.yml` restarts the selected members, rewrites DNS entries, and reapplies aliases, buckets, policies, and users. With `--check`, Ansible can report DNS changes and skips the actual restart. Schedule a maintenance window and verify drives and buckets afterward.


--------

## `minio-rm.yml`

[`minio-rm.yml`](https://github.com/pgsty/pigsty/blob/main/minio-rm.yml) uses the same `minio_cluster` membership gate and identity validation, then runs:

- `minio-id` (`always`): Validate identity and calculate data paths
- `minio_safeguard` (`always`): Accidental-removal protection, default `false`
- `minio_pause`: Pause for 3 seconds so you can abort with Ctrl+C
- `minio_deregister` (alias `deregister`): Remove monitoring targets and DNS records
  - `rm_metrics`: Remove VictoriaMetrics targets
  - `rm_dns`: Remove dnsmasq and `/etc/hosts` records
- `minio_svc` (aliases `minio_stop`, `minio`): Stop and disable the Silo service (also triggered by `minio_config` and `minio_data`)
- `minio_config`: Stop the service and, when [`minio_rm_data`](/docs/minio/param#minio_rm_data) is `true`, remove `/etc/default/silo`, `silo.service`, `.minio`, and legacy `/etc/default/minio` and `minio.service` unit files
- `minio_data`: Stop the service and delete all expanded data directories according to [`minio_rm_data`](/docs/minio/param#minio_rm_data)
- `minio_pkg`: Uninstall Silo and `mcli` according to [`minio_rm_pkg`](/docs/minio/param#minio_rm_pkg)

> [!CAUTION] Dangerous Operation
> `minio_rm_data` defaults to `true`. A full removal run deletes every expanded `minio_data` directory. Before running it, verify `minio_cluster`, `minio_seq`, `minio_type: silo`, and all disk mount paths. To retire only the service while retaining data, explicitly pass `-e minio_rm_data=false`.

Deployment and removal both default `minio_type` to `silo`. Both roles reject other values.

The removal examples pass this value explicitly for review of the package, service, certificate directory, and data paths. It does not add an interactive confirmation step.


----------------

## Cheatsheet

```bash
./minio.yml -l <group>                         # Deploy members with a minio_cluster identity in this limit
./minio.yml -l minio -t minio_install         # Install Silo and mcli; prepare directories
./minio.yml -l minio -t minio_config          # Re-render configuration, certificates, and DNS
./minio.yml -l minio -t minio_launch          # Restart the Silo service
./minio.yml -l minio -t minio_register        # Refresh monitoring targets
./minio.yml -l minio -t minio_provision       # Re-provision aliases, buckets, and users

./minio-rm.yml -l minio -e minio_type=silo                         # Remove Silo services, configuration, and data
./minio-rm.yml -l minio -e minio_type=silo -e minio_rm_data=false  # Remove services while preserving data and configuration
./minio-rm.yml -l minio -e minio_type=silo -e minio_rm_pkg=true    # Also uninstall Silo and mcli
```

If the group name differs from `minio_cluster`, give `-l` an Ansible group or host pattern. It does not take the logical cluster name. Use a limit expression that covers every intended member.


--------

## Safeguard

For production clusters, enable accidental-removal protection in cluster variables:

```yaml
minio_safeguard: true
```

After carefully verifying the target and backups, explicitly override it when destruction is required:

```bash
./minio-rm.yml -l minio -e minio_type=silo -e minio_safeguard=false
```


--------

## Demo

[![asciicast](https://asciinema.org/a/566415.svg)](https://asciinema.org/a/566415)
