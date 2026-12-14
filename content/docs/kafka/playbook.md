---
title: Playbook
weight: 4905
description: Run dynamic KRaft lifecycle, strict rolling, resource convergence, rotation, and removal with kafka.yml and kafka-rm.yml.
icon: fa-solid fa-scroll
module: [KAFKA]
categories: [Task]
aliases: [/docs/pilot/kafka/playbook]
---


[`kafka.yml`](https://github.com/pgsty/pigsty/blob/main/kafka.yml) deploys Apache Kafka 4.1+ dynamic KRaft and applies security, resources, and monitoring. [`kafka-rm.yml`](https://github.com/pgsty/pigsty/blob/main/kafka-rm.yml) removes members or tears down clusters.

> [!WARNING] Target selection differs between playbooks
> `kafka.yml` requires every member of each selected cluster. Omitting `-l` selects all clusters. `kafka-rm.yml` requires either one exact cluster group name or one member of a multi-node cluster.


--------

## `kafka.yml`

```bash
./kafka.yml --check -l kf-main                  # dry run first
./kafka.yml -l kf-main                          # create or converge one cluster
./kafka.yml                                     # bare run: create / converge ALL kafka clusters
./kafka.yml -l kf-main -e kafka_restart=true    # gated rolling restart of every node (e.g. after package upgrade)
./kafka.yml -l kf-main -t kafka_provision      # Apply online resources without a roll
```

**Every selected cluster must be complete.** Select one cluster, several clusters, or the whole inventory without a limit. Execution is serial within each cluster and concurrent across clusters. Partial cluster selection is rejected.

Check mode validates the API, cluster completeness, roles, racks, ports, manifest, and inspectable file changes. It skips formatting, startup, and live acceptance checks. Passing `--check` does not guarantee runtime success.


--------

## Execution Stages

A single `kafka.yml` play runs `node_id`, then `kafka`, like `pgsql.yml`. The role has six stages. Launch controls cross-node ordering: parallel bootstrap, serial controller join, serial broker admission, and strict rolling restarts.

| Stage    | Tag               | Purpose                                                                                       |
|:---------|:------------------|:----------------------------------------------------------------------------------------------|
| Identity | `kafka-id`        | Derive and assert identity, cluster completeness, roles, racks, ports, and reserved keys      |
| Install  | `kafka_install`   | Create the `kafka` system user, install the `java-runtime` and `kafka-stack` packages         |
| Config   | `kafka_config`    | Read/restore/create the manifest, install helpers, issue security material, render config, inspect loaded static state, decide the lifecycle path, format empty storage |
| Launch   | `kafka_launch`    | Converge an unhealthy cluster, join controllers and admit brokers one at a time, strict rolling restart, commission the manifest, retire any rotated standby slot |
| Provision | `kafka_provision` | Converge dynamic min-ISR, user credentials, ACLs, quotas, and declarative topics; report internal-topic RF drift |
| Monitor  | `kafka_monitor`   | Configure the protocol exporter and register VictoriaMetrics targets                          |
{.full-width .wide .expand}

`any_errors_fatal: true` stops further dangerous work after a stage failure. Fix the cause, then rerun on the full cluster. The role uses live state and systemd start timestamps against static file mtimes to resume without blindly reformatting.


--------

## Lifecycle Paths

Configuration uses the role's administration channel to assess health and select one execution path:

### Cold Start, First Deployment, or Repair

Stopped or unhealthy clusters enter convergence:

1. Start controller-capable nodes.
2. Wait for the controller listener and a quorum leader.
3. On initial bootstrap, verify that the initial Controller Directory IDs appear in the live Quorum. When restoring a fully stopped commissioned cluster with pending Controller Observers, resume their `add-controller` promotion after recovery;
4. Start pure brokers.
5. Wait for broker listeners and full cluster health.
6. Commission the Manifest only after the cluster passes health checks and all declared Controllers are official Voters, rather than Observers.

Startup, admission, and rolling decisions use only the role's Kafka CLI/metadata administration channel. JMX does not participate.


### Adding Brokers or Controllers to a Healthy Cluster

Newly formatted `kafka_role: broker` nodes enter one at a time. Each must start, register, and become unfenced before the next proceeds.

New Combined/Controller nodes join the dynamic Quorum one at a time. For a commissioned cluster, the role formats each new node with `--no-initial-controllers`, starts it as an Observer, waits for metadata catch-up, then runs `add-controller` to promote it to Voter. Post-checks require membership in the Voter set and full cluster health. The process is reentrant and resumes from live state after interruption. If a dead predecessor's Voter entry still uses the node's `node.id`, configuration fails early with the exact `kafka-rm.yml` command needed to retire it first.

Admission and join prove membership only. They do not move existing partitions to new brokers. Run explicit reassignment separately.


### Static Changes on a Healthy Cluster

When any static input is newer than a running node's Kafka process (or when `kafka_restart=true` or certificate rotation is requested), the strict rolling restart handles one node at a time:

- Before restart, check Controller majority, recent catch-up for all official Voters (within `5000ms`), Offline Partitions, Under Replicated Partitions, and each replicated partition's remaining ISR against its effective `min.insync.replicas` (`min(min.insync.replicas, RF)`) after removing the target. Any replicated topic (`RF > 1`) with `min.insync.replicas >= RF` stops the roll immediately with the fix named; single-replica topics (`RF = 1`) warn and proceed;
- Single-Controller and single-Broker exceptions apply independently: a sole Controller skips only the Controller majority check (keeping Broker minISR checks when other brokers exist), and a sole Broker skips only the Broker preflight, each with a brief outage warning. Two-Controller clusters skip the Controller majority-loss check only when both declared Controllers are confirmed active official Voters, never pending Observers; Broker `min.insync.replicas` checks remain, and a warning is emitted.
- After restart, require controller voter membership and catch-up, broker registration and unfenced state, and replica reentry into ISR.
- Any failed check immediately stops work on remaining nodes.

When repairs and static changes coincide, convergence starts only stopped members. It does not restart online members in parallel. After quorum recovery and catch-up, strict rolling restarts apply remaining static changes.

If no static input is newer than the running process, Kafka does not restart. Dynamic resources still update online during resource convergence.


--------

## Task Tags

Main `kafka.yml` tags (the six phases order one pass and read facts from earlier phases, so only `kafka_install` and `register` are standalone entrypoints):

| Tag | Phase / Purpose |
|:----------------------------------------------|:-------------------------------------------------------|
| `id` / `node-id` | Derive host identity through `node_id` |
| `kafka-id` | Always-run identity, full-cluster scope, and topology assertions |
| `kafka_install` | Installation entry point, including `kafka_user` and `kafka_pkg` (standalone) |
| `kafka_config` | Manifest, helper scripts, security material, runtime config, static-state check, lifecycle path, and storage format |
| `kafka_launch` | Converge, one-at-a-time node entry and rolling restart, manifest commission, and standby credential retirement |
| `kafka_provision` | Converge dynamic minISR, Topics, Users, ACLs, and Quotas |
| `kafka_monitor` / `monitor` | Configure/clean protocol exporters (`kafka_exporter`) and register monitoring |
| `kafka_register` / `register` / `add_metrics` | Refresh VictoriaMetrics file-discovery targets only (standalone) |
{.full-width}

Main `kafka-rm.yml` tags:

| Tag | Phase / Purpose |
|:------------------------------------------------|:-----------------------------------------|
| `kafka-id` | Always-run identity and path safety assertions (`always`) |
| `kafka_safeguard` | Always-run deletion safeguard gate (`always`) |
| `kafka_retire` | Check replicas through a survivor, remove the voter, stop services and unregister the broker |
| `kafka_deregister` / `deregister` / `rm_metrics` | Remove VictoriaMetrics file-discovery targets |
| `kafka` | Stop and disable `kafka_exporter` and `kafka` services |
| `kafka_config` | Stop and disable services, and delete exporter configuration, systemd units/environment files, and health scripts |
| `kafka_data` | Includes retirement and service stop for one member. Applies storage and recovery file policy |
| `kafka_pkg` | Uninstall `kafka-stack` according to `kafka_rm_pkg` |
{.full-width}

Run full `kafka.yml` for static changes. Use `kafka_install` for installation and `register` for registration alone. Avoid running `kafka_config` in isolation.

Use `./kafka.yml -l kf-main -t kafka_provision` to apply resource changes alone, for example to fix topic `min.insync.replicas` before a roll. Select a complete commissioned cluster with readable member state and a live admin broker. Omit restart and rotation flags. This path updates the helper on the admin broker as needed, applies the frozen cluster minISR and reconciles users (including the monitor in `scram` mode) and topics. It skips static configuration, service restarts and monitoring registration.


--------

## Identity, Formatting, and Manifest

Before writing configuration, the role verifies:

- Every selected cluster includes all members.
- `kafka_seq` is unique; roles are all omitted or all explicit.
- At least one controller and one broker exist.
- All broker-capable nodes have racks, or none do.
- Ports are valid and distinct; `kafka_parameters` does not override role-managed keys.
- The manifest, security profile, `meta.properties`, and live identity agree.

New clusters generate random Cluster and initial controller Directory IDs, then format nodes explicitly for dynamic quorum. Existing `${kafka_data}/metadata/meta.properties` triggers local Cluster/Node ID validation. Only first bootstrap compares initial controller Directory IDs with live quorum. After commissioning, live Raft state controls membership. The role never reformats existing storage automatically.

The authoritative bootstrap manifest lives on every cluster member:

```text
/etc/kafka/manifest.yml
```

`scram` members also store `/etc/kafka/secrets.yml`. The administration node keeps no Kafka state and retrieves both files from member copies each run. Live state controls runtime facts. On conflict, ordinary playbooks do not silently overwrite either side:

- Formatted storage without a member manifest copy blocks execution. Restore the file on any member first.
- Fail closed if a commissioned Manifest exists but every data disk is empty; automatically discard and regenerate an uncommissioned Manifest left before initial formatting completed;
- Conflicting Cluster ID, security profile, or controller identity blocks execution.
- A new node with a stale predecessor voter entry for its `node.id` must first be retired with `kafka-rm.yml`.

Do not delete `meta.properties`, the manifest, or the secrets to bypass these protections.


--------

## Detecting Static Changes and Recoverable Re-runs

Kafka loads static configuration only at startup. For each active node, the role compares `systemd`'s UTC `ExecMainStartTimestamp` against the modification times of the static inputs (`/etc/kafka/server.properties`, `/etc/kafka/log4j2.yaml`, `/etc/kafka/jmx_exporter.yml`, `/etc/default/kafka`, `/etc/systemd/system/kafka.service`, and in `scram` mode `/etc/kafka/pki/kafka.pem` and `/etc/pki/ca.crt`). Any file newer than the running process triggers a gated rolling restart without maintaining an extra state file.

If an earlier run renders new configuration and fails before restarting a node, the next full run still detects those newer files and completes the roll.


--------

## Resource Convergence and Monitoring Registration

`--check` reads member state and validates resource declarations on the control node. It skips online reconciliation. On apply, the helper checks all declared topics for partition decreases and RF mismatches before writing any resources. Later changes take effect individually and do not roll back automatically. A full run proceeds in this order after the cluster is healthy.

1. Apply role-managed dynamic cluster min-ISR.
2. Idempotently apply `kafka_users` credentials, ACLs, and declared quotas.
3. Idempotently create `kafka_topics`, increase partitions, and apply declared settings.
4. Check internal-topic RF drift without automatic reassignment.
5. Configure and start protocol exporters on the first two Broker-capable nodes ordered by `kafka_seq`, and stop and clean stale exporters on all other nodes;
6. Refresh discovery targets on all INFRA nodes.

Each instance has one target file containing its JMX target when enabled and any selected protocol exporter target, all under the `kafka` scrape job. An instance with JMX disabled and no protocol exporter writes an empty list, `[]`:

```text
/infra/targets/kafka/<kafka_instance>.yml
```

Full runs refresh targets for the current exporter placement and JMX toggle. `kafka-rm.yml` deregistration deletes targets. After changing `kafka_jmx_exporter_enabled`, run the full playbook to restart JVMs in rolling order; registration alone does not change the Java Agent's running state.


--------

## Protected Rotation

Rotation variables are one-time extra-vars; do not put them in `pigsty.yml`. Run only one of the mutually exclusive actions. Every member must be formatted. The cluster must be healthy, use `scram`, and retain role-managed secrets. `kafka_rotate_confirm` must exactly match the cluster name.

### Internal Credential Rotation

```bash
./kafka.yml --check -l kf-main \
  -e kafka_rotate_credentials=true \
  -e kafka_rotate_confirm=kf-main

./kafka.yml -l kf-main \
  -e kafka_rotate_credentials=true \
  -e kafka_rotate_confirm=kf-main
```

The role owns two super-user slots (`pigsty-broker-a|b`) for inter-broker and admin traffic plus `pigsty-monitor` for `kafka_exporter`. Credential rotation re-keys the standby slot and `pigsty-monitor` through the live admin channel, updates `/etc/kafka/secrets.yml`, and rolls every member onto the new active slot while the previous slot stays valid. Once every member runs the new slot, the retired standby slot is re-keyed to an unstored random secret (**never deleted**, avoiding [KAFKA-20774](/docs/kafka/faq#why-should-scram-credentials-be-re-keyed-instead-of-deleted-kafka-20774)). An interrupted rotation is finished by rerunning without the flag, and a new rotation is refused while the standby slot still authenticates.


### Certificate Rotation

```bash
./kafka.yml --check -l kf-main \
  -e kafka_rotate_certificates=true \
  -e kafka_rotate_confirm=kf-main

./kafka.yml -l kf-main \
  -e kafka_rotate_certificates=true \
  -e kafka_rotate_confirm=kf-main
```

The Pigsty CA reissues per-node private keys and certificates in place under `files/pki/kafka/` (with per-cluster CN `pigsty-kafka-<cluster>`), updates node PEM bundles, and performs strict rolling restarts. Old and new certificates share the same CA trust anchor, so staged CA changes are unnecessary. If the health precheck fails, rotation never starts and deployed certificates stay unchanged.


--------

## `kafka-rm.yml`

The [removal playbook](https://github.com/pgsty/pigsty/blob/main/kafka-rm.yml) requires an explicit, nonempty `-l`. Keep the original inventory. Verify the target, recovery plan and maintenance window, then run `--check` with the same options. `kafka_safeguard: true` blocks removal. Control cleanup with `kafka_rm_data` and `kafka_rm_pkg`. The role rejects skipping critical removal stages.

| Operation | Selection | Storage and `/etc/kafka` recovery files |
|:---|:---|:---|
| Cluster teardown | Exact inventory group, e.g. `-l kf-main` | Deleted by default. Pass `-e kafka_rm_data=false` to keep them. |
| Permanent shrink | One member with no remaining assignments | Retained by default. Explicit `-e kafka_rm_data=true` permits deletion. |
| Replacement | One member plus `-e kafka_replace=true` | Both storage and packages must be retained. |
{.full-width .wide .expand}

### Cluster Teardown

The literal `-l` value must equal `kafka_cluster`. Both the group and the selection must contain exactly the cluster members. Use the group name even for a single-node cluster. An IP list, wildcard or group expression cannot substitute for the name.

```bash
./kafka-rm.yml -l kf-main --check
```

> [!DANGER] Cluster teardown deletes data by default
> Stop clients and verify recovery before running `./kafka-rm.yml -l kf-main`. There is no interactive confirmation. A full wipe force-stops Kafka's main process. To keep data, add `-e kafka_rm_data=false` to both the check and the actual run.

The playbook checks member identities, dedicated paths, data and metadata directories. It disables Kafka and its exporter, removes monitoring targets and cleans runtime files. A wipe removes verified storage and `/etc/kafka`. For a mounted data root it deletes only `data` and `metadata` under the mount, preserving the mount and `lost+found`. Unrelated files block deletion. Packages remain by default. `kafka_rm_pkg=true` uninstalls the Kafka stack while retaining the shared Java runtime.

After a full wipe force-stops the main process, systemd may retain `ActiveState=failed` and `Result=signal`. Run `systemctl show kafka -p MainPID -p ActiveState -p Result` and verify `MainPID=0`, then check storage, recovery files and packages against the requested policy. Investigate any process that is still running.

### Member Retirement

Select one member at a time. The remaining inventory needs a broker and a controller. One combined node can serve both roles. A surviving broker checks cluster identity, the voter set, a caught-up majority and replica assignments. These online checks also run in `--check` mode. Pause other membership changes and reassignments during retirement.

- **Shrink** requires reassignment of every replica, including internal topics. Any remaining assignment blocks retirement.
- **Replacement** requires an isolated predecessor. Assignments remain in place. Each affected partition needs another live in-sync replica. An unreachable host is left untouched and must stay offline.

For a voter, a survivor runs `remove-controller` first. The playbook then stops target services, unregisters the broker, removes monitoring and runtime files and applies storage and package policy. Verify the quorum, broker registrations and ISR afterwards. See [Shrink Cluster](/docs/kafka/admin#shrink-cluster) and [Replace Failed Node](/docs/kafka/admin#replace-failed-node).


--------

## Playbook Boundaries

Neither playbook reassigns partitions, balances data, deletes topics/users, or migrates online from `plaintext` to `scram`. They do not upgrade versions, finalize features, back up data, or perform disaster recovery. They do not deploy Connect, Schema Registry, MirrorMaker, or Cruise Control. See [Module Boundaries](/docs/kafka#current-boundaries) and [Administration](/docs/kafka/admin).
