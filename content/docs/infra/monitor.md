---
title: Monitoring
description: How to perform self-monitoring of infrastructure in Pigsty?
weight: 3050
icon: fa-solid fa-binoculars
categories: [Reference]
---


This document describes monitoring dashboards and alert rules for the INFRA module in Pigsty.


----------------

## Dashboards

The current [`files/grafana/infra`](https://github.com/pgsty/pigsty/tree/main/files/grafana/infra) directory contains **12 dashboards**. The table also includes **Pigsty Home** from the root directory. See [Monitoring System](/docs/concept/monitor/) for overall dashboard and rule counts, and [Metrics](/docs/infra/metric/) for endpoints and labels.

| Dashboard | Description |
|:-----|:-----|
| [Pigsty Home](https://demo.pigsty.cc/ui/d/pigsty) | Pigsty monitoring system homepage |
| [INFRA Overview](https://demo.pigsty.cc/ui/d/infra-overview) | Pigsty infrastructure self-monitoring overview |
| [Nginx Instance](https://demo.pigsty.cc/ui/d/nginx-instance) | Nginx metrics and logs |
| [Grafana Instance](https://demo.pigsty.cc/ui/d/grafana-instance) | Grafana metrics and logs |
| [VictoriaMetrics Instance (definition)](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/infra/vmetrics-instance.json) | VictoriaMetrics scraping/query status |
| [VMAlert Instance (definition)](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/infra/vmalert-instance.json) | Alert rule execution status |
| [Alertmanager Instance (definition)](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/infra/alertmanager-instance.json) | Alert aggregation and notifications |
| [VictoriaLogs Instance (definition)](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/vlogs-instance.json) | Log ingestion, querying, and indexing |
| [Logs Instance (definition)](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/infra/logs-instance.json) | View log information on a single node |
| [VictoriaTraces Instance (definition)](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/vtraces-instance.json) | Trace storage and querying |
| [Inventory CMDB (definition)](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/inventory-cmdb.json) | Browse PostgreSQL clusters, instances, services, and databases plus Redis clusters, instances, and nodes from CMDB views |
| [ETCD Overview](https://demo.pigsty.cc/ui/d/etcd-overview) | etcd cluster monitoring |
| [Vault Overview](https://demo.pigsty.cc/ui/d/vault-overview) | Vault (OpenBao) secrets cluster monitoring |
{.wide .expand}

On Pigsty Home, a dark red tile under `Instances` indicates a failed check. PostgreSQL and Node checks are independent even on the same host. Select a tile to open its instance dashboard.

On Pigsty Home and INFRA Overview, the `Firing` and `Pending` counts reflect the end of the selected time range. The list groups alerts still firing at that point by name and severity. Use the history chart to find alerts that have already resolved.

- **Nginx Instance** measures uptime from the start of the Nginx exporter. The `stub_status` endpoint does not report the Nginx start time.
- **Grafana Instance** groups `queryData` request rates, mean duration, and mean request size by data source plugin. One request can batch multiple queries.
- **VictoriaLogs and VictoriaTraces** include metadata requests under `/select/` in their request rates. Concurrent queries count only running queries. A single trace request may carry several spans, so check both insert requests and ingested spans per second.

----------------

## Alert Rules

Pigsty provides the following two alert rules for the INFRA module:

| Alert Rule | Description |
|:---------|:-----|
| `InfraDown` | Infrastructure component is down |
| `AgentDown` | Monitoring agent is down |

Both alerts fire when the corresponding recorded metric stays below `1` for one minute, with severity `CRIT`. `AgentDown` covers the actual exclusion list in `agent_up`, not every exporter; see [Current Recording Rules](/docs/infra/metric#current-recording-rules). Source comments and alert summaries still contain older component names and the `type` label. Current registration uses `cls` / `ins`; troubleshoot using expressions and actual labels.

You can modify or add new infrastructure alert rules in [`files/victoria/rules/infra.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/infra.yml).


### Alert Rule Configuration

```yaml
################################################################
#                Infrastructure Alert Rules                    #
################################################################
- name: infra-alert
  rules:

    #==============================================================#
    #                       Infra Aliveness                        #
    #==============================================================#
    # infra components (prometheus,grafana) down for 1m triggers a P1 alert
    - alert: InfraDown
      expr: infra_up < 1
      for: 1m
      labels: { level: 0, severity: CRIT, category: infra }
      annotations:
        summary: "CRIT InfraDown {{ $labels.type }}@{{ $labels.instance }}"
        description: |
          infra_up[type={{ $labels.type }}, instance={{ $labels.instance }}] = {{ $value  | printf "%.2f" }} < 1

    #==============================================================#
    #                       Agent Aliveness                        #
    #==============================================================#

    # agent aliveness are determined directly by exporter aliveness
    # including: node_exporter, pg_exporter, pgbouncer_exporter, haproxy_exporter
    - alert: AgentDown
      expr: agent_up < 1
      for: 1m
      labels: { level: 0, severity: CRIT, category: infra }
      annotations:
        summary: 'CRIT AgentDown {{ $labels.ins }}@{{ $labels.instance }}'
        description: |
          agent_up[ins={{ $labels.ins }}, instance={{ $labels.instance }}] = {{ $value  | printf "%.2f" }} < 1
```
