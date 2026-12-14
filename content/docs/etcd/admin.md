---
title: Administration
weight: 3430
description: 'etcd cluster management SOP: create, destroy, scale, config, and RBAC.'
icon: fa-solid fa-building-columns
module: [ETCD]
categories: [Task]
---


Use these standard procedures to administer etcd:

- [Create Cluster](#create-cluster): Initialize an etcd cluster
- [Destroy Cluster](#destroy-cluster): Destroy an etcd cluster
- [CLI Environment](#cli-environment): Configure etcd client to access server cluster
- [RBAC Authentication](#rbac-authentication): Use etcd RBAC auth
- [Reload Config](#reload-config): Update etcd server member list for clients
- [Add Member](#add-member): Add new member to existing etcd cluster
- [Remove Member](#remove-member): Remove member from etcd cluster
- [Utility Scripts](#utility-scripts): Simplify ops with `bin/etcd-add` and `bin/etcd-rm`

For more, refer to [FAQ: ETCD](/docs/etcd/faq/).

----

## Create Cluster

Define `etcd` cluster in [**config inventory**](/docs/setup/config/):

```yaml
etcd:
  hosts:
    10.10.10.10: { etcd_seq: 1 }
    10.10.10.11: { etcd_seq: 2 }
    10.10.10.12: { etcd_seq: 3 }
  vars: { etcd_cluster: etcd }
```

Run [`etcd.yml`](/docs/etcd/playbook#etcdyml) playbook:

```bash
./etcd.yml  # initialize etcd cluster
```

> [!NOTE] Architecture Change: Pigsty v3.6+
> Since v3.6, `etcd.yml` installs clusters and adds members. It does not remove them. Use the dedicated `etcd-rm.yml` for all removals.

For production etcd clusters, enable the safeguard [`etcd_safeguard`](/docs/etcd/param#etcd_safeguard) to prevent accidental deletion.



----

## Destroy Cluster

Use the dedicated [`etcd-rm.yml`](/docs/etcd/playbook#etcd-rmyml) playbook to destroy an Etcd cluster. The default `etcd_rm_data: true` deletes local data and configuration. First, confirm that no PostgreSQL cluster still uses it as DCS. Verify a recent backup and check the exact target name.

```bash
./etcd-rm.yml -l etcd                            # Destroy the entire Etcd cluster after confirmation
./etcd-rm.yml -l etcd -e etcd_safeguard=false   # Override only when the inventory enables the safeguard
```

Or use utility script:

```bash
bin/etcd-rm                           # remove entire etcd cluster
```

The removal playbook respects [`etcd_safeguard`](/docs/etcd/param#etcd_safeguard). If this parameter is `true`, the playbook aborts before any cluster-leave, deregistration, service-stop, or file-deletion operation. The default is `false`. The absence of an explicit override does not confirm removal.

> [!WARNING] Warning
> Before you remove the etcd cluster, make sure no PostgreSQL cluster uses it as DCS. Otherwise, PostgreSQL HA will fail.




----

## CLI Environment

Pigsty uses the etcd v3 API by default. Etcd v3.6+ removed the v2 API. Pigsty automatically configures `/etc/profile.d/etcdctl.sh` on etcd nodes. The shell loads this environment script at login.

Example client env config:

```bash
alias e="etcdctl"
alias em="etcdctl member"
export ETCDCTL_ENDPOINTS=https://10.10.10.10:2379
export ETCDCTL_CACERT=/etc/etcd/ca.crt
export ETCDCTL_CERT=/etc/etcd/server.crt
export ETCDCTL_KEY=/etc/etcd/server.key
```

Since v4.0, Pigsty enables RBAC authentication for etcd by default. User authentication is still required:

```bash
export ETCDCTL_USER="root:$(cat /etc/etcd/etcd.pass)"
```

After you configure the client environment, run etcd CRUD operations:

```bash
e put a 10 ; e get a; e del a   # basic KV ops
e member list                    # list cluster members
e endpoint health                # check endpoint health
e endpoint status                # view endpoint status
```



----

## RBAC Authentication

Since v4.0, Pigsty enables etcd RBAC authentication by default. During cluster initialization, the `etcd_auth` task creates the root user and enables authentication.

Set the **root user password** with [`etcd_root_password`](/docs/etcd/param#etcd_root_password). The default is `Etcd.Root`. Pigsty stores it in `/etc/etcd/etcd.pass` with `0640` permissions. Root owns the file, and the etcd group can read it.

**We strongly recommend that you change the default password in global configuration (`all.vars`) for production:**

```yaml
all:
  vars:
    etcd_root_password: 'YourSecurePassword'  # global parameter (Level G), change default

etcd:
  hosts:
    10.10.10.10: { etcd_seq: 1 }
    10.10.10.11: { etcd_seq: 2 }
    10.10.10.12: { etcd_seq: 3 }
  vars:
    etcd_cluster: etcd
```

**Client auth methods:**

```bash
# Method 1: env vars (recommended, auto-configured in /etc/profile.d/etcdctl.sh)
export ETCDCTL_USER="root:$(cat /etc/etcd/etcd.pass)"

# Method 2: command line
etcdctl --user root:YourSecurePassword member list
```

**Patroni and etcd auth:**

Patroni uses [`pg_etcd_password`](/docs/pgsql/param#pg_etcd_password) as the etcd connection password. When the value is empty, Citus uses `pg_shard` as the password. Other modes use `pg_cluster`. In production, set a separate etcd password for each PostgreSQL cluster.



----

## Reload Config

After you add or remove etcd members, update the service endpoint references. Update these etcd references in Pigsty:

| Config Location | Config File | Update Method |
|:--------|:--------|:--------|
| etcd member config & env | `/etc/etcd/etcd.conf`, `/etc/profile.d/etcdctl.sh` | `./etcd.yml -l '<member-ip>' -t etcd_conf,etcd_launch` |
| INFRA client config | `/etc/profile.d/etcdctl.sh`, `/infra/conf/patronictl.yml` | `./infra.yml -t env_etcd,env_patroni` |
| Patroni DCS config | `/etc/patroni/patroni.yml` | `./pgsql.yml -t pg_conf,patroni_reload -e pg_reload=true` |
| VIP-Manager config | `/etc/default/vip-manager.yml` | `./pgsql.yml -t pg_vip -e pg_reload=true` |
{.wide .expand}

**Refresh existing etcd member config and client env:**

Work on one existing member at a time. Replace `<member-ip>` with its inventory IP. After each restart, run `etcdctl endpoint health --cluster` on a node with etcd client credentials. Wait for every endpoint to report healthy before restarting the next member.

```bash
./etcd.yml -l '<member-ip>' -t etcd_conf,etcd_launch         # refresh config and restart this member
./etcd.yml -t etcd_conf                                      # refresh /etc/etcd/etcd.conf, etcd.pass, etcd.service, and /etc/profile.d/etcdctl.sh only
```

`env_etcd` updates `/etc/profile.d/etcdctl.sh` on standalone INFRA nodes and preserves existing files on hosts that also belong to `etcd`. Use `etcd_conf` on colocated members to refresh endpoints, certificate paths, and the authentication environment. If a new login reports `etcdserver: user name is empty`, check membership and file permissions, rerun `etcd_conf` on that member, and log in again. The `env_patroni` tag updates `/infra/conf/patronictl.yml`.

**Refresh INFRA node client config:**

```bash
./infra.yml -t env_etcd,env_patroni                          # refresh /etc/profile.d/etcdctl.sh and /infra/conf/patronictl.yml on INFRA nodes
```

**Update Patroni DCS endpoint config:**

```bash
./pgsql.yml -t pg_conf,patroni_reload -e pg_reload=true      # regenerate and reload patroni config
```

**Update VIP-Manager endpoint config** (only for PGSQL L2 VIP):

```bash
./pgsql.yml -t pg_vip -e pg_reload=true                      # regenerate and restart vip-manager
```

> [!NOTE] Tip
> After `bin/etcd-add` or `bin/etcd-rm` completes, the script shows commands to refresh the configuration.



----

## Add Member

Add one member at a time. Check that the current voters are healthy, [NODE setup](/docs/node/) is complete on the new host, and its data directory is empty. Add this IP to the `etcd` group with a unique `etcd_seq`. Leave future members out of this inventory because the playbook builds `initial-cluster` from the group.

### Recommended: Utility Script

`bin/etcd-add` validates the target and runs the playbook with `etcd_init=existing`. The default `etcd_learner: false` adds a voter directly. Use the staged procedure below to synchronize data before changing the voting membership. Choose one procedure per member.

```bash
bin/etcd-add 10.10.10.11
```

### Manual: Step-by-Step

On the control node, add `10.10.10.11` as a learner. The `etcd_member` task runs `etcdctl member add --learner=true` for you. Check that only the new node is selected.

```bash
./etcd.yml -i pigsty.yml -l 10.10.10.11 -e etcd_init=existing -e etcd_learner=true --list-hosts --list-tasks
./etcd.yml -i pigsty.yml -l 10.10.10.11 -e etcd_init=existing -e etcd_learner=true
```

On an existing voter with the [CLI environment](#cli-environment) configured, run `etcdctl member list -w table`. Verify the new member’s name and peer URL and record its hexadecimal ID. Check that it has started and `IS LEARNER` is `true`. In monitoring, confirm that `etcd_server_has_leader` is 1 and that `etcd_server_proposals_applied_total` is catching up with the leader. Allow time for the first scrape.

With authentication enabled, a learner can reject some requests, causing `endpoint status --cluster` to fail before promotion. Use a current voter’s endpoint to promote it. Replace `<member-id>` with the verified hexadecimal ID. If etcd reports that the learner is still behind, wait for it to catch up and retry.

```bash
etcdctl member promote '<member-id>'
etcdctl member list -w table
etcdctl endpoint health --cluster
etcdctl endpoint status --cluster -w table
```

Confirm the new member now shows `IS LEARNER=false`, all endpoints are healthy, and they agree on one leader. If you added a voter directly, skip `member promote` and run the three checks. Then [refresh endpoint settings](#reload-config).

When growing from one voter to three, both voters must stay online during the two-voter phase. Complete the third addition and promotion before scheduling a rolling restart. See [etcd runtime reconfiguration](https://etcd.io/docs/v3.6/op-guide/runtime-configuration/#add-a-new-member).


--------

## Remove Member

### Recommended: Utility Script

Use `bin/etcd-rm` script to remove members from etcd cluster:

```bash
bin/etcd-rm <ip>              # remove specified member
bin/etcd-rm <ip1> <ip2> ...   # remove multiple members
bin/etcd-rm                   # remove entire etcd cluster
```

The script automatically performs these operations:
- Gracefully removes members from cluster
- Stops and disables etcd service
- Cleans up data and config files
- Deregisters from monitoring system

The underlying removal role tolerates some leave and cleanup errors. After the script finishes, inspect `etcdctl member list`, endpoint health, and remaining quorum. Also inspect the actual service and data-directory state on the target.

### Manual: Step-by-Step

Remove member instance from etcd cluster:

1. **Keep the member in the inventory**: The removal playbook needs its `etcd_seq`, cluster members, and connection endpoints
2. **Clean up the instance**: Run `etcd-rm.yml` against the target. It attempts `member remove` and stops the service. It then cleans up according to the removal flags.
3. **Update the inventory**: Comment out or delete the member only after the playbook succeeds
4. **Reload references**: Follow [Reload Config](#reload-config) for the remaining etcd members and the Patroni/VIP-Manager endpoints

```bash
# <ip> must still be in the etcd inventory group
./etcd-rm.yml -l <ip>                  # Leave the cluster and clean up automatically
# After success, remove the member from pigsty.yml and refresh the remaining members and clients
```

Do not delete the target from the inventory before you run the removal playbook. Without the target, the `hosts: etcd` scope in `etcd-rm.yml` cannot select it. The playbook also cannot get the instance identity or cluster endpoints from the inventory.

You do not need to repeat `etcdctl member remove` before or after the playbook.

> [!DETAILS]- Detailed: Remove member from etcd cluster
> Example: 3-node etcd cluster, remove instance 3.
>
> **Method 1: Utility script (recommended)**
>
> ```bash
> $ bin/etcd-rm 10.10.10.12
> ```
>
> The script attempts to remove the member, stop the service, and clean up data. Afterwards, still inspect the member list, quorum, and target files as described above.
>
> **Method 2: Manual**
>
> First keep the member to be removed in the inventory, then run the removal playbook:
>
> ```bash
> $ ./etcd-rm.yml -l 10.10.10.12
> ```
>
> The playbook attempts these operations in order:
> 1. Get member list, find corresponding member ID
> 2. Execute `etcdctl member remove` to kick from cluster
> 3. Stop etcd service
> 4. Clean up data and config files
>
> The playbook queries the member ID and runs `member remove` automatically. Do this manually only when troubleshooting:
>
> ```bash
> $ etcdctl member list
> 429ee12c7fbab5c1, started, etcd-1, https://10.10.10.10:2380, https://10.10.10.10:2379, false
> 33631ba6ced84cf8, started, etcd-2, https://10.10.10.11:2380, https://10.10.10.11:2379, false
> 93fcf23b220473fb, started, etcd-3, https://10.10.10.12:2380, https://10.10.10.12:2379, false  # <--- remove this
>
> $ etcdctl member remove 93fcf23b220473fb # kick from cluster
> Member 93fcf23b220473fb removed from cluster 6646fbcf5debc68f
> ```
>
> After manual member removal, keep the target in the inventory. Run `./etcd-rm.yml -l 10.10.10.12` to stop, deregister, and clean it up. The leave step skips a member that is already removed.
>
> Confirm that the member has left the live cluster and the remaining members retain quorum. Also confirm that the target service and files have the expected state. Only then delete `10.10.10.12` from the inventory. Follow [Reload Config](#reload-config) to update the remaining etcd members and all client references.
>
> Repeat these steps to remove more members. Combine this procedure with [Add Member](#add-member) for rolling upgrades and migrations of the etcd cluster.



----

## Utility Scripts

v3.6+ provides utility scripts to simplify etcd cluster scaling:

### `bin/etcd-add`

Add new members to existing etcd cluster:

```bash
bin/etcd-add <ip>              # add single new member
bin/etcd-add <ip1> <ip2> ...   # add multiple new members
```

Script features:
- Validates IP address format
- Auto-sets `etcd_init=existing` parameter
- Executes `etcd.yml` playbook to complete member addition
- Shows configuration refresh commands after completion

### `bin/etcd-rm`

Remove members or entire cluster from etcd:

```bash
bin/etcd-rm <ip>              # remove specified member
bin/etcd-rm <ip1> <ip2> ...   # remove multiple members
bin/etcd-rm                   # remove entire etcd cluster
```

Script features:
- Provides safety warnings and confirmation countdown
- Auto-executes `etcd-rm.yml` playbook
- Gracefully removes members from cluster
- Cleans up data and config files




----

## Manage Etcd Password

The [`etcd_root_password`](/docs/etcd/param#etcd_root_password) parameter defines the password of the etcd `root` user.

To change it, use an [INFRA node](/docs/concept/arch/node#infra-node) or [ETCD node](/docs/concept/arch/node#etcd-node) that can reach an etcd endpoint. Run this command as the [admin user](/docs/deploy/admin):

```bash
e user passwd root  # change the etcd root user password
```

Update every reference to the etcd root password. Include the Patroni client configuration on INFRA nodes and the etcdctl client environment:

```bash
./infra.yml -t env_patroni    # refresh the etcd root password in /infra/conf/patronictl.yml
./etcd.yml  -t etcd_conf      # refresh /etc/etcd/etcd.pass and /etc/profile.d/etcdctl.sh
```
