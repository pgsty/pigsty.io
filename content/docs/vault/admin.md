---
title: Administration
weight: 4984
description: VAULT administration procedures for creation, status checks, scaling, rebuilding, configuration, certificates, backup, recovery, upgrades, and removal.
icon: fa-solid fa-building-columns
module: [VAULT]
categories: [Task]
---

Common VAULT administration procedures:

- [Create a Cluster](#create-a-cluster): initialize VAULT.
- [Check Status](#check-status): inspect cluster, member, and Raft state.
- [Administrator Credentials](#administrator-credentials): use the root token safely.
- [Add Members](#add-members): add members or scale from one to three nodes.
- [Remove Members](#remove-members): retire existing members.
- [Rebuild a Member](#rebuild-a-member): recover from damaged data or replace hardware.
- [Update Configuration](#update-configuration): refresh configuration and certificates.
- [Local proxy](#local-proxy) covers HAProxy backend changes in the four-host example.
- [VIP Endpoint](#vip-endpoint): handle a failed member that holds the VIP, or retire it.
- [Backups](#backups): create snapshots manually and keep off-site copies.
- [Restore a Snapshot](#restore-a-snapshot): roll back data or rebuild after total data loss.
- [Upgrade OpenBao](#upgrade-openbao): update the software package.
- [Destroy a Cluster](#destroy-a-cluster): remove and recreate VAULT.

See the [VAULT FAQ](/docs/vault/faq) for other questions.


------

## Create a Cluster

For [`demo/vault`](/docs/conf/vault/), follow the template guide and verify each [local proxy](#local-proxy). The following alternative uses a Layer 2 VIP for the `vault` group in the [inventory](/docs/setup/config). Resolve its service domain using `node_etc_hosts`. See [Configuration](/docs/vault/config).

```yaml
vault:
  hosts:
    10.10.10.11: { vault_seq: 1 }
    10.10.10.12: { vault_seq: 2 }
    10.10.10.13: { vault_seq: 3 }
  vars: { vault_cluster: vault, node_cluster: vault, vip_enabled: true, vip_vrid: 129, vip_address: 10.10.10.8 }
```

Provision the nodes through NODE, including the VIP, then run [`vault.yml`](/docs/vault/playbook#vaultyml):

```bash
./node.yml  -l vault               # Provision nodes and configure the L2 VIP
./node.yml  -t node_hosts          # Write vault.pigsty into /etc/hosts on all nodes
./vault.yml -l vault               # Create the cluster; bin/vault-add is also available
```

Back up the inventory and `files/pki/` on the admin node as soon as deployment finishes. Store snapshots separately from the seal key. Verify [scheduled backups](#backups) and rehearse recovery in isolation.





------

## Check Status

`/etc/profile.d/bao.sh` points `BAO_ADDR` at `https://127.0.0.1:8200`. For `BAO_CACERT` it selects `/etc/pki/ca.crt` if readable, falling back to `/etc/openbao/tls/ca.crt`.
On a member with the NODE CA installed, a login session such as `dba` or `root` can run the token-free status check.

```bash
bao status                         # No token needed: initialization, seal, HA role, and Raft indexes
```

A healthy standby member produces output similar to:

```text
Key                      Value
---                      -----
Seal Type                static
Recovery Seal Type       shamir
Initialized              true
Sealed                   false
Total Recovery Shares    5
Threshold                3
Version                  2.7.3
Storage Type             raft
Cluster Name             vault
HA Enabled               true
HA Mode                  standby
Active Node Address      https://10.10.10.13:8200
Raft Committed Index     1150
Raft Applied Index       1150
```

If the global CA is unavailable, only root and the `openbao` group can read the fallback TLS directory. Use `sudo -i` to run the check as root in that case.

Raft membership and Autopilot health checks require an administrator token; see [Administrator Credentials](#administrator-credentials):

```bash
bao operator raft list-peers                 # node_id, address, role, and voter status
bao operator raft autopilot state            # Cluster health, fault tolerance, and member health
```

Health checks require no token. Use the VIP on nodes where the domain resolves to it, or check the [local proxy](#local-proxy) if configured.

```bash
curl -s --cacert /etc/pki/ca.crt 'https://vault.pigsty:8200/v1/sys/health?standbyok=true'   # 200 once the answering member is unsealed
curl -s --cacert /etc/pki/ca.crt https://vault.pigsty:8200/v1/sys/leader                    # Current active member address
```

Without `standbyok=true`, only the active member returns `200`: a standby returns `429` and a sealed member `503`. Through the VIP the answering member may be a standby, so probes should pass this parameter.

Grafana's **Vault Overview** shows members, roles, seal status, Raft replication lag, and snapshot times. See [Monitoring](/docs/vault/monitor).





------

## Administrator Credentials

The admin node stores the root token and recovery shares in `files/pki/vault/init.json`. Retrieve the token through a secure channel. Enter it interactively on a member, keep it out of logs and command arguments, and run `unset BAO_TOKEN` when done.

```bash
sudo -i
read -rs -p 'BAO_TOKEN> ' BAO_TOKEN && export BAO_TOKEN      # Paste the root token and press Enter; input is hidden
bao operator raft list-peers
```

The root token has full privileges; use it briefly for administrative tasks only. Give applications policies and AppRoles with the minimum required privileges; see [Usage](/docs/vault/usage#issue-application-credentials).

In auto-unseal mode, the five recovery shares (threshold three) **cannot unseal the service**. They authorize quorum operations such as `bao operator generate-root`, for example to replace a lost root token.





------

## Add Members

### Recommended: Helper Script

```bash
# First add the new member to the inventory's vault group with a unique vault_seq, then run:
bin/vault-add 10.10.10.14
```

The script runs `./vault.yml -l 10.10.10.14`: it issues certificates, distributes the seal key, joins the existing cluster through Raft `retry_join`, unseals automatically, and registers monitoring.
In this example the new member has a higher sequence number than the bootstrap member and skips initialization.

Then refresh existing members' configuration and certificates (and keepalived unicast peers if VIP is enabled):

```bash
./vault.yml -l 'vault,!10.10.10.14' -t vault_config,vault_launch
./node.yml  -l vault -t vip_refresh                # If vip_enabled
```

If configuration or certificates change, `vault_launch` restarts existing members one at a time to apply the updates.


### Scale from One to Three Nodes

If you choose a VIP when scaling to three members, point the service domain at the VIP. Include that address in existing member certificates.

1. Add two members and configure `node_cluster`, `vip_enabled`, `vip_vrid`, and `vip_address` on the `vault` group.
2. Provision nodes and the VIP with `./node.yml -l vault`. Already managed nodes need only `./node.yml -l vault -t node_vip`.
3. Add members: `bin/vault-add 10.10.10.12 10.10.10.13`.
4. Refresh the original member's certificate and configuration. Certificate changes trigger its restart:

   ```bash
   ./vault.yml -l 10.10.10.11 -t vault_config,vault_launch
   ```

5. Point `vault.pigsty` at the VIP in `node_etc_hosts`, then run `./node.yml -t node_hosts` to update all nodes.
6. Verify that `bao operator raft list-peers` shows three voters and `/v1/sys/health?standbyok=true` returns `200` through the VIP (without that parameter, a standby holding the VIP returns `429`).

Check whether a certificate includes the VIP with `openssl x509 -in /etc/openbao/tls/server.crt -noout -ext subjectAltName` as root on the member.
If it does not, delete the corresponding `files/pki/vault/vault-<seq>.crt` on the admin node and repeat step 4.





------

## Remove Members

### Recommended: Helper Script

Make the original cluster's valid `files/pki/vault/init.json` available on the admin node. **Keep every target in the `vault` inventory group** until removal finishes. The wrapper sets `vault_rm_member_only=true` and aborts if you select the entire cluster. If the VIP is enabled, follow [VIP Endpoint](#vip-endpoint) to retire the target from keepalived first.

```bash
bin/vault-rm 10.10.10.13          # Remove 10.10.10.13 from the cluster
```

One surviving member checks all target node IDs and Raft addresses before changing membership. A mismatch aborts the batch. The playbook then runs `bao operator raft remove-peer` sequentially. If retries fail, it stops before the next peer and before local cleanup. Earlier removals stand. Check `bao operator raft list-peers` before retrying.

After success, remove the member from the inventory and refresh the survivors' configuration (and keepalived unicast peers if VIP is enabled; see [Leave the VIP group for good](#vip-endpoint)):

```bash
vi pigsty.yml                     # Remove 10.10.10.13 from vault
./vault.yml -l vault -t vault_config,vault_launch
./node.yml  -l vault -t vip_refresh                # If vip_enabled
```

> [!WARNING] Check fault tolerance
> Removing a member from a three-node cluster leaves two members with **no fault tolerance**. Add a replacement promptly.
> In production, it is safer to add the replacement first, temporarily forming four members, then retire the old member.

> [!WARNING] With a VIP enabled
> `vault-rm` removes only VAULT and leaves the node's VIP alone. If the member being removed holds the VIP, the endpoint goes down at once: [hand the VIP over](#vip-endpoint) first.
> After retiring a member for good, also take its node [out of the VIP group](#vip-endpoint). That is a NODE operation.

> [!TIP] Step down before removing the active member
> Run `bao operator step-down` on the active member with an administrator token. Confirm a new active member before removing the old one. Changing the Raft leader and moving the VIP are separate operations.


### Manual Steps

To preserve local data and snapshots on the removed member:

```bash
./vault-rm.yml -l 10.10.10.13 -e vault_safeguard=false -e vault_rm_data=false   # Remove peer and stop service; retain data
```





------

## Rebuild a Member

Use this procedure when a healthy majority remains and the target host is reachable. Verify that the other members can read existing data and the admin node has a valid `files/pki/vault/init.json`. If the target holds the VIP, [hand it over](#vip-endpoint) first. For a single node, see [Restore a Snapshot](#restore-a-snapshot). `bin/vault-rm <ip>` refuses to remove the only member.

**Keep the inventory unchanged throughout the rebuild.** The first command removes the peer from Raft, stops its service and deletes its local Raft data and snapshots. Only after removal succeeds does the member rejoin at the same address with the original `vault_seq`.

```bash
bin/vault-rm 10.10.10.13 && bin/vault-add 10.10.10.13
```

The rebuilt member synchronizes data from the active member. Even if it has the lowest `vault_seq`, the playbook skips initialization when it detects other initialized members. Confirm that `bao operator raft autopilot state` reports a healthy member before restoring its VIP service.

If the old host is unreachable, ensure it cannot come back online. On a healthy survivor, use an administrator token to run `bao operator raft list-peers`. Check the node ID and address. Run the command below only if the lost member is `vault-3`. Then run `bin/vault-add 10.10.10.13` on the admin node to join an empty replacement at the same address.

```bash
bao operator raft remove-peer vault-3
```





------

## Update Configuration

The playbook generates VAULT configuration. Edit the inventory and rerun it instead of manually changing `/etc/openbao/openbao.hcl`.

```bash
./vault.yml -l vault -t vault_conf,vault_launch     # Refresh config; restart changed members sequentially
```

`vault_launch` starts stopped members in parallel. It restarts previously running members one at a time when their certificates, seal key, server configuration or systemd unit changed in this run. Before restarting an initialized member, it checks **every member in the inventory** for exactly one active and healthy standbys. It stops if the check keeps failing. After each restart it waits for that member to discover a leader.

If a run stopped after writing configuration, restore cluster health and run `./vault.yml -l vault -t vault_restart`. This explicitly rolls previously running members even when the files have not changed. Restarting the VIP holder may briefly interrupt the endpoint.

**Renew certificates**: server certificates default to 20 years. To reissue them, for example after changing the VIP or domain, delete the corresponding certificates on the admin node and run:

```bash
rm -f files/pki/vault/vault-*.crt                   # Remove old certificates; retain private keys
./vault.yml -l vault -t vault_cert,vault_launch     # Reissue, distribute, and restart sequentially
```

**Enable or change the VIP**: the VIP address is part of member certificate SANs. After changing `vip_address`, run `./node.yml -l vault -t node_vip`, then reissue certificates as above.





------

## Local proxy

[`demo/vault`](/docs/conf/vault/) listens on `127.0.0.1:18200` on each host. On a member, `bao status` defaults to the local OpenBao API on `8200`. Test the proxy separately.

After membership or IP changes, verify Raft membership and update `servers` for `openbao` under `haproxy_services`. From the admin node, refresh every proxy host. The command below targets the four-node example.

```bash
./node.yml -i pigsty.yml -l all -t haproxy_config
```

Check each local endpoint for HTTP `200` and `standby: false`. If the check fails, verify local HAProxy, backend addresses and ports, certificate validation, and the Raft election state.

```bash
curl -fsS --cacert /etc/pki/ca.crt https://127.0.0.1:18200/v1/sys/health
```

------

## VIP Endpoint

With a VIP enabled, `vault.pigsty` points to the VIP and the member holding it answers directly. NODE's keepalived manages the VIP and VAULT takes no part in it: the VIP moves on node or keepalived failure, but it does **not follow OpenBao process health**.

After a process crash, systemd tries to restart OpenBao and the member unseals automatically. If the service on the VIP holder remains down or sealed, clients may lose access through the VIP even after Raft elects a new leader. `VaultVipDown` only raises an alert.

**Temporary handoff.** Identify the VIP holder with `ip -4 addr`. Connect directly to the other members and verify they are unsealed, have a leader and can read known data. Stopping keepalived affects every VIP it manages on that node. The example assumes a dedicated node at `10.10.10.13`. Run these checks from the admin node.

```bash
ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=stopped'
curl -fsS --cacert files/pki/ca/ca.crt 'https://vault.pigsty:8200/v1/sys/health?standbyok=true'
```

Verify application reads through the VIP. Once the affected member is healthy, run `ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=started'`.

**Permanent retirement.** `vault-rm` leaves the NODE VIP in place. On a dedicated node, stop and disable keepalived first. Follow [Remove Members](#remove-members) to remove the peer from Raft before editing the inventory and refreshing the remaining peers.

```bash
ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=stopped enabled=no'
```

If the node is being decommissioned altogether, run `bin/node-rm 10.10.10.13` before deleting it from the inventory instead; it stops keepalived as well.





------

## Backups

Each member pulls a full Raft snapshot from the **active** member. Snapshots default to `/data/vault/backup/` (the `backup/` directory under `vault_data`) with mode `0600`.
`/etc/cron.d/vault-backup` runs daily during the 03:00 hour in local time, at minute `(vault_seq × 10) % 60`. A local `flock` serializes jobs on each member. The default retention is seven snapshots.

Run a manual backup on any member. The last line gives the snapshot path. A positive integer changes retention for that run only. The next scheduled run keeps seven again.

```bash
sudo /usr/local/bin/vault-backup
sudo /usr/local/bin/vault-backup 14
sudo journalctl -t vault-backup
```

NODE installs cron (cronie on EL) and logrotate by default. On a minimal image without NODE, install both and check `systemctl is-active cron` (`crond` on EL). The playbook can write the schedule and complete the first backup even when no scheduler is running.

**The VAULT playbooks retrieve a snapshot after initialization and a final one before deleting all cluster data.** Both go into `files/pki/vault/backup/`. If initial retrieval was interrupted, rerun `./vault.yml -l vault`. When the admin node has `init.json` and no `vault-*.snap` in that directory, the lowest-sequence member takes a fresh snapshot for retrieval. Scheduled snapshots stay on the members. Arrange off-site copies of recent snapshots, the matching `unseal.key`, the original `init.json`, the inventory and CA material. Keep snapshots separate from the seal key and rehearse recovery regularly.

For [single-node TDE](/docs/pgsql/admin/tde/), the initial snapshot predates the keys. `pgsql-tde.yml` retrieves a separate `files/pki/vault/backup/vault-tde-<pg_cluster>.snap`. Take a fresh snapshot after key changes and keep a readable copy off site.

> [!CAUTION] Avoid circular dependencies
> If object storage relies on KES keys held in VAULT, keep an independently accessible copy of the snapshots and recovery material.

### Repair Backups

`backup.token` grants read access only to `sys/storage/raft/snapshot`. Successful backups update the time and size in `/var/lib/node_exporter/textfile/vault.prom`. The `vault_backup` tag takes a real snapshot when that file is missing or empty, or when the installed token or script is newer. A failed verification is retried on the next run. This tag alone cannot issue a token and does not take a snapshot on every run.

To repair an invalid token, put the original cluster's valid `files/pki/vault/init.json` back on the admin node and run the following command. Include the lowest-sequence member.

```bash
./vault.yml -l vault -t vault_provision,vault_backup
```

The playbook issues and distributes a new token if the old one is missing, empty, explicitly rejected or has the wrong policies. Lookup errors such as timeouts stop the play. Run `sudo /usr/local/bin/vault-backup` on each member afterward. Verify the new file and [backup metrics](/docs/vault/monitor#metric-collection).


------

## Restore a Snapshot

**Determine the scope of the failure first.** If a healthy Raft majority remains and one member has lost its data, [rebuild that member](#rebuild-a-member). If quorum is lost, check the nodes, network and data mounts. A missing mount can make every member appear uninitialized.

> [!WARNING] Restoration overwrites cluster state
> Pause application writes and verify the target cluster and snapshot time. Restoring discards subsequent changes to keys, tokens and leases. Data encrypted with newer keys may become unreadable. Rehearse in isolation. Preserve the matching `unseal.key` and original administrative credentials. **Never use `-force` to bypass key verification.**

### Roll Back a Working Cluster

1. Identify the **active** member with `bao status`. Copy the chosen snapshot to `/root/restore.snap` on that member, restrict access to root and verify the source and checksum. Keep it outside the retention directory so the next backup cannot prune it.
2. Run `sudo /usr/local/bin/vault-backup` on that member. Confirm success and save the pre-rollback snapshot off-site. In a root login shell on the same member, enter the current cluster's administrator token when prompted.

   ```bash
   (
     set -e
     read -rs -p 'BAO_TOKEN> ' BAO_TOKEN
     test -n "$BAO_TOKEN"
     export BAO_TOKEN
     bao operator raft snapshot restore /root/restore.snap
   )
   ```

3. Wait for Raft to synchronize. Use credentials valid at the snapshot time to [verify recovery](#verify-recovery). On an error, check cluster state, snapshot integrity and the seal key before deciding how to proceed.

### Rebuild After Total Data Loss

Use this procedure only after confirming that the original data is unrecoverable, the old members cannot come back online and the target storage is empty. It covers a single node or a three-member cluster rebuilt with the original inventory. Isolate application traffic until verification is complete. Run admin-node commands from the Pigsty project root. **If any step fails, stop and investigate before continuing.**

1. **Prepare the original material.** Verify the original snapshot, inventory and CA. Put the matching 32-byte `unseal.key` and original `init.json` back in `files/pki/vault/`. If `/root/vault-init.json` or its `.tmp` file remains on the bootstrap member, follow the [initialization checks](/docs/vault/playbook#vaultyml) to inspect and preserve it before proceeding.

2. **Archive the old material on the admin node.** Any of `init.json`, `backup.token` or `backup/vault-*.snap` blocks an empty bootstrap. Move all three outside the active directory, leaving `unseal.key` in place. Record the archive path printed below and use the same Bash session for subsequent admin-node commands.

   ```bash
   pki=files/pki/vault
   archive=$(mktemp -d files/pki/vault-orig.XXXXXXXX) && (
     set -e
     test -s "$pki/init.json"
     test "$(wc -c < "$pki/unseal.key")" -eq 32
     for item in init.json backup.token backup; do
       if [ -e "$pki/$item" ]; then mv "$pki/$item" "$archive/"; fi
     done
     printf '%s\n' "$archive"
   )
   ```

3. **Bootstrap a temporary empty cluster.** Confirm the archive succeeded and run `./vault.yml -l vault` on the admin node. The new `init.json` and initial snapshot belong to the temporary cluster. Use the original snapshot selected in step 1 for the restore.

4. **Restore into the temporary cluster.** Place the original snapshot at `/root/restore.snap` with mode `0600` on the temporary cluster's active member. In a root login shell run the following command and enter the **temporary cluster's** root token. Once the restore succeeds, the temporary credentials stop working and the credentials valid at the snapshot time take effect.

   ```bash
   (
     set -e
     read -rs -p 'BAO_TOKEN> ' BAO_TOKEN
     test -n "$BAO_TOKEN"
     export BAO_TOKEN
     bao operator raft snapshot restore /root/restore.snap
   )
   ```

5. **Restart every member in sequence.** After confirming the restore succeeded, run this on the admin node. OpenBao 2.7.3 needs to reload Raft TLS identities after a cross-cluster restore. Members may temporarily fail to recognize each other. Check cluster health after all have restarted. The normal `vault_restart` health checks may stop the rollout during this transition.

   ```bash
   ansible vault -b -f 1 -m systemd -a 'name=openbao state=restarted'
   ```

6. **Restore the original administrative credentials.** Check that `$archive` points to the directory from step 2 on the admin node. Keep the temporary files separate and reinstall the original `init.json` and backup token if available. If you opened a new shell, set `pki` and `archive` again first.

   ```bash
   (
     set -e
     test -s "${archive:?}/init.json"
     test "${pki:?}" = files/pki/vault
     tmp=$(mktemp -d files/pki/vault-temp.XXXXXXXX)
     mv "$pki/init.json" "$pki/backup.token" "$pki/backup" "$tmp/"
     install -m 0600 "$archive/init.json" "$pki/init.json"
     if [ -s "$archive/backup.token" ]; then
       install -m 0600 "$archive/backup.token" "$pki/backup.token"
     fi
     install -d -m 0700 "$pki/backup"
   )
   ```

### Verify Recovery

- Use `bao status -format=json` to compare `cluster_id` with the original cluster and check each member’s seal state and role. Use the original administrator credentials for `bao operator raft list-peers` and `bao operator raft autopilot state`. Expect three voters, one active member, `Healthy true` and `Failure Tolerance 1` on a three-member cluster. A single node has one vote and zero failure tolerance.
- Read a known KV value and use Transit to decrypt pre-snapshot ciphertext through each member and through the client endpoint. Compare the results with the recovery point.
- Run `./vault.yml -l vault -t vault_provision,vault_backup` on the admin node. Follow [Repair Backups](#repair-backups) to confirm that each member can produce a fresh snapshot. Check monitoring before resuming traffic.

If initialization fails after unsealing, make sure `openbao` can write to the original audit directory `/var/log/openbao/`. Snapshots include the audit device configuration. Keep auditing enabled while correcting permissions. Bring dependent services back in order, for example VAULT → KES → Silo → pgBackRest → PostgreSQL.





------

## Upgrade OpenBao

The Pigsty Infra repository provides `openbao`. Upgrades are manual; refresh the local repository and take a snapshot first:

1. Run `sudo /usr/local/bin/vault-backup` on a member and copy the snapshot to a secure location.
2. Upgrade **standby** members one at a time: update the package, run `systemctl restart openbao`, wait for `bao status` to show unsealed and Autopilot to report the member healthy, then proceed.
3. Upgrade the **active** member last. Its restart triggers a new active election.

The VIP endpoint is briefly unavailable while the member holding the VIP restarts. [Hand the VIP over](#vip-endpoint) first if that matters.

```bash
ansible 10.10.10.12 -b -m package -a 'name=openbao state=latest'   # Upgrade one member's package
ansible 10.10.10.12 -b -m systemd -a 'name=openbao state=restarted'
```

Before a major upgrade, read the [OpenBao release notes](https://openbao.org/docs/release-notes/) and upgrade guide.





------

## Destroy a Cluster

Use [`vault-rm.yml`](/docs/vault/playbook#vault-rmyml) or `bin/vault-rm` to destroy the whole cluster.

> [!CAUTION] Destructive operation
> Without a recoverable snapshot and the matching seal key, destroying VAULT makes dependent encrypted data and backups permanently unreadable.
> Confirm that no consumers still use VAULT and that the admin node's `files/pki/vault/` is intact. Local snapshots are deleted with member data; the playbook retrieves a final snapshot first.

```bash
bin/vault-rm    # Type the literal vault to confirm whole-cluster removal
# ./vault-rm.yml -l vault -e vault_safeguard=false    # Equivalent command (without interactive cluster-name prompt)
```

By default, whole-cluster removal attempts to list `tde/*` and `kes/*` consumers and pauses for five seconds. A failed lookup only raises a warning. Check dependencies yourself. The playbook verifies that the admin node and all members have matching 32-byte regular seal key files using SHA-256. With `--check`, the playbook verifies the keys and skips the snapshot.

Before deleting data the playbook retrieves a final snapshot to `files/pki/vault/backup/` on the admin node (mode `0600`). It stops the service and removes `raft/` and `backup/` under `vault_data` along with managed service files. It preserves the parent directory, unrelated files, audit logs and admin node key material. Whole-cluster removal skips `raft remove-peer`.

A failed final snapshot stops deletion. Only consider skipping both the key check and the final snapshot for a broken or never-initialized cluster if you accept losing that recovery option.

```bash
./vault-rm.yml -l vault -e vault_safeguard=false --skip-tags vault_snapshot   # Remove without a final snapshot
```

**Create a new empty cluster.** If you intend to start empty, follow step 2 of [Rebuild After Total Data Loss](#rebuild-after-total-data-loss) to archive the existing `init.json`, `backup.token` and `backup/` outside `files/pki/vault/`. Then run `./vault.yml -l vault`. If `init.json` is already offline, leave it there and omit its presence check in that example. Keeping `unseal.key` alone allows initialization. Preserve the original key for old snapshots.
