---
title: Playbooks
weight: 4230
description: How to use the built-in Ansible playbook to manage Docker and quick reference
  for common management commands.
icon: fa-solid fa-scroll
module: [DOCKER]
categories: [Task]
---

The Docker module provides the [`docker.yml`](#dockeryml) playbook to install Docker Daemon and Docker Compose.

## `docker.yml`

Playbook source file: [`docker.yml`](https://github.com/pgsty/pigsty/blob/main/docker.yml)

The playbook installs `docker-ce` and `docker-compose-plugin` on target nodes that have `docker_enabled: true`. It also enables the `dockerd` service.

The `docker.yml` playbook has these task subsets (play-level role tags: `id` runs `node_id`, and `docker` runs the full Docker role):

- `id`: Derive node identity through `node_id` (always runs).
- `docker`: Run the full Docker role (requires `docker_enabled: true`).
  - `docker_install`: Install `docker-ce` and `docker-compose-plugin` packages on the node.
  - `docker_admin`: Add the specified admin users to the `docker` user group.
  - `docker_dir`: Create the Docker data directory (`docker_data`).
  - `docker_config`: Validate [`docker_firewall_backend`](/docs/docker/param#docker_firewall_backend), persist `net.ipv4.ip_forward=1` in `/etc/sysctl.d/99-z-pigsty-docker.conf` when using `nftables`, and render `/etc/docker/daemon.json`.
  - `docker_launch`: Start and enable the Docker daemon service; when using `nftables`, reset any unmodified Docker-leftover `iptables`/`ip6tables` `FORWARD DROP` policy to `ACCEPT`.
  - `docker_register`: Register the Docker daemon as a VictoriaMetrics monitoring target. Alias tags: `register` / `add_metrics`.
  - `docker_image`: Pull images declared in [`docker_image`](/docs/docker/param#docker_image) via `docker pull` and load cached image tarballs matching [`docker_image_cache`](/docs/docker/param#docker_image_cache) (default `/tmp/docker/*.tgz`), if they exist.

The Docker module does not provide a dedicated uninstall playbook. To uninstall Docker, manually stop it and remove it:

```bash
systemctl stop docker                        # Stop Docker daemon service
yum remove docker-ce docker-compose-plugin   # Uninstall Docker on EL systems
apt remove docker-ce docker-compose-plugin   # Uninstall Docker on Debian systems
```

If you set `docker_enabled` to `false`, `docker.yml` skips the entire Docker role. This change does not stop or uninstall an existing Docker deployment. It does not delete `/data/docker`.

The manual commands above also preserve the data directory. To deregister Docker's VictoriaMetrics file-discovery target with the node, run the `node_deregister` task in `node-rm.yml`.
