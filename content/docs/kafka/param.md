---
title: Parameters
weight: 4903
description: 19 public parameters (16 deployment + 3 removal) and transient protected operational variables of the KAFKA module.
icon: fa-solid fa-sliders
module: [KAFKA]
categories: [Reference]
aliases: [/docs/pilot/kafka/param]
---

KAFKA exposes **19** public CMDB parameters in two sections:

- [**`KAFKA`**](#parameter-overview): 16 cluster deployment and configuration parameters. The role derives topology, listeners, security, storage subdirectories, replication safety, and exporter placement consistently; additional persistent variables cannot override these derived settings.
- [**`KAFKA_REMOVE`**](#removal-parameters): 3 cluster and member teardown parameters (`kafka_safeguard`, `kafka_rm_data`, `kafka_rm_pkg`), which can be persisted in `pigsty.yml` or overridden via `-e` when running `kafka-rm.yml`.

Pass [transient protected operational variables](#transient-protected-operational-variables) via `-e` for rolling restarts, credential or certificate rotation, and failed-node replacement.


--------

## Parameter Overview

`KAFKA` section (16 parameters):

| Parameter                                                    | Type      | Level | Default         | Description                                     |
|:-------------------------------------------------------------|:----------|:-----:|:----------------|:------------------------------------------------|
| [`kafka_cluster`](#kafka_cluster)                            | `string`  | `C`   | required        | Kafka cluster identity                          |
| [`kafka_seq`](#kafka_seq)                                    | `int`     | `I`   | required        | Cluster-unique KRaft `node.id`                  |
| [`kafka_role`](#kafka_role)                                  | `enum`    | `I`   | `combined`      | `combined`, `broker`, or `controller`           |
| [`kafka_cluster_id`](#kafka_cluster_id)                      | `string`  | `C/A` | unset           | Takeover/recovery assertion; randomly generated for a new cluster |
| [`kafka_data`](#kafka_data)                                  | `path`    | `C`   | `/data/kafka`   | Role-owned data root directory                  |
| [`kafka_heap_opts`](#kafka_heap_opts)                        | `arg`     | `C/I` | `-Xms1G -Xmx1G` | Kafka JVM heap                                  |
| [`kafka_port`](#kafka_port)                                  | `port`    | `C`   | `9092`          | Broker/client port                              |
| [`kafka_controller_port`](#kafka_controller_port)            | `port`    | `C`   | `9093`          | KRaft controller port                           |
| [`kafka_parameters`](#kafka_parameters)                      | `dict`    | `C`   | `{}`            | Non-role-owned server parameters                |
| [`kafka_exporter_port`](#kafka_exporter_port)                | `port`    | `C`   | `9308`          | Protocol Exporter HTTP port                     |
| [`kafka_jmx_exporter_enabled`](#kafka_jmx_exporter_enabled)  | `bool`    | `C`   | `true`          | Enable the embedded JMX Exporter Java Agent     |
| [`kafka_jmx_exporter_port`](#kafka_jmx_exporter_port)        | `port`    | `C`   | `9404`          | JMX Exporter HTTP port                          |
| [`kafka_security`](#kafka_security)                          | `enum`    | `C`   | `plaintext`     | `plaintext` or the production `scram` profile   |
| [`kafka_users`](#kafka_users)                                | `user[]`  | `C`   | `[]`            | User credentials, ACLs, and quotas              |
| [`kafka_topics`](#kafka_topics)                              | `topic[]` | `C`   | `[]`            | Declarative topics                              |
| [`kafka_rack`](#kafka_rack)                                  | `string`  | `I`   | unset           | Broker fault-domain label                       |
{.full-width .wide .expand}

`KAFKA_REMOVE` section (3 parameters):

| Parameter                             | Type   | Level   | Default | Description                                                |
|:--------------------------------------|:-------|:-------:|:--------|:-----------------------------------------------------------|
| [`kafka_safeguard`](#kafka_safeguard) | `bool` | `G/C/A` | `false` | Prevent purging a running Kafka cluster                    |
| [`kafka_rm_data`](#kafka_rm_data) | `bool` | `G/C/A` | `null` | Delete for a whole cluster, retain for one member by default |
| [`kafka_rm_pkg`](#kafka_rm_pkg)       | `bool` | `G/C/A` | `false` | Uninstall `kafka-stack` packages                           |
{.full-width .wide .expand}

Set `kafka_cluster` and `kafka_seq`. `kafka_role` has a default. Omit it on every member or declare it on every member.


--------

## Identity and Topology

### `kafka_cluster`

Required cluster identity. Start with a letter or digit. Use only letters, digits, underscores, and hyphens, at most 51 characters (so the per-cluster node certificate CN `pigsty-kafka-<cluster>` fits the 64-character X.509 limit):

```yaml
kafka_cluster: kf-main
```

This identifies all cluster members, generates instance names, and locates the manifest. Every `kafka_cluster` targeted by a `kafka.yml` run must include all its members: partial member selection is rejected, while selecting one cluster, several complete clusters, or running without `-l` across all clusters is permitted.


### `kafka_seq`

Required non-negative integer, unique within `kafka_cluster`. It directly becomes KRaft `node.id`:

```yaml
10.10.10.11: { kafka_seq: 1 }
```

The instance name is `${kafka_cluster}-${kafka_seq}`. After formatting, do not change or reuse a sequence number that still has data.


### `kafka_role`

Defaults to `combined`, and accepts only:

| Value        | Kafka `process.roles` | Semantics                       |
|:-------------|:----------------------|:--------------------------------|
| `combined`   | `broker,controller`   | Broker and controller co-located|
| `broker`     | `broker`              | Broker only                     |
| `controller` | `controller`          | Controller only                 |
{.full-width}

If all members omit the role, they use `combined`. If one declares it, all must declare it. Legacy aliases are unavailable.


### `kafka_cluster_id`

Unset by default. Use it only to assert an existing cluster identity for takeover or recovery. It requires a 22-character Kafka UUID:

```yaml
kafka_cluster_id: MkU3OEVBNTcwNTJENDM2Qk
```

Omit it for ordinary new clusters. The role generates a random Cluster ID and writes `/etc/kafka/manifest.yml` on every member. This parameter cannot relabel data. Conflicts with the manifest or `meta.properties` block execution.


### `kafka_rack`

An optional broker fault-domain label, rendered as `broker.rack`:

```yaml
10.10.10.21: { kafka_seq: 4, kafka_role: broker, kafka_rack: az-a }
```

Set this on all broker-capable nodes or none. Controller-only nodes ignore it. Changes require a strict rolling restart but do not reassign replicas.


--------

## Storage, JVM, and Network

### `kafka_data`

The data root directory, defaulting to `/data/kafka`:

```yaml
kafka_data: /data/kafka
```

The role derives `${kafka_data}/data` and `${kafka_data}/metadata`. Use a dedicated absolute path. Forbidden roots are `/`, `/data`, `/var`, `/etc`, `/opt`, `/usr`, `/home`, `/root`, and `/pg`. Keep unrelated files elsewhere. See [`kafka_rm_data`](#kafka_rm_data) for cleanup rules.


### `kafka_heap_opts`

The Kafka JVM heap, defaulting to:

```yaml
kafka_heap_opts: '-Xms1G -Xmx1G'
```

Set production heap size through load and memory tests. Usually keep `Xms` equal to `Xmx`. Reserve memory for OS page cache and other processes.


### `kafka_port`

Broker/client port, default `9092`. Only broker-capable nodes listen here. `plaintext` uses PLAINTEXT; `scram` uses SASL_SSL + SCRAM-SHA-512.


### `kafka_controller_port`

Controller port, default `9093`, the conventional KRaft port. Only controller-capable nodes listen here. Check for conflicts with other services yourself; the role does not detect them.


All four public ports must differ. Brokers bind `0.0.0.0`. Controller listeners, broker advertised addresses, and controller bootstrap addresses use `inventory_hostname`. No separate address parameters exist.


--------

## `kafka_parameters`

Default `{}`. This is the only custom server parameter mapping. All key-value pairs render on broker-capable nodes (`combined` / `broker`), and if `num.partitions` is set, it also renders on dedicated controller nodes (`controller`) so controller-side topic creation defaults remain consistent:

```yaml
kafka_parameters:
  num.partitions: 12
  num.network.threads: 6
  num.io.threads: 16
  log.retention.hours: 168
  log.segment.bytes: 1073741824
```

The following keys or patterns are owned by the role and cannot be overridden through this mapping:

```text
process.roles
node.id
controller.quorum.*
listeners
advertised.listeners
listener.security.protocol.map
inter.broker.listener.name
controller.listener.names
log.dirs
metadata.log.dir
min.insync.replicas
default.replication.factor
offsets.topic.replication.factor
transaction.state.log.replication.factor
transaction.state.log.min.isr
share.coordinator.state.topic.replication.factor
share.coordinator.state.topic.min.isr
broker.rack
authorizer.class.name
super.users
allow.everyone.if.no.acl.found
sasl.*
ssl.*
listener.*
```

The role owns identity, listeners, security, storage, and replication policy. Reserved keys cause preflight failure.


--------

## Observability

### `kafka_jmx_exporter_enabled`

Whether to enable the JMX Exporter Java Agent in this instance's Kafka JVM. Default: `true`. When `false`, the agent is not loaded and no JMX scrape target is registered for the instance. Independent protocol exporters still follow the usual placement rules.

After changing this parameter, run `./kafka.yml -l <cls>` for the complete cluster so a rolling restart applies the JVM configuration. `-t register` alone changes monitoring targets, not the running JVM.

Disabling JMX removes this instance's JVM, KRaft, broker-internal, and liveness metrics and corresponding alerts. If disabled throughout the cluster, it also disappears from Kafka Overview / Kafka Instance discovery, and `KafkaDown` cannot detect it. Protocol exporters still provide topic, partition, and consumer-group metrics. Lifecycle health gates use Kafka CLI/metadata channels and do not depend on JMX.

### `kafka_jmx_exporter_port`

JMX HTTP port, default `9404`. It listens and registers as `job=kafka` only when [`kafka_jmx_exporter_enabled`](#kafka_jmx_exporter_enabled) is `true`. INFRA nodes must reach this port. `kafka_security: scram` does not enable HTTPS here. Protect the endpoint with the monitoring network and firewall.


### `kafka_exporter_port`

HTTP port for the protocol-level `kafka_exporter`, default `9308`. The role configures, starts, and registers it only on the first two Broker-capable nodes ordered by `kafka_seq`; a single-Broker cluster runs one. Every full run refreshes target files for the current placement and stops, disables, and removes stale `kafka_exporter` services and units on unselected nodes.

Exporter protocol version, TLS/SCRAM settings, and placement are internal conventions. No additional public toggle or options parameters exist.


--------

## Security and Resources

### `kafka_security`

Defaults to `plaintext`, and accepts only:

| Value       | Broker/client            | Controller | Authorization                | Purpose                       |
|:------------|:-------------------------|:-----------|:-----------------------------|:------------------------------|
| `plaintext` | PLAINTEXT                | PLAINTEXT  | none                         | Development or a trusted, isolated network |
| `scram`     | SASL_SSL + SCRAM-SHA-512 | mutual TLS | StandardAuthorizer, deny-by-default | Production security baseline  |
{.full-width .wide .expand}

`scram` configures Pigsty CA certificates, internal/administration/monitoring identities, and TLS/SCRAM/ACL activation order together. The manifest records this profile. After formatting, ordinary reruns cannot switch between `plaintext` and `scram` in either direction.

Certificates use shared [`cert_validity`](/docs/infra/param#cert_validity), default `7300d`. KAFKA has no separate validity parameter.


### `kafka_users`

Default `[]`; permitted only in `scram` mode. Supply a list of mappings with only `name`, `password`, `acls`, and `quota`. Non-mappings or unknown top-level keys fail before resource convergence:

```yaml
kafka_users:
  - name: order-service
    password: "{{ vault_kafka_order_password }}"
    acls:
      - resource: topic
        name: order.
        pattern: prefixed
        operations: [Read, Write, Describe]
      - resource: group
        name: order.
        pattern: prefixed
        operations: [Read]
      - resource: transactional_id
        name: order.
        pattern: prefixed
        operations: [Write, Describe]
    quota:
      producer_byte_rate: 10485760
      consumer_byte_rate: 20971520
```

Constraints:

- `name` must be unique in the list and cannot use the reserved role-owned principals `pigsty-monitor`, `pigsty-broker-a`, or `pigsty-broker-b`. Required `password` must be a quoted string of at least 12 characters and should reference secret management.
- ACL `resource`: `topic`, `group`, `transactional_id`, or `cluster`.
- `pattern`: `literal` (default) or `prefixed`.
- Operations: `Read`, `Write`, `Create`, `Delete`, `Alter`, `Describe`, `ClusterAction`, `DescribeConfigs`, `AlterConfigs`, `IdempotentWrite`.
- Quotas: `producer_byte_rate`, `consumer_byte_rate`, `request_percentage`, `controller_mutation_rate`.

For each declared user the role manages the SCRAM password and supported `ALLOW` grants for host `*`. It adds missing grants before revoking excess ones. **Omitting `acls` on a declared user is equivalent to `acls: []` and revokes those managed grants.** Omitted quota keys keep their values. Removing the user entry from `kafka_users` leaves the principal, credentials, and existing grants in place.


### `kafka_topics`

Default `[]`. Supply mappings with only `name`, `partitions`, `replication_factor`, and `config`. Non-mappings or unknown top-level keys fail before resource convergence:

```yaml
kafka_topics:
  - name: order.events
    partitions: 12
    replication_factor: 3
    config:
      min.insync.replicas: 2
      cleanup.policy: delete
      retention.ms: 604800000
```

Validation, including `--check`, checks unique names and requires positive integer partition counts, RF and minISR with `minISR ≤ RF ≤ broker count`. A topic-level `config` overrides the frozen cluster minISR. A replicated topic with `minISR = RF` passes declaration checks but blocks a roll. Apply also checks existing topics.

- Create missing topics idempotently.
- Increase partitions only; decreases fail.
- Reject RF differences from live state and require explicit reassignment.
- Change only keys declared in `config`.
- Never delete a topic because its list entry disappeared.


--------

## Removal Parameters

These 3 parameters belong to the `KAFKA_REMOVE` section (level `G/C/A`) and control `kafka-rm.yml`. They can be configured persistently in `pigsty.yml` (for example, setting `kafka_safeguard: true` globally or per cluster) or overridden on the command line with `-e`. Before removal, confirm the target and backup or rebuild intent; see [Playbooks](/docs/kafka/playbook) for commands and details.


### `kafka_safeguard`

For `kafka-rm.yml` only, level `G/C/A`, default `false`. When `true`, abort before deregistration, retirement, service shutdown, or deletion. This boolean switch does not test whether the cluster is alive.


### `kafka_rm_data`

For `kafka-rm.yml` only, level `G/C/A`, default `null`. Whole-cluster teardown deletes storage by default. Single-member shrink retains it by default. `false` keeps storage and `/etc/kafka` recovery files including the manifest and credential copies. `true` permits deletion of verified storage and recovery files. Only `data` and `metadata` are removed under a mounted data root. Replacement forbids wiping storage. See [Cluster Teardown](/docs/kafka/playbook#cluster-teardown).


### `kafka_rm_pkg`

For `kafka-rm.yml` only, level `G/C/A`, default `false`. When `true`, uninstall mapped `kafka-stack` packages: Kafka, Kafka Exporter, and JMX Exporter. Never uninstall the shared Java runtime.


--------

## Transient Protected Operational Variables

Use these variables only with command-line `-e` for individual operations. They are not persistent parameters and should not be put in `pigsty.yml`:

| Action | Playbook | Transient Variable | Protection Condition |
|:-------|:---------------|:------------------------------------------------------------------------------------|:-------------------------------|
| Gated rolling restart | `kafka.yml` | `kafka_restart=true` (cluster-wide extra-var or per-host var) | Complete cluster; runs behind quorum and min-ISR pre/post gates (e.g. after package upgrade) |
| Rotate internal credentials | `kafka.yml`    | `kafka_rotate_credentials=true`, `kafka_rotate_confirm=<cluster>`                    | A healthy, fully-formatted `scram` cluster with no unfinished prior rotation |
| Rotate certificates | `kafka.yml`    | `kafka_rotate_certificates=true`, `kafka_rotate_confirm=<cluster>`                   | A healthy, fully-formatted `scram` cluster |
| Failed-node replacement | `kafka-rm.yml` | `kafka_replace=true` | One member only, keep data and packages, another live ISR for each affected partition |
{.full-width .wide .expand}

Rotation actions are mutually exclusive and require one exact complete cluster. See [Playbooks](/docs/kafka/playbook) for commands and details.
