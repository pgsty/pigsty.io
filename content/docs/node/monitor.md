---
title: Monitoring
weight: 3260
description: Monitor NODE in Pigsty with dashboards and alerting rules
icon: fa-solid fa-binoculars
categories: [Reference]
---

The NODE dashboard directory contains 10 monitoring dashboards. Pigsty also provides comprehensive alert rules.


----------------

## Dashboards

The NODE dashboard directory currently contains 10 dashboards. The JuiceFS and Claude Code dashboards show data only after those components are deployed and emit metrics.

### NODE Overview

Shows all host nodes in the current environment.

`Normalized Load (1m)` divides each node’s one-minute load average by its CPU core count so you can compare hosts of different sizes. HAProxy shows sessions and `UP` routes per service across proxies.

[![node-overview.jpg](/img/dashboard/node-overview.jpg)](https://demo.pigsty.cc/ui/d/node-overview)


### NODE Cluster

Shows detailed monitoring data for a specific host cluster.

[![node-cluster.jpg](/img/dashboard/node-cluster.jpg)](https://demo.pigsty.cc/ui/d/node-cluster)


### Node Instance

Shows detailed monitoring data for one host node.

[![node-instance.jpg](/img/dashboard/node-instance.jpg)](https://demo.pigsty.cc/ui/d/node-instance)


### NODE Alert

Shows alerts for all hosts in the environment.

The `Firing` and `Pending` counts reflect the end of the selected time range. The list groups alerts still firing at that point by name and severity. Use the history chart to find alerts that have already resolved.

[![node-alert.jpg](/img/dashboard/node-alert.jpg)](https://demo.pigsty.cc/ui/d/node-alert)


### NODE VIP

Monitors detailed status of L2 virtual IPs.

[![node-vip.jpg](/img/dashboard/node-vip.jpg)](https://demo.pigsty.cc/ui/d/node-vip)


### Node Haproxy

`Service Status` counts frontends and backends in the `UP` state, plotting backends below zero. `Server Status by Service` shows each backend separately for each service. A value of `1` means the route is up and `0` means it is down.

`Route Matrix` aggregates routes across the cluster’s proxies. Green means at least one proxy reports the route as `UP`. Gray means proxies reported the route but none reported it as `UP`. An empty cell means there was no sample for that route. Check route health even when the current session count is zero.

[![node-haproxy.jpg](/img/dashboard/node-haproxy.jpg)](https://demo.pigsty.cc/ui/d/node-haproxy)


### Node Disk

Focuses on per-disk I/O latency, throughput, queue depth, and other storage metrics.

[![node-disk.webp](/img/panel/node-disk.webp)](https://demo.pigsty.cc/ui/d/node-disk)


### Node Vector

Shows Vector collection and forwarding status, plus log-pipeline health.

Input rates count events and bytes received by `source` components. Output rates count events and bytes sent by `sink` components. Both use one-minute averages and exclude intermediate transforms to avoid double counting.

[![node-vector.webp](/img/dashboard/node-vector.webp)](https://demo.pigsty.cc/ui/d/node-vector)


### Node JuiceFS

Shows JuiceFS client cache, object storage, metadata operations, and read/write performance.

[Open the Node JuiceFS Dashboard](https://demo.pigsty.cc/ui/d/node-juice)


### Claude Code

Shows sessions, tokens, costs, and logs reported by Claude Code through OpenTelemetry.

[Claude Code dashboard definition](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/node/claude-code.json)


----------------

## Alert Rules

These 16 alerts come from the [NODE rule file](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/node.yml). The hold time measures how long the condition must remain true. The metric can have its own lookback window.

### Availability Alerts

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `NodeDown` | CRIT | 1m | `node_up < 1` | Node is offline |
| `HaproxyDown` | CRIT | 1m | `haproxy_up < 1` | HAProxy service is offline |
| `VectorDown` | WARN | 1m | `vector_up < 1` | Log collecting agent offline (Vector) |
| `DockerDown` | WARN | 1m | `docker_up < 1` | Container engine offline |
| `KeepalivedDown` | WARN | 1m | `keepalived_up < 1` | Keepalived daemon offline |

### CPU Alerts

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `NodeCpuHigh` | WARN | 1m | `node:ins:cpu_usage_1m > 0.70` | CPU usage exceeds 70% |

### Scheduling Alerts

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `NodeLoadHigh` | WARN | 1m | `node:ins:stdload1 > 1` | Normalized load exceeds 100% |

### Memory Alerts

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `NodeOutOfMem` | WARN | 1m | `node:ins:mem_avail < 0.10` | Available memory less than 10% |
| `NodeMemSwapped` | WARN | 5m | `node:ins:swap_usage > 0.01` | Swap usage exceeds 1% |

### Filesystem Alerts

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `NodeFsSpaceFull` | WARN | 1m | `node:fs:space_usage > 0.90` | Disk usage exceeds 90% |
| `NodeFsFilesFull` | WARN | 1m | `node:fs:inode_usage > 0.90` | Inode usage exceeds 90% |
| `NodeFdFull` | WARN | 1m | `node:ins:fd_usage > 0.90` | File descriptor usage exceeds 90% |

### Disk Alerts

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `NodeDiskSlow` | INFO | 1m | 1-minute mean read or write latency > 32 ms for `device="dfa"` | Check the device label and I/O workload |

> [!NOTE] Check disk coverage
> `NodeDiskSlow` selects only `device="dfa"`. Run `count by (device) (node:dev:disk_read_rt_1m)` in VictoriaMetrics to check the device names. The rule cannot fire for hosts with only other devices such as `vda`, `vdb` or `nvme0n1`. Match both the read and write selectors to your data disks and review the expected alert volume.

### Network Protocol Alerts

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `NodeTcpErrHigh` | WARN | 1m | `rate(node:ins:tcp_error[1m]) > 1` | TCP error rate exceeds 1/s |
| `NodeTcpRetransHigh` | INFO | 1m | `node:ins:tcp_retrans_ratio1m > 1e-2` | TCP retransmission rate exceeds 1% |

### Time Synchronization Alerts

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `NodeTimeDrift` | WARN | 1m | `node_timex_sync_status != 1` | System time not synchronized |
