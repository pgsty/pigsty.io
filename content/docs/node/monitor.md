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

[Claude Code dashboard definition](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/node/claude-code.json)


----------------

## Alert Rules

Pigsty implements the following alerting rules for NODE:

### Availability Alerts

| Rule             | Level | Description                         |
|------------------|:-----:|-------------------------------------|
| `NodeDown`       | CRIT  | Node is offline                     |
| `HaproxyDown`    | CRIT  | HAProxy service is offline          |
| `VectorDown`     | WARN  | Log collecting agent offline (Vector) |
| `DockerDown`     | WARN  | Container engine offline            |
| `KeepalivedDown` | WARN  | Keepalived daemon offline           |

### CPU Alerts

| Rule          | Level | Description              |
|---------------|:-----:|--------------------------|
| `NodeCpuHigh` | WARN  | CPU usage exceeds 70%    |

### Scheduling Alerts

| Rule           | Level | Description                         |
|----------------|:-----:|-------------------------------------|
| `NodeLoadHigh` | WARN  | Normalized load exceeds 100%        |

### Memory Alerts

| Rule             | Level | Description                    |
|------------------|:-----:|--------------------------------|
| `NodeOutOfMem`   | WARN  | Available memory less than 10% |
| `NodeMemSwapped` | WARN  | Swap usage exceeds 1%          |

### Filesystem Alerts

| Rule              | Level | Description                        |
|-------------------|:-----:|-----------------------------------|
| `NodeFsSpaceFull` | WARN  | Disk usage exceeds 90%            |
| `NodeFsFilesFull` | WARN  | Inode usage exceeds 90%           |
| `NodeFdFull`      | WARN  | File descriptor usage exceeds 90% |

### Disk Alerts

| Rule           | Level | Description                   |
|----------------|:-----:|-------------------------------|
| `NodeDiskSlow` | INFO  | Read/write latency exceeds 32ms |

### Network Protocol Alerts

| Rule                 | Level | Description                          |
|----------------------|:-----:|--------------------------------------|
| `NodeTcpErrHigh`     | WARN  | TCP error rate exceeds 1/s           |
| `NodeTcpRetransHigh` | INFO  | TCP retransmission rate exceeds 1%   |

### Time Synchronization Alerts

| Rule            | Level | Description                |
|-----------------|:-----:|----------------------------|
| `NodeTimeDrift` | WARN  | System time not synchronized |
