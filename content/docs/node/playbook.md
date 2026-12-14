---
title: Playbook
weight: 3240
description: How to use built-in Ansible playbooks to manage NODE clusters, with a
  quick reference for common commands.
icon: fa-solid fa-scroll
categories: [Task]
---

Pigsty provides two playbooks related to the NODE module:

- [`node.yml`](#nodeyml): Add nodes to Pigsty and configure them to the desired state
- [`node-rm.yml`](#node-rmyml): Remove managed nodes from Pigsty

Use `bin/node-add` and `bin/node-rm` as shortcuts to run these playbooks.


----------------

## `node.yml`

`node_ca` distributes `files/pki/ca/ca.crt` from the admin node. Use the original PKI when adding nodes to an existing deployment. For a fresh installation, [prepare the CA](/docs/setup/config/#add-nodes) before the first standalone `node.yml` run.

The [`node.yml`](https://github.com/pgsty/pigsty/blob/main/node.yml) playbook for adding nodes to Pigsty contains the following subtasks:

```text
node-id       : generate node identity
node_name     : set the hostname and disable sudo FQDN lookups via /etc/sudoers.d/no-fqdn
node_hosts    : setup /etc/hosts records
node_resolv   : setup DNS resolver /etc/resolv.conf and /etc/nsswitch.conf
node_sec      : setup security policy (SELinux and firewall)
  - node_selinux  : set SELinux mode
  - node_firewall : configure system firewall (firewalld / ufw)
node_ca       : add & trust CA certificate
node_repo     : add upstream software repository
node_pkg      : install rpm/deb packages
node_uv       : setup uv Python virtual environment
node_feature  : setup numa, grub, static network
node_kernel   : enable kernel modules
node_tune     : setup tuned profile
node_sysctl   : setup additional sysctl parameters
node_profile  : write /etc/profile.d/node.sh
node_alias    : write /etc/profile.d/node.alias.sh
node_pip      : write /etc/pip.conf mirror (china region)
node_ulimit   : setup resource limits
node_data     : setup data directory
node_admin    : setup admin user and ssh key
node_timezone : setup timezone
node_ntp      : setup NTP server/client
node_crontab  : add/overwrite crontab tasks
node_vip      : setup optional L2 VIP for node cluster
  - vip_check   : validate the address, VRID, and role, and detect the interface as needed
  - vip_config  : detect the interface if necessary and render Keepalived configuration
  - vip_launch  : enable and restart Keepalived
  - vip_reload  : reload Keepalived
  - vip_refresh : run vip_config and vip_reload to update existing VIP peers
haproxy       : setup haproxy on node to expose services
monitor       : setup node monitoring: node_exporter & vector
```


----------------

## `node-rm.yml`

The [`node-rm.yml`](https://github.com/pgsty/pigsty/blob/main/node-rm.yml) playbook for removing nodes from Pigsty contains the following subtasks:

```text
node_deregister   : deregister node from monitoring (VictoriaMetrics / Vector / DNS)
  - rm_metrics    : remove registered VictoriaMetrics monitoring targets
  - rm_logs       : remove registered Vector log collection config
  - rm_dns        : remove registered Node VIP DNS records
haproxy_deregister: remove Nginx proxy records for HAProxy admin UI
  - rm_proxy      : remove Nginx upstream/location records
vip            : remove keepalived & L2 VIP (if VIP enabled)
haproxy        : remove haproxy load balancer
node_exporter  : remove node monitoring: Node Exporter
vip_exporter   : remove keepalived_exporter (if VIP enabled)
vector         : remove log collection agent vector
node_crontab   : restore default /etc/crontab (if node_crontab_overwrite=true)
profile        : remove /etc/profile.d/node.sh and node.alias.sh
```

`node-rm.yml` removes Pigsty management and stops NODE services. It does not remove the operating system or perform a full uninstall:

- Deregisters Node, Docker, JuiceFS, Ping, VIP, and other targets, including `/infra/targets/juice/<ip>.yml`, plus the HAProxy admin endpoint;
- It stops and disables HAProxy, Node Exporter, Vector, and Keepalived/Exporter when enabled.
- It removes HAProxy configuration and NODE Vector configuration, and deletes `vector_data` (default: `/data/vector`).
- It does not uninstall packages, remove the admin user, delete `node_data`, stop Docker, or delete Docker data.

The current removal role deletes `vector_data` directly. It does not use the installation role's `vector_clean` switch. Confirm that no Vector buffer data must be retained before running it.


----------------

## Quick Reference

```bash
# Basic node management
./node.yml -l <cls|ip|group>          # Add node to Pigsty
./node-rm.yml -l <cls|ip|group> --check # Preflight; execute after exact-target confirmation

# Node management shortcuts
bin/node-add node-test                 # Initialize node cluster 'node-test'
bin/node-add 10.10.10.10               # Initialize node '10.10.10.10'
./node-rm.yml -l node-test --check     # Preflight before bin/node-rm node-test
./node-rm.yml -l 10.10.10.10 --check   # Preflight before bin/node-rm 10.10.10.10

# Node main initialization
./node.yml -t node                     # Complete node main init (excludes haproxy, monitor)
./node.yml -t haproxy                  # Setup haproxy on node
./node.yml -t monitor                  # Setup node monitoring: node_exporter & vector

# VIP management
./node.yml -t node_vip                 # Setup optional L2 VIP for node cluster
./node.yml -l proxy -t vip_refresh     # Refresh existing VIP peers, equivalent to vip_config,vip_reload

# HAProxy management
./node.yml -t haproxy_config,haproxy_reload   # Refresh service definitions on node

# Registration management
./node.yml -t node_register      # Re-register node to VictoriaMetrics
./node.yml -t register_nginx           # Re-register node haproxy admin to Nginx

# Specific tasks
./node.yml -t node-id                  # Generate node identity
./node.yml -t node_name                # Set hostname and disable sudo FQDN lookups
./node.yml -t node_hosts               # Setup node /etc/hosts records
./node.yml -t node_resolv              # Setup node DNS resolver /etc/resolv.conf and /etc/nsswitch.conf
./node.yml -t node_sec                 # Setup security policy (SELinux and firewall)
./node.yml -t node_selinux             # Configure SELinux mode
./node.yml -t node_firewall            # Configure system firewall (firewalld / ufw)
./node.yml -t node_ca                  # Setup node CA certificate
./node.yml -t node_repo                # Setup node upstream software repository
./node.yml -t node_pkg                 # Install OS packages on node (rpm/deb)
./node.yml -t node_uv                  # Setup uv Python virtual environment
./node.yml -t node_feature             # Setup numa, grub, static network
./node.yml -t node_kernel              # Enable kernel modules
./node.yml -t node_tune                # Setup tuned profile
./node.yml -t node_sysctl              # Setup additional sysctl parameters
./node.yml -t node_profile             # Setup node environment: /etc/profile.d/node.sh
./node.yml -t node_alias               # Setup command aliases: /etc/profile.d/node.alias.sh
./node.yml -t node_pip                 # Write /etc/pip.conf mirror (china region)
./node.yml -t node_ulimit              # Setup node resource limits
./node.yml -t node_data                # Setup node primary data directory
./node.yml -t node_admin               # Setup admin user and ssh key
./node.yml -t node_timezone            # Setup node timezone
./node.yml -t node_ntp                 # Setup node NTP server/client
./node.yml -t node_crontab             # Add/overwrite crontab tasks
```
