---
title: Administration
weight: 4904
description: Kafka status checks, topic and user management, config changes, scaling, failed-node replacement, and security rotation.
icon: fa-solid fa-wrench
module: [KAFKA]
categories: [Task]
aliases: [/docs/pilot/kafka/admin]
---


KAFKA installs Kafka in `/opt/kafka` and manages it with Systemd. Declare persistent settings in `pigsty.yml`. Do not edit generated node files manually.

These CLI examples use the generated `/etc/kafka/admin.properties`. Keep `--command-config` even with `plaintext`. Commands then retain the same structure if the administration channel changes to `scram`. Replace `<broker>:9092` with a reachable `inventory_hostname` and port.

> [!NOTE] --command-config on the console tools requires a Kafka 4.2+ CLI
> Starting with Kafka 4.2, [KIP-1147](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1147:+Improve+consistency+of+command-line+arguments) standardized `--command-config` for files and `--command-property` for key-value arguments across all CLIs.
> `/opt/kafka/bin` comes from the Pigsty repository, currently with a 4.4.x payload. It supports these examples.
> External 4.1 or older console tools require `--producer.config` and `--consumer.config`.
> Administration tools such as `kafka-topics.sh`, `kafka-configs.sh`, `kafka-acls.sh`, `kafka-consumer-groups.sh`, and `kafka-metadata-quorum.sh` already used `--command-config`. They are unaffected.


--------

## Quick Reference

| Operation                          | Command                             | Description                                        |
|:-----------------------------------|:------------------------------------|:---------------------------------------------------|
| [**Create Cluster**](/docs/kafka/start) | `./kafka.yml -l <cls>`         | Create or converge kafka clusters; a bare run covers all |
| [**Expand Cluster**](#expand-cluster)   | `./kafka.yml -l <cls>`         | Declare new members: broker admission, controller join |
| [**Shrink Cluster**](#shrink-cluster)   | `./kafka-rm.yml -l <ip>`       | Retire a member: remove voter entry & broker registration |
| [**Remove Cluster**](/docs/kafka/playbook#cluster-teardown) | `./kafka-rm.yml -l <cls>` | Tear down a whole cluster; deletes data by default |
| [**Replace Failed Node**](#replace-failed-node) | `./kafka-rm.yml -l <ip> -e kafka_replace=true` | Isolate the old host, preserve assignments, then rejoin on a new host |
| [**Config Cluster**](#config-cluster)   | `./kafka.yml -l <cls>`         | Edit the inventory, then roll under safety gates   |
| [**Rolling Restart**](#config-cluster)  | `./kafka.yml -l <cls> -e kafka_restart=true` | Gated rolling restart of every node (e.g. after package upgrade) |
| [**Manage Topics**](#manage-topics)     | `./kafka.yml -l <cls>`         | Declaratively create topics, grow partitions, set configs |
| [**Manage Users**](#manage-users-and-acls) | `./kafka.yml -l <cls>`      | Declaratively converge users, ACLs, and quotas     |
| [**Rotate Credentials**](#rotate-credentials-and-certificates) | `./kafka.yml -e kafka_rotate_...` | Protected internal credential / certificate rotation |
{.full-width}

See [**Configuration**](/docs/kafka/config) for cluster definitions and parameters, [**Playbooks**](/docs/kafka/playbook) for execution behavior, and [**Monitoring**](/docs/kafka/monitor) for observability.


--------

## Status Check

Check the service and recent logs on any Kafka node:

```bash
systemctl status kafka
systemctl is-enabled kafka
journalctl -u kafka --since '-30 min' --no-pager
```

The protocol exporter runs on at most two broker-capable nodes with the lowest `kafka_seq`. On those nodes, also check:

```bash
systemctl status kafka_exporter
journalctl -u kafka_exporter --since '-30 min' --no-pager
```

Check listeners and metric endpoints:

```bash
ss -lntp | grep -E ':9092|:9093|:9308|:9404'
curl -fsS http://<kafka-ip>:9404/metrics | grep -E '^(jmx_scrape_error|kafka_server_raft_state|kafka_server_broker_messages_in_total)'
curl -fsS http://<exporter-ip>:9308/metrics | grep -E '^(kafka_brokers|kafka_topic_partitions)'
```

`kafka_up` and `kafka_exporter_up` are VictoriaMetrics recording metrics. They may not appear at raw endpoints. When enabled, JMX should expose `jmx_scrape_error 0.0`, JVM metrics, and role-appropriate `kafka_` metrics. If JMX is explicitly disabled, skip the `9404` check and review the missing metrics described in [Monitoring and Alerting](/docs/kafka/monitor#disabling-jmx).


--------

## Health Check

Lifecycle checks use the administration channel, not JMX. Cluster health checks dynamic quorum, unavailable partitions, and under-replicated partitions (while rolling preflight checks per-partition `min.insync.replicas`):

```bash
sudo -u kafka /usr/local/bin/pigsty-kafka-health cluster \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties
```

The check passes only if JSON returns `healthy: true`. Use it for read-only diagnostics. It does not replace end-to-end business validation.

Every playbook run executes the parser regression suite, `pigsty-kafka-health selftest`, immediately after installation. If it fails, stop changes and investigate. The health result is then untrustworthy.


--------

## KRaft Quorum Status

Query the dynamic quorum from any available broker:

```bash
/opt/kafka/bin/kafka-metadata-quorum.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  describe --status
```

Verify these conditions:

- `LeaderId` exists and identifies an expected controller.
- `CurrentVoters` contains the expected members. A joining node first appears in `CurrentObservers`.
- `MaxFollowerLag` and `MaxFollowerLagTimeMs` do not grow continuously.
- Dashboards show exactly one active controller.

To confirm the dynamic quorum (KIP-853) feature level, inspect `kraft.version` with `/opt/kafka/bin/kafka-features.sh ... describe`.

Inspect controller replication state:

```bash
/opt/kafka/bin/kafka-metadata-quorum.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  describe --replication
```

If there is no Leader, a member remains behind, or the Voter set differs from expectations, stop other changes and preserve logs, the Manifest, and `meta.properties` for investigation. The `pigsty-kafka-health` gate parses `describe --replication` directly and verifies that every official Voter fetched and caught up within `5000ms` (an idle leader appends a no-op record every 500ms, so 1-record lag at the sampling instant is normal); Observers awaiting promotion are excluded. Remove dead Voters through [Scale In](#shrink-cluster) or [Replace a Failed Node](#replace-failed-node). Do not manually rewrite quorum state.

--------

## Manage Topics

Production topics should be declared in [`kafka_topics`](/docs/kafka/param#kafka_topics) in `pigsty.yml`:

```yaml
kafka_topics:
  - name: orders
    partitions: 12
    replication_factor: 3
    config:
      min.insync.replicas: 2
      retention.ms: 604800000
```

Converge after editing the declaration:

```bash
./kafka.yml --check -l kf-main
./kafka.yml -l kf-main
```

The role creates topics idempotently, increases partitions only, and changes only declared configuration keys. RF changes fail and require explicit partition reassignment. Removing an inventory entry does not delete the topic.

Read-only topic inspection:

```bash
/opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --list

/opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --describe --topic orders
```

You can create ad hoc or externally managed topics with the CLI. These are not written back to `pigsty.yml`. Never manage the same topic both manually and declaratively. Topic deletion deletes business data. It requires separate approval, exact-name confirmation, and a recovery plan. This page therefore gives no generic deletion command.


--------

## Manage Users and ACLs

With `kafka_security: scram`, application identities should be managed through [`kafka_users`](/docs/kafka/param#kafka_users):

```yaml
kafka_users:
  - name: order-service
    password: "{{ vault_kafka_order_password }}"
    acls:
      - resource: topic
        name: orders
        operations: [Read, Write, Describe]
      - resource: group
        name: order-worker
        operations: [Read]
    quota:
      producer_byte_rate: 10485760
      consumer_byte_rate: 20971520
```

For each declared user the role manages the SCRAM password and supported `ALLOW` grants for host `*`. It adds missing grants before revoking excess ones. **Omitting `acls` on a declared user is equivalent to `acls: []` and revokes those managed grants.** Omitted quota keys keep their values. Removing the user entry from `kafka_users` leaves the principal, credentials, and existing grants in place.

Supply passwords through protected variables and keep them out of source control and logs.

> [!WARNING] Do Not Manually Delete SCRAM Credentials on Kafka <= 4.4 (KAFKA-20774)
> Up through Kafka 4.4 (fixed in 4.5 as [KAFKA-20774](https://issues.apache.org/jira/browse/KAFKA-20774)), deleting a SCRAM credential (`--delete-config SCRAM-SHA-512`) can cause a broker that rebuilds metadata from an empty base (restarting before its next metadata snapshot, or joining with an empty disk) to load **zero** SCRAM credentials and reject all clients and peers. Revoke a user by re-keying its password to a random unstored secret and removing its ACLs instead. See [FAQ: KAFKA-20774](/docs/kafka/faq#why-should-scram-credentials-be-re-keyed-instead-of-deleted-kafka-20774).


--------

## Verify Read/Write

Validate end-to-end operation with a test topic. The console producer and consumer use the same client configuration:

```bash
/opt/kafka/bin/kafka-console-producer.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --topic ops-smoke
```

Consume in another terminal:

```bash
/opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --topic ops-smoke \
  --from-beginning \
  --group ops-smoke-check
```

Run production acceptance from the actual client network. Check DNS, `advertised.listeners`, certificates, ACLs, producer ACKs, consumer commits, and end-to-end latency. Broker-local tests alone are insufficient.


--------

## Manage Consumer Groups

List and inspect consumer groups:

```bash
/opt/kafka/bin/kafka-consumer-groups.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --list

/opt/kafka/bin/kafka-consumer-groups.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --describe --group order-worker
```

Assess lag against consumption rate and business SLOs. A short backlog can be normal batch processing. Sustained growth with consumption below production means the group cannot catch up. Offset resets can duplicate or skip messages. They require separate approval, exact group/topic confirmation, and a replay plan.


--------

## Config Cluster

After editing `pigsty.yml`, run against complete clusters:

```bash
./kafka.yml --check -l kf-main
./kafka.yml -l kf-main
./kafka.yml -l kf-main -e kafka_restart=true      # gated rolling restart of every node (e.g. after package upgrade)
./kafka.yml -l kf-main -t kafka_provision        # Apply only dynamic resources
```

Live health and systemd start timestamps compared against static file modification times determine the execution path:

- Unhealthy or stopped cluster: start only stopped Controllers, restore and catch up the Quorum, then start Brokers. Pending Controller Observer promotions also resume after recovery. If static changes exist, members that were already running then enter strict rolling restart.
- **Controller join pending:** Join each node as an observer, wait for catch-up, then promote with `add-controller`. Process one node at a time.
- **Healthy with new pure brokers:** Format, start, and verify registration one node at a time.
- Healthy cluster with static changes (or `kafka_restart=true`): roll one node at a time, checking Controller majority and recent catch-up (`<= 5000ms`), Offline Partitions, Under Replicated Partitions, per-partition effective `min.insync.replicas` (`min(min.insync.replicas, RF)`), and ISR catch-up before and after each restart. Replicated topics (`RF > 1`) with `min.insync.replicas >= RF` fail fast and block the roll; single-replica topics warn and proceed. Sole-Controller, sole-Broker, and two-Controller (when both declared Controllers are active official Voters) topologies apply their respective preflight exemptions independently with a warning.
- **No static changes:** Do not restart Kafka.

Use `./kafka.yml -l kf-main -t kafka_provision` to apply resource changes alone, for example to fix topic `min.insync.replicas` before a roll. Select a complete commissioned cluster with readable member state and a live admin broker. Omit restart and rotation flags. This path updates the helper on the admin broker as needed, applies the frozen cluster minISR and reconciles users (including the monitor in `scram` mode) and topics. It skips static configuration, service restarts and monitoring registration.


--------

## Expand Cluster

Add new `kafka_role: broker`, `combined`, or `controller` members to a healthy cluster through the inventory. Assign each a never-used `kafka_seq`. A host can belong to only one Kafka cluster. Ensure that [**Pigsty manages the node**](/docs/node/admin#add-node). Run against complete clusters:

```bash
./node.yml  --check -l 10.10.10.14    # manage the new node
./kafka.yml --check -l kf-main        # dry run first
./kafka.yml -l kf-main                # admit / join new members one at a time
```

The role processes one new node at a time according to its type:

- **Pure broker:** Format, start, and verify registration and an unfenced state.
- **Combined/controller:** Format with `--no-initial-controllers`. Start as an observer, catch up on metadata, and promote with `add-controller`. Verify voter membership and full cluster health.

Note these behaviors:

- A new controller-capable node changes `controller.quorum.bootstrap.servers` on all members. Existing nodes then undergo one strict rolling restart with health checks.
- An even controller count triggers a warning. It adds no fault tolerance; keep the count odd.

Joining does not move existing partitions to the new broker. Separately generate, review, and monitor a `kafka-reassign-partitions.sh` plan. Limit disk and network load, and prepare rollback. Registration alone does not complete expansion.

More brokers do not automatically increase the replication policy. Kafka 4.x cannot change `default.replication.factor` dynamically. After expansion from one broker to three, the initial RF=1 remains. New topics without explicit RF still use RF=1. First reassign existing partitions. Then plan controller HA or a maintenance window.

Apply the new static default with a safe full-cluster rolling restart. Do not bypass downtime checks to change this default.


--------

## Shrink Cluster

Keep the departing member in the inventory. Check the `Replicas` column for all topics with `kafka-topics.sh --describe`. Reassign every replica on the broker, including internal topics. Wait for reassignment and ISR catch-up, then check again. Moving only leaders leaves assignments that block retirement.

```bash
./kafka-rm.yml -l 10.10.10.13 --check
./kafka-rm.yml -l 10.10.10.13
```

Retire one member at a time. Check the surviving brokers, controllers and quorum against [Member Retirement](/docs/kafka/playbook#member-retirement). Storage, `/etc/kafka` and packages remain by default. After successful retirement, remove the member from inventory, run `./kafka.yml -l kf-main` against the remaining cluster and verify voters, brokers, ISR and monitoring targets. For the last member, follow [Cluster Teardown](/docs/kafka/playbook#cluster-teardown).


--------

## Replace Failed Node

If the process stopped but storage is intact, first try a full `kafka.yml` run to recover it. For permanent host loss, **isolate the old host first**. Keep the same IP, `kafka_seq` and role in inventory. Verify that every affected partition has another live in-sync replica.

```bash
./kafka-rm.yml -l 10.10.10.13 -e kafka_replace=true --check
./kafka-rm.yml -l 10.10.10.13 -e kafka_replace=true
```

Replacement keeps assignments and rejects data or package removal. For an unreachable host the playbook retires its identity through a survivor and leaves the old machine untouched. Preflight refuses to proceed if it still detects an active Kafka process on that unreachable host. Keep the old machine off the network.

After successful retirement, prepare a fresh host with empty disks at the same address. Provision the host, then reconcile the complete cluster.

```bash
./node.yml -l 10.10.10.13
./kafka.yml -l kf-main
```

Check registration and the existing assignments. Wait for ISR and quorum recovery before working on another member.


--------

## Change Address or Port

`inventory_hostname` supplies broker advertised addresses and controller bootstrap addresses. Changing it, `kafka_port`, or `kafka_controller_port` is a high-risk static change. These changes affect client metadata, broker communication, or quorum. Coordinate DNS, certificate SANs, routing, firewalls, bootstrap addresses, monitoring targets, and every cluster member.


--------

## Rotate Credentials and Certificates

Healthy, formatted `scram` clusters support two mutually exclusive protected actions: internal credential rotation and certificate rotation. Both require exact complete clusters and matching `kafka_rotate_confirm`. Run `--check` first where possible. Credential rotation switches between `pigsty-broker-a|b`, rotates `pigsty-monitor`, rolls every node, and then re-keys the retired standby slot to an unstored random secret (never deleting SCRAM credentials, avoiding KAFKA-20774). Certificate rotation reissues per-cluster (`CN=pigsty-kafka-<cluster>`) keys and certificates in place from the same Pigsty CA so old and new certificates trust each other during the roll.

See [**Protected Rotation**](/docs/kafka/playbook#protected-rotation) for commands and failure behavior. The security profile remains a bootstrap-only setting. Rotation does not support online migration from `plaintext` to `scram`.


--------

## Data Protection and Recovery

Kafka protects data through replicas in separate failure domains, correct min-ISR, producer ACKs, and tested recovery procedures. The role provides no data backup, automatic broker drain, or cross-region disaster recovery. Planned shrink requires manual reassignment first.

When a disk or node fails:

1. Inspect Kafka Overview/Instance dashboards, quorum, ISR, offline partitions, and under-min-ISR partitions.
2. Preserve `journalctl -u kafka`, node metrics, the manifest, `server.properties`, and `meta.properties`.
3. Confirm the node role, `node.id`, cluster ID, directory ID, and remaining replica availability.
4. For permanent loss, isolate the predecessor and use `kafka_replace=true` as described in [Replace Failed Node](#replace-failed-node). With intact storage, first try service recovery and keep `meta.properties`.
5. Use a separately reviewed procedure for data movement, including reassignment and RF changes.


--------

## Log Diagnostics

```bash
journalctl -u kafka -f
journalctl -u kafka_exporter -f
journalctl SYSLOG_IDENTIFIER=kafka --since today
journalctl SYSLOG_IDENTIFIER=kafka_exporter --since today
```

VictoriaLogs/Grafana queries:

```text
job:syslog unit:kafka
job:syslog app:kafka
job:syslog unit:kafka_exporter
```

Check service logs, listener ports, administration-channel health, quorum, broker/partition/ISR state, client addresses and certificates/ACLs, then consumer lag. See [**Monitoring**](/docs/kafka/monitor) for dashboards and alerts.
