---
title: Authentication / HBA
weight: 1604
description: Detailed explanation of Host-Based Authentication (HBA) in Pigsty.
icon: fa-solid fa-key
module: [PGSQL]
categories: [Reference]
---

> Detailed explanation of Host-Based Authentication (HBA) in Pigsty.

Authentication supports [Access Control](/docs/concept/sec/ac) and [Default Privileges](/docs/concept/sec/ac#default-privileges).
PostgreSQL supports several [authentication methods](https://www.postgresql.org/docs/current/client-authentication.html).

This page describes HBA, or Host-Based Authentication.
HBA rules specify which users can access each database, from which locations, and with which authentication methods.


----------------

## Client Authentication

Users must authenticate before they connect to a PostgreSQL database.
By default, they use a password.

You can put the password in the connection string, but this is not secure.
Alternatively, use the `PGPASSWORD` environment variable or a `.pgpass` file.
For details, see [`psql`](https://www.postgresql.org/docs/current/app-psql.html#usage) and [PostgreSQL Connection Strings](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING).

```bash
psql 'host=<host> port=<port> dbname=<dbname> user=<username> password=<password>'
psql postgres://<username>:<password>@<host>:<port>/<dbname>
PGPASSWORD=<password> psql -U <username> -h <host> -p <port> -d <dbname>
```

For example, to connect to Pigsty's default `meta` database, you can use the following connection strings:

```bash
psql 'host=10.10.10.10 port=5432 dbname=meta user=dbuser_dba password=DBUser.DBA'
psql postgres://dbuser_dba:DBUser.DBA@10.10.10.10:5432/meta
PGPASSWORD=DBUser.DBA psql -U dbuser_dba -h 10.10.10.10 -p 5432 -d meta
```

By default, Pigsty enables server-side SSL encryption but does not verify client SSL certificates.
To use client certificates, set `PGSSLCERT` and `PGSSLKEY`, or the `sslkey` and `sslcert` connection parameters.

```bash
psql 'postgres://dbuser_dba:DBUser.DBA@10.10.10.10:5432/meta?sslkey=/path/to/dbuser_dba.key&sslcert=/path/to/dbuser_dba.crt'
```

Use [`cert.yml`](https://github.com/pgsty/pigsty/blob/main/cert.yml) to sign client certificates with the local CA.
Set the certificate `CN` to the username.




----------------

## Defining HBA

In Pigsty, there are four parameters related to HBA rules:

- [`pg_hba_rules`](/docs/pgsql/param#pg_hba_rules): postgres HBA rules
- [`pg_default_hba_rules`](/docs/pgsql/param#pg_default_hba_rules): postgres global default HBA rules
- [`pgb_hba_rules`](/docs/pgsql/param#pgb_hba_rules): pgbouncer HBA rules
- [`pgb_default_hba_rules`](/docs/pgsql/param#pgb_default_hba_rules): pgbouncer global default HBA rules

Each parameter is an array of HBA rule objects.
A rule object can use either of these forms:


### 1. Raw Form

The raw form of HBA is almost identical to the PostgreSQL `pg_hba.conf` format:

```yaml
- title: allow intranet password access
  role: common
  rules:
    - host   all  all  10.0.0.0/8      md5
    - host   all  all  172.16.0.0/12   md5
    - host   all  all  192.168.0.0/16  md5
```

The `rules` field is an array of strings.
Each string contains one raw [HBA rule](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html).
The generated file uses `title` as a comment to explain the following rules.

The `role` field selects the instance roles to which the rule applies.
Pigsty adds the rule when the instance [`pg_role`](/docs/pgsql/param#pg_role) matches `role`.
- `role: common`: Add the rule to all instances.
- `role: primary`: Add the rule only to primary instances.
- `role: replica`: Add the rule only to replica instances.
- `role: offline`: Add the rule to offline instances where [`pg_role`](/docs/pgsql/param#pg_role) = `offline` or [`pg_offline_query`](/docs/pgsql/param#pg_offline_query) = `true`.




### 2. Alias Form

The alias form simplifies HBA rule maintenance.
It replaces `rules` with the `addr`, `auth`, `user`, and `db` fields.
The `title`, `role`, and `order` fields still apply.

```yaml
- addr: 'intra'    # world|intra|infra|admin|local|localhost|cluster|<cidr>
  auth: 'pwd'      # trust|pwd|ssl|cert|deny|<official auth method>
  user: 'all'      # all|${dbsu}|${repl}|${admin}|${monitor}|<user>|<group>
  db: 'all'        # all|replication|....
  rules: []        # raw hba string precedence over above all
  title: allow intranet password access
  order: 100       # Sort weight, lower numbers first (optional, appended by default)
```

- `addr`: **where** - Which IP address ranges are affected by this rule?
  - `world`: All IP addresses
  - `intra`: All intranet IP address ranges: `'10.0.0.0/8', '172.16.0.0/12', '192.168.0.0/16'`
  - `infra`: IP addresses of Infra nodes
  - `admin`: IP addresses of `admin_ip` management nodes
  - `local`: Local Unix Socket
  - `localhost`: Local Unix Socket and TCP 127.0.0.1/32 loopback address
  - `cluster`: IP addresses of all members in the same PostgreSQL cluster
  - `<cidr>`: A specific CIDR address block or IP address
- `auth`: **how** - What authentication method does this rule specify?
  - `deny`: Deny access
  - `trust`: Trust directly, no authentication required
  - `pwd`: Password authentication, uses `md5` or `scram-sha-256` authentication based on the [`pg_pwd_enc`](/docs/pgsql/param#pg_pwd_enc) parameter
  - `sha`/`scram-sha-256`: Force use of `scram-sha-256` password authentication.
  - `md5`: `md5` password authentication, but can also be compatible with `scram-sha-256` authentication, not recommended.
  - `ssl`: On top of password authentication `pwd`, require SSL to be enabled
  - `ssl-md5`: On top of password authentication `md5`, require SSL to be enabled
  - `ssl-sha`: On top of password authentication `sha`, require SSL to be enabled
  - `os`/`ident`: Use `ident` authentication with the operating system user identity
  - `peer`: Use `peer` authentication method, similar to `os ident`
  - `cert`: Use client SSL certificate-based authentication, certificate CN is the username
- `user`: **who**: Which users are affected by this rule?
  - `all`: All users
  - `${dbsu}`: Default database superuser [`pg_dbsu`](/docs/pgsql/param#pg_dbsu)
  - `${repl}`: Default database replication user [`pg_replication_username`](/docs/pgsql/param#pg_replication_username)
  - `${admin}`: Default database admin user [`pg_admin_username`](/docs/pgsql/param#pg_admin_username)
  - `${monitor}`: Default database monitor user [`pg_monitor_username`](/docs/pgsql/param#pg_monitor_username)
  - Other specific users or roles
- `db`: **which**: Which databases are affected by this rule?
  - `all`: All databases
  - `replication`: Allow replication connections (not specifying a specific database)
  - A specific database


### 3. Definition Location

Usually, global HBA rules belong in `all.vars`.
To change the defaults, copy them from [`conf/demo/el.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/el.yml) to `all.vars`, then edit them.

- [`pg_default_hba_rules`](/docs/pgsql/param#pg_default_hba_rules): postgres global default HBA rules
- [`pgb_default_hba_rules`](/docs/pgsql/param#pgb_default_hba_rules): pgbouncer global default HBA rules

Cluster-specific HBA rules are defined in the database cluster-level configuration:

- [`pg_hba_rules`](/docs/pgsql/param#pg_hba_rules): postgres HBA rules
- [`pgb_hba_rules`](/docs/pgsql/param#pgb_hba_rules): pgbouncer HBA rules

Here are some examples of cluster HBA rule definitions:

```yaml
pg-meta:
  hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
  vars:
    pg_cluster: pg-meta
    pg_hba_rules:
      - { user: dbuser_view ,db: all    ,addr: infra        ,auth: pwd  ,title: 'Allow dbuser_view password access to all databases from infrastructure nodes'}
      - { user: all         ,db: all    ,addr: 100.0.0.0/8  ,auth: pwd  ,title: 'Allow all users password access to all databases from K8S network'          }
      - { user: '${admin}'  ,db: all    ,addr: 0.0.0.0/0    ,auth: cert ,title: 'Allow admin user to login from anywhere with client certificate'       }
```



----------------

## Reloading HBA

HBA rules are static configuration.
Reload them after changes to apply the new rules.
The default rules usually need no reload for role or membership changes because they do not depend on those values.

Some HBA rules restrict access by instance role or cluster membership.
Adding or removing instances, or failover, can change where these rules apply.
In these cases, [reload HBA](/docs/pgsql/admin/cluster/#reload-hba) to apply the latest changes.

To reload postgres/pgbouncer hba rules:

```bash
bin/pgsql-hba <cls>                 # Reload hba rules for cluster `<cls>`
bin/pgsql-hba <cls> ip1 ip2...      # Reload hba rules for specific instances
```

The underlying Ansible playbook command actually executed is:

```bash
./pgsql.yml -l <cls> -t pg_hba,pg_reload,pgbouncer_hba,pgbouncer_reload
```




----------------

## Default HBA

Pigsty provides default HBA rules with sufficient security for most uses.
The rules use the alias form to make their purpose clear.

```yaml
pg_default_hba_rules:             # postgres global default HBA rules, ordered by `order`
  - {user: '${dbsu}'    ,db: all         ,addr: local     ,auth: ident ,title: 'dbsu access via local os user ident'  ,order: 100}
  - {user: '${dbsu}'    ,db: replication ,addr: local     ,auth: ident ,title: 'dbsu replication from local os ident' ,order: 150}
  - {user: '${repl}'    ,db: replication ,addr: localhost ,auth: pwd   ,title: 'replicator replication from localhost',order: 200}
  - {user: '${repl}'    ,db: replication ,addr: intra     ,auth: pwd   ,title: 'replicator replication from intranet' ,order: 250}
  - {user: '${repl}'    ,db: postgres    ,addr: intra     ,auth: pwd   ,title: 'replicator postgres db from intranet' ,order: 300}
  - {user: '${monitor}' ,db: all         ,addr: localhost ,auth: pwd   ,title: 'monitor from localhost with password' ,order: 350}
  - {user: '${monitor}' ,db: all         ,addr: infra     ,auth: pwd   ,title: 'monitor from infra host with password',order: 400}
  - {user: '${admin}'   ,db: all         ,addr: intra     ,auth: pwd   ,title: 'admin @ intranet nodes with pwd'      ,order: 450}
  - {user: '${admin}'   ,db: all         ,addr: world     ,auth: ssl   ,title: 'admin @ everywhere with ssl & pwd'    ,order: 500}
  - {user: '+dbrole_readonly',db: all    ,addr: localhost ,auth: pwd   ,title: 'pgbouncer read/write via local socket',order: 550}
  - {user: '+dbrole_readonly',db: all    ,addr: intra     ,auth: pwd   ,title: 'read/write biz user via password'     ,order: 600}
  - {user: '+dbrole_offline' ,db: all    ,addr: intra     ,auth: pwd   ,title: 'allow etl offline tasks from intranet',order: 650}
pgb_default_hba_rules:            # pgbouncer global default HBA rules, ordered by `order`
  - {user: '${dbsu}'    ,db: pgbouncer   ,addr: local     ,auth: peer  ,title: 'dbsu local admin access with os ident',order: 100}
  - {user: 'all'        ,db: all         ,addr: localhost ,auth: pwd   ,title: 'allow all user local access with pwd' ,order: 150}
  - {user: '${monitor}' ,db: pgbouncer   ,addr: intra     ,auth: pwd   ,title: 'monitor access via intranet with pwd' ,order: 200}
  - {user: '${monitor}' ,db: all         ,addr: world     ,auth: deny  ,title: 'reject all other monitor access addr' ,order: 250}
  - {user: '${admin}'   ,db: all         ,addr: intra     ,auth: pwd   ,title: 'admin access via intranet with pwd'   ,order: 300}
  - {user: '${admin}'   ,db: all         ,addr: world     ,auth: deny  ,title: 'reject all other admin access addr'   ,order: 350}
  - {user: 'all'        ,db: all         ,addr: intra     ,auth: pwd   ,title: 'allow all user intra access with pwd' ,order: 400}
```

> **Note**: The `order` field controls rule rendering order. `0-99` is for high-priority rules (such as blacklists), `100-650` is for default rules, and `1000+` is for appended rules. See [HBA Configuration](/docs/pgsql/config/hba/).

> [!DETAILS]- Example: Rendered pg_hba.conf
> ```ini
> #==============================================================#
> # File      :   pg_hba.conf
> # Desc      :   Postgres HBA Rules for pg-meta-1 [primary]
> # Time      :   2023-01-11 15:19
> # Host      :   pg-meta-1 @ 10.10.10.10:5432
> # Path      :   /pg/data/pg_hba.conf
> # Note      :   ANSIBLE MANAGED, DO NOT CHANGE!
> # Author    :   Ruohang Feng (rh@vonng.com)
> # License   :   Apache-2.0
> #==============================================================#
>
> # addr alias
> # local     : /var/run/postgresql
> # admin     : 10.10.10.10
> # infra     : 10.10.10.10
> # intra     : 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
>
> # user alias
> # dbsu    :  postgres
> # repl    :  replicator
> # monitor :  dbuser_monitor
> # admin   :  dbuser_dba
>
> # dbsu access via local os user ident [default]
> local    all                postgres                              ident
>
> # dbsu replication from local os ident [default]
> local    replication        postgres                              ident
>
> # replicator replication from localhost [default]
> local    replication        replicator                            scram-sha-256
> host     replication        replicator         127.0.0.1/32       scram-sha-256
> host     replication        replicator         ::1/128            scram-sha-256
>
> # replicator replication from intranet [default]
> host     replication        replicator         10.0.0.0/8         scram-sha-256
> host     replication        replicator         172.16.0.0/12      scram-sha-256
> host     replication        replicator         192.168.0.0/16     scram-sha-256
>
> # replicator postgres db from intranet [default]
> host     postgres           replicator         10.0.0.0/8         scram-sha-256
> host     postgres           replicator         172.16.0.0/12      scram-sha-256
> host     postgres           replicator         192.168.0.0/16     scram-sha-256
>
> # monitor from localhost with password [default]
> local    all                dbuser_monitor                        scram-sha-256
> host     all                dbuser_monitor     127.0.0.1/32       scram-sha-256
> host     all                dbuser_monitor     ::1/128            scram-sha-256
>
> # monitor from infra host with password [default]
> host     all                dbuser_monitor     10.10.10.10/32     scram-sha-256
>
> # admin @ intranet nodes with pwd [default]
> host     all                dbuser_dba         10.0.0.0/8         scram-sha-256
> host     all                dbuser_dba         172.16.0.0/12      scram-sha-256
> host     all                dbuser_dba         192.168.0.0/16     scram-sha-256
>
> # admin @ everywhere with ssl & pwd [default]
> hostssl  all                dbuser_dba         0.0.0.0/0          scram-sha-256
> hostssl  all                dbuser_dba         ::/0               scram-sha-256
>
> # pgbouncer read/write via local socket [default]
> local    all                +dbrole_readonly                      scram-sha-256
> host     all                +dbrole_readonly   127.0.0.1/32       scram-sha-256
> host     all                +dbrole_readonly   ::1/128            scram-sha-256
>
> # read/write biz user via password [default]
> host     all                +dbrole_readonly   10.0.0.0/8         scram-sha-256
> host     all                +dbrole_readonly   172.16.0.0/12      scram-sha-256
> host     all                +dbrole_readonly   192.168.0.0/16     scram-sha-256
>
> # allow etl offline tasks from intranet [default]
> host     all                +dbrole_offline    10.0.0.0/8         scram-sha-256
> host     all                +dbrole_offline    172.16.0.0/12      scram-sha-256
> host     all                +dbrole_offline    192.168.0.0/16     scram-sha-256
>
> # allow application database intranet access [common] [DISABLED]
> #host    kong            dbuser_kong         10.0.0.0/8          md5
> #host    bytebase        dbuser_bytebase     10.0.0.0/8          md5
> #host    grafana         dbuser_grafana      10.0.0.0/8          md5
>
> ```



> [!DETAILS]- Example: Rendered pgb_hba.conf
> ```ini
> #==============================================================#
> # File      :   pgb_hba.conf
> # Desc      :   Pgbouncer HBA Rules for pg-meta-1 [primary]
> # Time      :   2023-01-11 15:28
> # Host      :   pg-meta-1 @ 10.10.10.10:5432
> # Path      :   /etc/pgbouncer/pgb_hba.conf
> # Note      :   ANSIBLE MANAGED, DO NOT CHANGE!
> # Author    :   Ruohang Feng (rh@vonng.com)
> # License   :   Apache-2.0
> #==============================================================#
>
> # PGBOUNCER HBA RULES FOR pg-meta-1 @ 10.10.10.10:6432
> # ansible managed: 2023-01-11 14:30:58
>
> # addr alias
> # local     : /var/run/postgresql
> # admin     : 10.10.10.10
> # infra     : 10.10.10.10
> # intra     : 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
>
> # user alias
> # dbsu    :  postgres
> # repl    :  replicator
> # monitor :  dbuser_monitor
> # admin   :  dbuser_dba
>
> # dbsu local admin access with os ident [default]
> local    pgbouncer          postgres                              peer
>
> # allow all user local access with pwd [default]
> local    all                all                                   scram-sha-256
> host     all                all                127.0.0.1/32       scram-sha-256
> host     all                all                ::1/128            scram-sha-256
>
> # monitor access via intranet with pwd [default]
> host     pgbouncer          dbuser_monitor     10.0.0.0/8         scram-sha-256
> host     pgbouncer          dbuser_monitor     172.16.0.0/12      scram-sha-256
> host     pgbouncer          dbuser_monitor     192.168.0.0/16     scram-sha-256
>
> # reject all other monitor access addr [default]
> host     all                dbuser_monitor     0.0.0.0/0          reject
> host     all                dbuser_monitor     ::/0               reject
>
> # admin access via intranet with pwd [default]
> host     all                dbuser_dba         10.0.0.0/8         scram-sha-256
> host     all                dbuser_dba         172.16.0.0/12      scram-sha-256
> host     all                dbuser_dba         192.168.0.0/16     scram-sha-256
>
> # reject all other admin access addr [default]
> host     all                dbuser_dba         0.0.0.0/0          reject
> host     all                dbuser_dba         ::/0               reject
>
> # allow all user intra access with pwd [default]
> host     all                all                10.0.0.0/8         scram-sha-256
> host     all                all                172.16.0.0/12      scram-sha-256
> host     all                all                192.168.0.0/16     scram-sha-256
> ```






----------------

## Security Hardening

For higher security, use the hardened [`conf/ha/safe.yml`](https://github.com/pgsty/pigsty/blob/main/conf/ha/safe.yml) template.
It uses these default HBA rules:

```yaml
pg_default_hba_rules:             # postgres host-based auth rules by default, order by `order`
  - {user: '${dbsu}'    ,db: all         ,addr: local     ,auth: ident ,title: 'dbsu access via local os user ident'  ,order: 100}
  - {user: '${dbsu}'    ,db: replication ,addr: local     ,auth: ident ,title: 'dbsu replication from local os ident' ,order: 150}
  - {user: '${repl}'    ,db: replication ,addr: localhost ,auth: ssl   ,title: 'replicator replication from localhost',order: 200}
  - {user: '${repl}'    ,db: replication ,addr: intra     ,auth: ssl   ,title: 'replicator replication from intranet' ,order: 250}
  - {user: '${repl}'    ,db: postgres    ,addr: intra     ,auth: ssl   ,title: 'replicator postgres db from intranet' ,order: 300}
  - {user: '${monitor}' ,db: all         ,addr: localhost ,auth: pwd   ,title: 'monitor from localhost with password' ,order: 350}
  - {user: '${monitor}' ,db: all         ,addr: infra     ,auth: ssl   ,title: 'monitor from infra host with password',order: 400}
  - {user: '${admin}'   ,db: all         ,addr: infra     ,auth: ssl   ,title: 'admin @ infra nodes with pwd & ssl'   ,order: 450}
  - {user: '${admin}'   ,db: all         ,addr: world     ,auth: cert  ,title: 'admin @ everywhere with ssl & cert'   ,order: 500}
  - {user: '+dbrole_readonly',db: all    ,addr: localhost ,auth: ssl   ,title: 'pgbouncer read/write via local socket',order: 550}
  - {user: '+dbrole_readonly',db: all    ,addr: intra     ,auth: ssl   ,title: 'read/write biz user via password'     ,order: 600}
  - {user: '+dbrole_offline' ,db: all    ,addr: intra     ,auth: ssl   ,title: 'allow etl offline tasks from intranet',order: 650}
pgb_default_hba_rules:            # pgbouncer host-based authentication rules, order by `order`
  - {user: '${dbsu}'    ,db: pgbouncer   ,addr: local     ,auth: peer  ,title: 'dbsu local admin access with os ident',order: 100}
  - {user: 'all'        ,db: all         ,addr: localhost ,auth: pwd   ,title: 'allow all user local access with pwd' ,order: 150}
  - {user: '${monitor}' ,db: pgbouncer   ,addr: intra     ,auth: ssl   ,title: 'monitor access via intranet with pwd' ,order: 200}
  - {user: '${monitor}' ,db: all         ,addr: world     ,auth: deny  ,title: 'reject all other monitor access addr' ,order: 250}
  - {user: '${admin}'   ,db: all         ,addr: intra     ,auth: ssl   ,title: 'admin access via intranet with pwd'   ,order: 300}
  - {user: '${admin}'   ,db: all         ,addr: world     ,auth: deny  ,title: 'reject all other admin access addr'   ,order: 350}
  - {user: 'all'        ,db: all         ,addr: intra     ,auth: ssl   ,title: 'allow all user intra access with pwd' ,order: 400}
```

See [**Authentication**](/docs/concept/sec/auth) for methods and default boundaries, and [**Security Considerations**](/docs/deploy/security) for production hardening.
