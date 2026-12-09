---
title: Connect Cloudflare Hyperdrive to a Pigsty Cluster
linkTitle: 'Cloudflare Hyperdrive'
weight: 2104
icon: fa-brands fa-cloudflare
module: [PGSQL]
categories: [Task]
---

[Cloudflare Hyperdrive](https://developers.cloudflare.com/hyperdrive/) pools database connections and caches queries for Cloudflare Workers.
It connects to **one origin**, a host and a port, and with `verify-full` checks that the PostgreSQL certificate matches that host.
This page shows which Pigsty entry to use, how to get the certificate right, and how to wire up Hyperdrive over a private or a public network.


------

## Where Hyperdrive Fits

Each Hyperdrive configuration connects to one origin. Pigsty selects the primary or replica according to its Patroni role. Hyperdrive keeps using the same stable endpoint.

```text
Worker → Hyperdrive → (Tunnel) → VIP or DNS name → HAProxy :5436 → current primary :5432
```

| Entry                                                          | Port   | Notes                                                                                                  |
|:---------------------------------------------------------------|:-------|:-------------------------------------------------------------------------------------------------------|
| VIP of the HAProxy nodes (dedicated `pg_service_provider` group, or node VIP) | `5436` | **Recommended.** The `default` service checks `/primary` and passes traffic straight to PostgreSQL |
| [PG VIP](/docs/pgsql/tutorial/pg-vip/) bound to the primary by `vip-manager` | `5432` | No HAProxy hop                                                                                         |
| `primary` service                                              | `5433` | Goes to Pgbouncer, whose client TLS is off by default ([`pgbouncer_sslmode`](/docs/pgsql/param#pgbouncer_sslmode)); Hyperdrive pools connections already |
{.full-width}

Use a separate Hyperdrive configuration for read traffic. The default `5434` service goes through PgBouncer and requires client TLS and an allowed database and user. Its `/read-only` check allows fallback to the primary. To connect only to replicas, define a direct PostgreSQL service in [`pg_services`](/docs/pgsql/param/#pg_services) and use a read-only database account.

```yaml
pg_services:
  - { name: hyperdrive-ro, port: 15434, dest: postgres, check: /replica, selector: '[]' }
```

**High availability.** Hyperdrive itself is run by Cloudflare. On your side, make the origin a VIP, or a DNS name that resolves to one.
A single HAProxy node IP is a single point of failure. On failover, HAProxy closes the sessions on the old primary (`on-marked-down shutdown-sessions`), and Hyperdrive reconnects to the same origin, which now reaches the new primary.
Cloudflare states that Hyperdrive detects most failovers on its own; if pooled connections stay on the old primary, [restart the pool](https://developers.cloudflare.com/hyperdrive/concepts/connection-pooling/#restart-the-connection-pool).


------

## Certificate

HAProxy passes TLS through, so PostgreSQL itself presents the certificate.
With `verify-full`, the origin hostname must be in the SAN of **every member** that may answer.
If the origin uses a built-in cluster name such as `pg-meta.db.example.com` below, you can reuse a certificate that already covers it. If the application uses a separate name such as `writer.example.net`, add it to [`pg_sans`](/docs/pgsql/param/#pg_sans) at the cluster level. The example also shows IPv4 and IPv6 entries for clients that connect directly by address. Include the entries your clients use.

```yaml
pg-meta:
  vars:
    pg_sans:
      - 'writer.example.net'  # DNS:writer.example.net
      - '203.0.113.10'        # IP:203.0.113.10
      - '2001:db8::10'        # IP:2001:db8::10
```

When the SAN set changes, use a control-node role that supports `pg_sans` to reissue the certificates with the existing cluster key and CA. Reload PostgreSQL to serve the new certificates. Existing PostgreSQL sessions continue.

```bash
./pgsql.yml -l pg-meta -t pg_cert,pg_reload
```

Start a **new** TLS connection through the endpoint to verify the origin hostname and certificate chain. OpenSSL returns a nonzero exit status if verification fails.

```bash
openssl s_client -starttls postgres -connect 10.10.10.3:5436 \
  -servername writer.example.net -verify_hostname writer.example.net \
  -verify_return_error -brief -CAfile files/pki/ca/ca.crt </dev/null
```

Hyperdrive needs only the public CA certificate `files/pki/ca/ca.crt`. Never upload `files/pki/ca/ca.key`.

Create a dedicated database user for Hyperdrive in [`pg_users`](/docs/pgsql/config/user/), for example `{ name: dbuser_hyperdrive, password: ..., roles: [ dbrole_readwrite ] }`.
Its connections reach PostgreSQL from the HAProxy node or the `cloudflared` host, which the default intranet password HBA rule already allows.


------

## Private Network: Workers VPC

Over [Workers VPC](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database-vpc/), Hyperdrive reaches the cluster through a Cloudflare Tunnel, and no database port is exposed to the Internet.
Workers VPC was in public beta when this page was written.

1. Run `cloudflared` for one tunnel on two or more nodes that can reach the entry, such as the dedicated HAProxy nodes, so that losing one node does not cut the tunnel. Allow outbound UDP 7844.
2. Give the entry a name that the tunnel's resolver can look up. Pigsty registers `<pg_cluster><pg_dns_suffix>` in the INFRA `dnsmasq`. With a dedicated HAProxy group, point that record at the group's VIP with [`pg_dns_target`](/docs/pgsql/param#pg_dns_target):

   ```yaml
   pg-meta:
     vars:
       pg_dns_suffix: .db.example.com   # cluster name: pg-meta.db.example.com, already in the certificate SAN
       pg_dns_target: 10.10.10.3        # resolve it to the VIP of the dedicated haproxy group
       pg_service_provider: proxy
   ```

   On an existing cluster, apply `pg_cert,pg_reload,pg_dns` after changing the suffix to update the certificates and Pigsty-managed DNS records. A change to `pg_dns_target` alone requires `pg_dns`. If you move the service to a dedicated proxy group, also apply `pg_service` to publish it there. Confirm from the tunnel connector that the name resolves to the intended VIP.

3. Upload the CA, create a TCP VPC service on the name and port `5436`, then create Hyperdrive on that service.

   ```bash
   wr() { npx wrangler@4.170.0 "$@"; }
   wr cert upload certificate-authority --ca-cert files/pki/ca/ca.crt --name pigsty-ca

   wr vpc service create pg-meta --type tcp --app-protocol postgresql \
     --hostname pg-meta.db.example.com --resolver-ips 10.10.10.10 \
     --tunnel-id "$TUNNEL_ID" --tcp-port 5436 \
     --certificate-authority "$CA_ID" --cert-verification-mode verify_full

   wr hyperdrive create pg-meta --service-id "$VPC_SERVICE_ID" --scheme postgresql \
     --database meta --user dbuser_hyperdrive --password "$DB_PASSWORD"
   ```

`--resolver-ips` specifies the DNS server the connector queries, here the INFRA node. Use a private hostname with `verify_full` to verify the origin's identity. Cloudflare's [fixed-IP example](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database-vpc/#tls-certificate-verification) uses `verify_ca`, which checks only the certificate chain.


------

## Public Network

For a public endpoint, use `writer.example.net` from the SAN example. Upload the Pigsty CA public certificate as shown above, set `CA_ID` to the returned ID, and create the Hyperdrive configuration.

```bash
npx wrangler@4.170.0 hyperdrive create pg-meta \
  --origin-host writer.example.net --origin-port 5436 --origin-scheme postgresql \
  --database meta --origin-user dbuser_hyperdrive --origin-password "$DB_PASSWORD" \
  --ca-certificate-id "$CA_ID" --sslmode verify-full
```

The hostname must resolve to a public address. A proxied (orange cloud) Cloudflare DNS record does not carry PostgreSQL, so use a DNS-only record.
Open the port only to the [Cloudflare IP ranges](https://developers.cloudflare.com/hyperdrive/configuration/firewall-and-networking-configuration/). Other Cloudflare customers share these ranges, so the database password and HBA rules still decide who can log in.


------

## Bind a Worker

```toml
# wrangler.toml
compatibility_flags = [ "nodejs_compat" ]

[[hyperdrive]]
binding = "HYPERDRIVE"
id = "<HYPERDRIVE_CONFIG_ID>"
```

The Worker connects with `env.HYPERDRIVE.connectionString` and a PostgreSQL driver such as `pg`.
Hyperdrive tests the origin when you create or update a configuration. After a switchover, run `SELECT inet_server_addr(), pg_is_in_recovery()` through the Worker. Check that the address belongs to the new primary and that the recovery flag is `false`.
