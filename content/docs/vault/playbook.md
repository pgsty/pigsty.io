---
title: Playbooks
weight: 4983
description: Manage VAULT with predefined Ansible playbooks and common administration commands.
icon: fa-solid fa-scroll
module: [VAULT]
categories: [Task]
---

VAULT provides two playbooks: [`vault.yml`](#vaultyml) creates, updates, and scales clusters, while [`vault-rm.yml`](#vault-rmyml) removes members or the whole cluster.
The helper scripts [`bin/vault-add`](#helper-scripts) and [`bin/vault-rm`](#helper-scripts) wrap these playbooks.


--------

## `vault.yml`

Source: [`vault.yml`](https://github.com/pgsty/pigsty/blob/main/vault.yml)

Installs, configures, and starts OpenBao in the hardcoded `vault` group. It is idempotent: repeated runs reconcile configuration changes without reinitializing the cluster.

[`vault.yml`](https://github.com/pgsty/pigsty/blob/main/vault.yml) provides these task subsets:

- `id`: derive node identity and variables through `node_id`.
- `vault_assert`: validate member IDs, data paths, ports, and audit log retention; derive instance names and members (always runs).
- `vault_install`: install `openbao` and ensure the `openbao` system user exists.
- `vault_dir` checks existing storage before creating directories. It rejects symlinks and nonempty directories without an `openbao`-owned `raft/`.
- `vault_config`: generate VAULT configuration.
  - `vault_cert`: issue and distribute TLS certificates.
    - `vault_cert_issue`: issue server certificates with Pigsty CA on the admin node.
    - `vault_cert_copy`: copy the CA certificate, server certificate, and private key to members.
  - `vault_seal`: generate and distribute the static seal key; abort if an existing member key differs from the admin node's key.
  - `vault_conf`: render `openbao.hcl`, the systemd unit, `bao` client environment, and log rotation configuration.
- `vault_launch` starts stopped members in parallel. It rolls previously running members only when certificates, the seal key, server configuration or systemd unit changed in this run.
- `vault_restart` explicitly rolls running members after an interrupted configuration update. Both restart paths require one active and all remaining members on standby across the entire group before restarting an initialized member.
- `vault_init` initializes once on the lowest-sequence member. It waits for selected members to unseal and discover the leader, then compares cluster IDs when multiple members are selected.
- `vault_provision` configures `secret/` (KV v2), `transit/`, AppRole and a backup token on the lowest-sequence member. Conflicting mount types or KV versions stop the play and leave existing mounts in place.
- `vault_backup` distributes a nonempty backup token and installs the script and schedule. It tests a real snapshot on first use and after token or script changes, retrying failed tests on reruns. See [Repair Backups](/docs/vault/admin#repair-backups).
- `vault_register` (aliases `register`, `add_metrics`): register members with VictoriaMetrics.

`vault_init` runs `bao operator init` only when **all** these conditions hold:

1. The current member has the lowest `vault_seq` in `vault`.
2. Every member is reachable and reports that it is uninitialized.
3. The admin node has no `init.json`, `backup.token` or `backup/vault-*.snap` under `files/pki/vault/`, and the bootstrap member has no pending initialization files.

The original `unseal.key` alone allows an interrupted first deployment to resume. With existing cluster material, the playbook will not generate a replacement seal key. If initialization status is uncertain, check connectivity, storage paths and mounts first. Follow [Restore a Snapshot](/docs/vault/admin#restore-a-snapshot) only after confirming data loss.

The bootstrap member writes `/root/vault-init.json.tmp` under `umask 077` and renames it to `/root/vault-init.json`. Rerun to resume an interrupted fetch. The admin copy is `init.json` with mode `0600`. Before deleting the member copy, the role checks for a root token in `root_token` and five nonempty shares in `recovery_keys_b64`. If checksums differ, it stops and retains both copies. If only the `.tmp` file remains, verify its origin and completeness before saving it under the final name with mode `0600`.

After provisioning creates `backup.token`, you can take `init.json` offline. A full run then reports that it is skipping `vault_provision`. Return a valid `init.json` before repairing tokens or removing individual members. Check mode skips initialization, restarts and snapshots.



--------

## `vault-rm.yml`

Source: [`vault-rm.yml`](https://github.com/pgsty/pigsty/blob/main/vault-rm.yml)

Removes members or the whole cluster. [`vault-rm.yml`](https://github.com/pgsty/pigsty/blob/main/vault-rm.yml) provides these task subsets:

- `vault_safeguard` blocks removal by default. Set `vault_safeguard=false` explicitly. A typo or skipping this tag leaves the default protection in place.
- `vault_consumer` attempts to list `tde/*` and `kes/*` consumers before whole-cluster removal. Lookup failures only raise a warning. Verify dependencies independently.
- `vault_pause`: pause five seconds to allow cancellation with Ctrl-C.
- `vault_snapshot` checks matching 32-byte seal key files and SHA-256 digests on the admin node and every member before deleting data for the entire group. It retrieves a final snapshot to `files/pki/vault/backup/` (mode `0600`) and stops on failure. Check mode verifies only the keys.
- `vault_leave` checks every target node ID and Raft address on one survivor before removing peers sequentially. On exhausted retries it stops before the next peer or local cleanup. Earlier removals stand.
- `vault_deregister` (aliases `deregister`, `rm_metrics`): remove members from VictoriaMetrics targets.
- `vault_svc`: remove the backup cron job and metrics, then stop and disable `openbao`.
- `vault_data` removes `raft/` and `backup/` under `vault_data` and managed service files. It preserves the parent and unrelated files. This tag includes consumer checks, the pause, the snapshot or peer removal, and shutdown. The playbook aborts if you specify `--skip-tags vault_svc` while deleting data.
- `vault_pkg`: uninstall `openbao`; explicitly enable with `vault_rm_pkg=true`.

The playbook uses [`vault_remove`](https://github.com/pgsty/pigsty/blob/main/roles/vault_remove) and supports:

- [`vault_safeguard`](/docs/vault/param#vault_safeguard): block removal when `true`; default `true`.
- [`vault_rm_data`](/docs/vault/param#vault_rm_data): delete VAULT data; default `true`.
- [`vault_rm_pkg`](/docs/vault/param#vault_rm_pkg): uninstall `openbao`; default `false`.

If the run targets every member of `vault`, it is treated as whole-cluster removal. Otherwise, it is partial removal and the selected members must first leave Raft.
Every selected member must be reachable before removal begins; an unreachable member aborts the playbook.
Peer removal uses the root token in the admin node's `init.json`, so members being removed **must remain in the inventory's `vault` group during execution**.

> [!CAUTION] Destructive operation
> Removing the whole VAULT cluster destroys all its keys. Databases, objects, and **all their backups** encrypted with them become permanently unreadable unless VAULT can be restored from a snapshot and `files/pki/vault/unseal.key`.
> `vault_rm_data` defaults to `true`, so local snapshots are deleted with member data. The playbook first retrieves a final snapshot to the admin node. Verify that `files/pki/vault/` is intact before proceeding.
> `--skip-tags vault_snapshot` bypasses both key checks and the final snapshot. Reserve it for a broken or never-initialized cluster when you accept the risk of losing the recovery option.

The admin node's `files/pki/vault/` (seal key, initialization material, initial and final snapshots) and members' `/var/log/openbao/` audit logs are never deleted.



--------

## Command Reference

**Installation and configuration:**

```bash
./vault.yml -l vault                              # Create or update the vault cluster
./vault.yml -l vault --check                      # Preview proposed changes
./vault.yml -l vault -t vault_conf,vault_launch   # Refresh configuration; restart members sequentially as needed
./vault.yml -l vault -t vault_cert,vault_launch   # Reissue/distribute certificates; restart sequentially as needed
./vault.yml -l vault -t vault_restart    # Finish an interrupted rollout once healthy
./vault.yml -l vault -t vault_backup    # Distribute the existing backup token, script and schedule
./vault.yml -l vault -t vault_provision,vault_backup    # Repair and distribute the token using init.json
./vault.yml -l vault -t vault_register            # Register monitoring targets again
./vault.yml -l 10.10.10.14                        # Add a new member to the existing cluster
```

**Removal and cleanup:**

```bash
./vault-rm.yml -l 10.10.10.13 -e vault_safeguard=false                       # Remove peer, stop service, delete local data
./vault-rm.yml -l 10.10.10.13 -e vault_safeguard=false -e vault_rm_data=false # Remove peer and stop service, retain local data
./vault-rm.yml -l vault -e vault_safeguard=false                             # Destroy the whole cluster
./vault-rm.yml -l vault -e vault_safeguard=false -e vault_rm_pkg=true        # Destroy cluster and uninstall package
```



--------

## Helper Scripts

```bash
bin/vault-add                  # Create/update the whole cluster; equivalent to ./vault.yml -l vault
bin/vault-add 10.10.10.14      # Add members (multiple IPs accepted)
bin/vault-rm                   # Destroy the whole cluster (prompts for cluster name 'vault' before countdown)
bin/vault-rm 10.10.10.13       # Shrink only: remove specified members (passes -e vault_rm_member_only=true; aborts if all members selected)
```

Both scripts validate each IPv4 address against the `vault` inventory group. Separate multiple addresses with spaces. One invalid argument aborts the command. Bare `bin/vault-rm` requires the literal confirmation `vault`. With IP arguments it refuses to remove the entire group, including the only member of a single-node cluster.
After adding or removing members, the scripts remind you to refresh the remaining members' configuration, and to refresh keepalived peers if VIP is enabled:

```bash
./vault.yml -l 'vault,!10.10.10.14' -t vault_config,vault_launch
./node.yml  -l vault -t vip_refresh   # If vip_enabled, refresh VIP unicast peers
```

With [`demo/vault`](/docs/conf/vault/), also update the backend list in `haproxy_services` after membership changes and [refresh all local proxies](/docs/vault/admin/#local-proxy).



--------

## Safeguards

VAULT includes safeguards for deployment and removal:

| Safeguard | Purpose |
|:---|:---|
| Initialization guard | All members reachable and uninitialized, no admin history or pending bootstrap files |
| Seal key validation | Abort if a member's existing key differs from the admin node's key |
| Sequential restart | Start stopped members first and roll initialized members only after health checks |
| Removal safeguard | `vault_safeguard` defaults to `true`; requires an explicit command-line override |
| Consumer warning | Try to list `tde/*` and `kes/*` consumers before whole-cluster removal. A failed query only warns |
| Abort on peer removal failure | Stop if `raft remove-peer` fails, preventing stale members from silently reducing fault tolerance |
| Preserve trust roots | Never delete `files/pki/vault/` on the admin node; retrieve the final snapshot there |
{.full-width}

Regardless of safeguard settings, recheck `bao status`, Raft membership, and fault tolerance after a real run. Playbook success does not replace runtime validation.
