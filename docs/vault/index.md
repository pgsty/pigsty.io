# Module: VAULT

> Deploy an OpenBao secrets management cluster with Pigsty for centralized KMS and secrets storage for transparent encryption, object encryption, and applications.

---

LLMS index: [llms.txt](/llms.txt)

---

[OpenBao](https://openbao.org/) is an open-source key and secrets management system (MPL-2.0), forked by the community after HashiCorp Vault adopted the BSL license and hosted by the Linux Foundation. Its API is largely compatible with Vault.
Pigsty's **VAULT** module deploys an OpenBao cluster in the fixed `vault` group as the deployment's KMS (key management service) and secrets store. Pigsty manages TLS, auto-unseal, the HA endpoint, backups, monitoring, and lifecycle.

VAULT is generally available in v4.7.0. OpenBao listens directly on the service port. The three-member example uses a NODE-managed VIP.
> **Automatic integration is not yet implemented** for PGSQL `pg_tde` or MINIO KES; manual configuration is required. Test thoroughly in your own environment before production use, especially snapshot recovery.

VAULT follows the naming convention of the MINIO module and Silo engine: Pigsty uses the module name (`vault` group, `vault_*` parameters, `vault.yml` playbook, and `files/pki/vault/` directory), while the OS uses the engine name (`openbao.service`, `/etc/openbao/`, and the `bao` CLI).


--------

## Capabilities

The VAULT module currently provides:

- **Topology determines mode**: one member for labs, three for production, with no separate mode parameter. OpenBao's built-in Raft storage requires neither ETCD nor an external database.
- **Auto-unseal**: a 32-byte static seal key is generated on the admin node and distributed to members. Nodes unseal automatically after a restart, without manual key-share entry.
- **Safe initialization**: only the member with the lowest `vault_seq` runs `bao operator init`, once, after probing every member. Scaling or rebuilding a member cannot accidentally bootstrap a second empty cluster.
- **TLS throughout**: Pigsty CA signs server certificates, with TLS 1.3 as the minimum. Clients use `https://vault.pigsty:8200`.
- **HA endpoint**: reuses NODE's L2 VIP. OpenBao listens on all addresses, so the member holding the VIP answers directly, and a standby forwards requests to the active member.
- **Ready to use**: `secret/` (KV v2), `transit/` (encryption as a service), and `approle` authentication are enabled by default.
- **Rolling updates**: changes to configuration, certificates, the seal key, or the systemd unit restart members one at a time, waiting for each to rejoin before proceeding.
- **Daily snapshots**: each member retrieves a Raft snapshot from the active member daily and retains seven locally. An initial snapshot is taken immediately after initialization and retrieved to the admin node.
- **Observability**: Prometheus metrics over HTTPS, 14 recording rules, seven alerts, and a Vault Overview dashboard. Service and backup logs go to VictoriaLogs.
- **Removal safeguards**: `vault_safeguard` is **enabled by default**, like MYSQL's `mysql_safeguard: true`. Removal never touches key material on the admin node.


--------

## Architecture

VAULT depends on [`NODE`](/docs/node/) for node management, repositories, the shared CA, and L2 VIP, and on [`INFRA`](/docs/infra/) for VictoriaMetrics, VictoriaLogs, Grafana, and Alertmanager.
It does not depend on [`ETCD`](/docs/etcd/) or [`PGSQL`](/docs/pgsql/). PGSQL (`pg_tde` transparent encryption) and MINIO (KES server-side encryption) are planned consumers.

```mermaid
flowchart LR
    subgraph CONSUMER [Consumers]
        app[Applications]
        tde["PGSQL pg_tde<br>(planned)"]
        kes["MINIO KES<br>(planned)"]
    end

    subgraph VAULT [VAULT]
        entry["vault.pigsty:8200<br>L2 VIP"]
        bao["OpenBao × 3<br>Raft consensus"]
    end

    subgraph NODE [NODE]
        node["Repositories / CA / VIP"]
    end

    CONSUMER -->|HTTPS| VAULT -->|depends on| NODE
    entry --> bao

    style CONSUMER fill:#3E668F,stroke:#2d4a66,color:#fff
    style VAULT fill:#5B9CD5,stroke:#4178a8,color:#fff
    style NODE fill:#FCDB72,stroke:#d4b85e,color:#333

    style app fill:#2d4a66,stroke:#1e3347,color:#fff
    style tde fill:#2d4a66,stroke:#1e3347,color:#fff,stroke-dasharray: 5 5
    style kes fill:#2d4a66,stroke:#1e3347,color:#fff,stroke-dasharray: 5 5
    style entry fill:#4178a8,stroke:#2d5a7a,color:#fff
    style bao fill:#4178a8,stroke:#2d5a7a,color:#fff
    style node fill:#d4b85e,stroke:#b89a4a,color:#333
```

A Pigsty deployment needs only one VAULT cluster. Consumers access it through the same domain, with separate mounts, policies, and credentials for isolation.

The trust roots reside on the admin node: the seal key, root token, and recovery keys are stored in `files/pki/vault/`, alongside the Pigsty CA private key at `files/pki/ca/ca.key`.
This follows Pigsty's existing security model: **backing up `files/pki` preserves all trust roots**.


--------

## Components and Ports

| Component | Purpose | Endpoint |
|:---|:---|:---|
| OpenBao API | Client access, Prometheus metrics | `0.0.0.0:8200` (node IP, VIP, and loopback) |
| OpenBao Raft | Raft replication, elections, and request forwarding | `<node-IP>:8201` |
| `vault-backup` | Daily Raft snapshot script scheduled by cron | `/usr/local/bin/vault-backup` |
| `bao` | OpenBao CLI; environment set by `/etc/profile.d/bao.sh` | Local node |
{.full-width}

OpenBao listens on all addresses. With a VIP, the member holding it answers directly and, if it is a standby, forwards the request to the active member. The client port is therefore always `8200` in both lab and production deployments.
NODE manages the VIP itself; VAULT only adds it to the certificate SAN.


--------

## Limitations

VAULT deliberately provides a small, fixed platform. Review these current limitations before use:

- **No automatic consumer integration yet**: mounts, policies, and credentials for PGSQL `pg_tde` and MINIO KES require manual configuration. The prefixes `tde/<pg_cluster>` and `kes/<minio_cluster>` are reserved for them.
- **Static seal security boundary**: the auto-unseal key resides on member nodes and cannot protect against a compromised VAULT or admin node. It protects leaked data disks, backups, and snapshots; see the [FAQ](/docs/vault/faq/#is-auto-unseal-secure).
- **Long-lived credentials**: the root token remains on the admin node. Backup tokens last ten years, comparable to Pigsty certificates; no agent or renewal component is introduced.
- **No declarative application objects**: there is no `vault_apps` parameter. Create application policies and AppRoles manually with `bao`.
- **Routine snapshots remain local**: each member retains seven. The initial snapshot and the final snapshot before whole-cluster removal are retrieved automatically to the admin node. Other off-site replication is an operator responsibility, and recovery is manual.
- **The VIP does not follow OpenBao health**: NODE's keepalived manages the VIP and moves it only on node or keepalived failure. If OpenBao stays unavailable on the member holding the VIP, [hand the VIP over manually](/docs/vault/admin/#vip-endpoint).
- **No external Vault management**: existing HashiCorp Vault deployments and managed KMS services are not adopted.


--------

## Platform Support

The Pigsty Infra repository provides `openbao` (currently `2.7.3`, official native builds). It is included in the `infra-extra` package alias (rather than the default `infra-package`; add `openbao` or `infra-extra` to [`repo_extra_packages`](/docs/infra/param/#repo_extra_packages) when building a local offline repository) and covers all supported platforms:

| Architecture | Supported Systems |
|:---|:---|
| `x86_64` | EL 8/9/10, Debian 12/13, Ubuntu 22/24/26 |
| `aarch64` | EL 8/9/10, Debian 12/13, Ubuntu 22/24/26 |
{.full-width}


--------

## Documentation

| Document | Description |
|:---|:---|
| [Configuration](/docs/vault/config/) | Single-node and three-node topologies, VIP, DNS, key material, and filesystem layout |
| [Parameters](/docs/vault/param/) | Nine public parameters and fixed conventions |
| [Playbooks](/docs/vault/playbook/) | Tasks, tags, and commands for `vault.yml` and `vault-rm.yml` |
| [Administration](/docs/vault/admin/) | Create, scale, rebuild members, renew certificates, back up, restore, and remove |
| [Usage](/docs/vault/usage/) | KV, Transit, and AppRole through `bao` and the HTTP API |
| [Monitoring](/docs/vault/monitor/) | Dashboards, scraping, logs, and alerts |
| [Metrics](/docs/vault/metric/) | Recording rules and common raw metrics |
| [FAQ](/docs/vault/faq/) | Cluster sizing, auto-unseal, initialization guards, and troubleshooting |
{.full-width}


--------

## Quick Start

Define the `vault` group in the [inventory](/docs/setup/config/), and resolve `vault.pigsty` to its member:

```yaml
all:
  children:
    vault: { hosts: { 10.10.10.10: { vault_seq: 1 } }, vars: { vault_cluster: vault } }
  vars:
    node_etc_hosts: [ '10.10.10.10 vault.pigsty' ]   # All nodes access vault through this domain
```

After provisioning [`NODE`](/docs/node/), run [`vault.yml`](/docs/vault/playbook/#vaultyml):

```bash
./node.yml  -t node_hosts          # Write vault.pigsty into /etc/hosts on all nodes
./vault.yml -l vault               # Deploy the vault cluster (or use bin/vault-add)
```

[`deploy.yml`](/docs/setup/playbook/) automatically deploys a predefined `vault` group, so a separate `vault.yml` run is unnecessary.

To deploy VAULT on its own, use the four-node [`demo/vault`](/docs/conf/vault/) template: one INFRA node plus a three-member cluster with an L2 VIP. Run `./configure -c demo/vault`, then `./deploy.yml`.

After deployment, run `bao status` directly on a member to check cluster status (`/etc/profile.d/bao.sh` prefers the world-readable `/etc/pki/ca.crt`, so it works out of the box for both `dba` and `root`):

```bash
bao status                         # Healthy: Initialized=true, Sealed=false
```

The root token is stored on the admin node in `files/pki/vault/init.json`. See [Usage](/docs/vault/usage/) to get started; open **Vault Overview** in Grafana to inspect the cluster.

---

Section pages:

- [Configuration](/docs/vault/config/): Choose a single-node or three-node VAULT topology and configure the HA VIP endpoint and service domain.
- [Parameters](/docs/vault/param/): VAULT exposes nine parameters; other conventions are fixed or derived from the topology.
- [Playbooks](/docs/vault/playbook/): Manage VAULT with predefined Ansible playbooks and common administration commands.
- [Administration](/docs/vault/admin/): VAULT administration procedures for creation, status checks, scaling, rebuilding, configuration, certificates, backup, recovery, upgrades, and removal.
- [Usage](/docs/vault/usage/): Use VAULT through bao and HTTP APIs for KV secrets, Transit encryption, and AppRole credentials.
- [Monitoring](/docs/vault/monitor/): VAULT dashboards, metric collection, log queries, and alert rules.
- [Metrics](/docs/vault/metric/): VAULT labels, 14 recording rules, and raw OpenBao metrics used by the monitoring dashboard.
- [FAQ](/docs/vault/faq/): Frequently asked questions about Pigsty's VAULT module.
