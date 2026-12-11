---
title: 'HA Drill: Handling 2-of-3 Node Failure'
linkTitle: 'HA Drill: 2/3 Failure'
date: 2025-01-11
weight: 2101
description: 'HA scenario response plan: When two of three nodes fail and auto-failover
  doesn''t work, how to recover from the emergency state?'
icon: fa-solid fa-arrow-right-from-bracket
module: [PGSQL]
categories: [Task, Concept]
---


In a typical 3-node HA deployment, simultaneous failure of two nodes removes the majority.
The system usually cannot complete automatic failover and needs manual intervention.

First, assess the two failed servers.
If they can restart quickly, prioritize their recovery.
Otherwise, use the **Emergency Recovery Procedure**.

This example assumes that the administration node (`10.10.10.10`) and a second member (`10.10.10.11`) have failed, leaving the replica at `10.10.10.12`. Before manual promotion, fence both failed hosts and verify that the old primary cannot accept writes. Keep them fenced until controlled rejoin. Check the survivor’s replay position and confirm that any loss of unreplicated transactions is acceptable before proceeding.

- Adjust HAProxy configuration to direct traffic to the primary.
- Stop Patroni and manually promote the PostgreSQL replica to primary.


--------

## Adjust HAProxy Configuration

If connections bypass HAProxy, skip this step.
If connections use HAProxy, change its configuration to direct read/write traffic to the primary manually.

- Edit `/etc/haproxy/conf.d/<pg_cluster>-primary.cfg`, where `<pg_cluster>` is your PostgreSQL cluster name, e.g., `pg-meta`.
- Comment out the health check configuration options to stop health checks.
- Comment out the other two failed machines in the server list, keeping only the current primary server.

```ini
listen pg-meta-primary
    bind *:5433
    mode tcp
    maxconn 5000
    balance roundrobin

    # Comment out the following four health check lines
    #option httpchk                               # <---- remove this
    #option http-keep-alive                       # <---- remove this
    #http-check send meth OPTIONS uri /primary    # <---- remove this
    #http-check expect status 200                 # <---- remove this

    default-server inter 2s fastinter 1s downinter 2s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100
    server pg-meta-3 10.10.10.12:6432 weight 100 # <---- remove `check port 8008` so checks don't fail when Patroni stops

    # Comment out the other two failed machines
    #server pg-meta-2 10.10.10.11:6432 check port 8008 weight 100 <---- comment this
    #server pg-meta-1 10.10.10.10:6432 check port 8008 weight 100 <---- comment this
```

After you change the configuration, wait until primary promotion before you run `systemctl reload haproxy`.
The new configuration disables HAProxy primary health checks, which use Patroni by default.
HAProxy then directs write traffic to the current primary.


--------

## Manually Promote Replica

Run these commands on the surviving replica. The example uses the default data directory, `/pg/data`. After stopping Patroni, check the PostgreSQL status. If the instance is stopped, verify that the existing data directory contains `standby.signal` before starting it.

```bash
sudo systemctl stop patroni
sudo -iu postgres pg_ctl -D /pg/data status
```

```bash
# Only if PostgreSQL is stopped
sudo -iu postgres test -f /pg/data/standby.signal && sudo -iu postgres pg_ctl -D /pg/data -w start
```

```bash
sudo -iu postgres psql -X -c 'SELECT pg_is_in_recovery();'
```

Verify that `pg_is_in_recovery()` returns `t` before promoting the replica. After promotion it should return `f`.

```bash
sudo -iu postgres pg_ctl -D /pg/data -w promote
sudo -iu postgres psql -X -c 'SELECT pg_is_in_recovery();'
```

Test that the application account can commit a write over a direct connection. Strict synchronous replication can leave commits waiting if no synchronous standby is available. Once writes succeed, validate and reload the edited configuration on the HAProxy node.

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d && sudo systemctl reload haproxy
```

--------

## Avoid Split Brain

Until the old nodes rejoin, keep their database services isolated from clients. Route applications only to the verified writable primary on `10.10.10.12`.

Then decide the next steps based on the specific situation:

- A: The two servers have temporary failures (e.g., network/power outage) and can be repaired in place to continue service.
- B: The two failed servers have permanent failures (e.g., hardware damage) and will be removed and decommissioned.



--------

## Recovery After Temporary Failure

Recover one host at a time, starting with etcd on the administration node. Prevent Patroni and PostgreSQL from starting automatically before booting a returning host. Restore communication between the original etcd members to regain quorum while keeping their database instances fenced.

Start Patroni on the surviving primary. Verify its leadership with `pg list` and check that it accepts writes before rejoining the other members one at a time. Save a copy of each old data directory. A diverged member can use `pg_rewind` if its prerequisites are met. Otherwise, [reinitialize the replica](/docs/pgsql/admin/patroni/#reinit-replica) from the new primary. Restore the Patroni health checks in HAProxy once the replicas connect and replay WAL from the new primary.

--------

## Recovery After Permanent Failure

After permanent failure, first recover `~/pigsty` on the administration node.
The essential files are `pigsty.yml` and `files/pki/ca/ca.key`.

> If you cannot retrieve these two files or their backups, deploy a new Pigsty installation.
> Migrate the existing cluster through [Backup Cluster](/docs/pgsql/config/cluster/#standby-cluster).
>
> Keep regular encrypted backups of `pigsty.yml` and `files/pki/ca/`. Restrict access and test that you can restore the original CA certificate and private key.



### Configuration Repair

You can use the surviving node as the new administration node.
Copy `~/pigsty` to it, then adjust the configuration.
For example, replace the original administration node `10.10.10.10` with the surviving node `10.10.10.12`:

```yaml
all:
  vars:
    admin_ip: 10.10.10.12               # Use new admin node address
    node_etc_hosts: [10.10.10.12 i.pigsty sss.pigsty]
    infra_portal: {}                    # Also modify other configs referencing old admin IP (10.10.10.10)

  children:

    infra:                              # Adjust Infra cluster
      hosts:
        # 10.10.10.10: { infra_seq: 1 } # Old Infra node
        10.10.10.12: { infra_seq: 3 }   # New Infra node

    etcd:                               # Adjust ETCD cluster
      hosts:
        #10.10.10.10: { etcd_seq: 1 }   # Comment out this failed node
        #10.10.10.11: { etcd_seq: 2 }   # Comment out this failed node
        10.10.10.12: { etcd_seq: 3 }    # Keep surviving node
      vars:
        etcd_cluster: etcd

    pg-meta:                            # Adjust PGSQL cluster configuration
      hosts:
        #10.10.10.10: { pg_seq: 1, pg_role: primary }
        #10.10.10.11: { pg_seq: 2, pg_role: replica }
        #10.10.10.12: { pg_seq: 3, pg_role: replica , pg_offline_query: true }
        10.10.10.12: { pg_seq: 3, pg_role: primary , pg_offline_query: true }
      vars:
        pg_cluster: pg-meta
```


### ETCD Repair

This drill assumes the two failed members have been permanently fenced, the old DCS data has been saved separately, and you intend to create a fresh single-node etcd cluster. Check the edited inventory with `--list-hosts`. The `etcd` group should contain only the survivor, `10.10.10.12`. The removal playbook deletes its old etcd data.

```bash
./etcd.yml -l etcd --list-hosts
./etcd-rm.yml -l 10.10.10.12 -e etcd_safeguard=false
./etcd.yml -l 10.10.10.12
```

Follow the instructions in [ETCD Reload Configuration](/docs/etcd/admin#reload-config) to adjust ETCD Endpoint references.


### INFRA Repair

If the surviving node does not have the INFRA module, configure and install it on that node.
Run this command:

```bash
./infra.yml -l 10.10.10.12
```

Repair monitoring on the current node:

```bash
./node.yml -l 10.10.10.12 -t monitor
```


### PGSQL Repair

```bash
./pgsql.yml -l 10.10.10.12 -t pg_conf                            # Regenerate PG configuration files
sudo systemctl start patroni                      # Start Patroni on the surviving primary
```

Verify the leader with `pg list`, check writability and application connectivity, and restore the Patroni health checks in HAProxy. Then add replacement nodes using the standard expansion procedure.
