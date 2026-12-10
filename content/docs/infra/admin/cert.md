---
title: CA and Certificates
weight: 3107
description: Manage Pigsty's self-signed CA, service certificates, and public HTTPS certificates managed by lego.
icon: fa-solid fa-shield-halved
categories: [Task]
---

Pigsty maintains a self-signed Certificate Authority (CA) on the admin node by default. It signs certificates for PostgreSQL, Patroni, etcd, Silo, Nginx, and other internal services. Public Nginx entries can use Let’s Encrypt certificates managed by lego configured through `infra_portal`.

> [!CAUTION] Protect the CA private key
> `files/pki/ca/ca.key` is the trust-root private key for the entire deployment. Never print, commit, upload, or transmit it over an unprotected channel. Back it up with `ca.crt`. Encrypt the backup and tightly restrict read access.

--------

## Self-Signed CA

The `ca` stage of `infra.yml` creates or reuses the CA **locally on the admin node running Ansible**. It does not create the CA on a remote Infra node. The default layout is:

```text
├── ca/                       # CA key, certificate, and OpenSSL CA state
│   ├── ca.key
│   └── ca.crt
├── csr/                      # certificate signing requests
├── misc/                     # generic certificates issued by cert.yml
├── etcd/
├── infra/
├── kafka/
├── minio/                    # MINIO module (Silo) certificates
├── mongo/
├── mysql/
├── nginx/
├── pgsql/
└── vault/                    # VAULT (OpenBao) certificates (0700)
```

Core parameter defaults:

| Parameter               | Default     | Meaning                                           |
|:------------------------|:------------|:--------------------------------------------------|
| `ca_create`             | `true`      | Allow creation when `ca.key` is missing           |
| `ca_cn`                 | `pigsty-ca` | Common Name of the CA certificate                 |
| `cert_validity`         | `7300d`     | Default internal service/client validity (20 years) |
| `nginx_cert_validity`   | `397d`      | Nginx self-signed HTTPS certificate validity      |
{.full-width}

The role hard-codes the CA certificate lifetime to `36500d` (about 100 years). These long-lived certificates serve a controlled internal trust domain. Public browsers do not trust them by default. Clients must explicitly trust `ca.crt`. Public endpoints should use a publicly trusted CA.

Initialize the local CA stage:

```bash
./infra.yml -t ca
```

Running `./infra.yml -t ca` may create a missing key or certificate and therefore changes PKI state. Confirm the admin node, configuration, and existing CA backup first.

--------

## Use an External CA

To reuse an enterprise CA:

1. Set `ca_create: false` in `pigsty.yml`.
2. Place a matching `files/pki/ca/ca.key` and `files/pki/ca/ca.crt` pair on the admin node.
3. Set permissions and verify that the public-key digests match.

```bash
chmod 700 files/pki/ca
chmod 600 files/pki/ca/ca.key
chmod 644 files/pki/ca/ca.crt

# The public-key digests must match; neither command prints private-key material
openssl pkey -in files/pki/ca/ca.key -pubout -outform PEM | openssl sha256
openssl x509 -in files/pki/ca/ca.crt -pubkey -noout | openssl sha256
```

`ca_create: false` prevents generation of a new private key only when `ca.key` is missing. If the key exists and `ca.crt` is missing, the role still creates a new self-signed CA certificate from the key. Always restore the pair together instead of relying on certificate regeneration.

Before running the CA stage, verify the files that will be used, the existing CA backup, and the admin node.

--------

## Back Up and Restore the CA

Retain at least:

- `files/pki/ca/ca.key` and `ca.crt`
- CA state such as `ca.srl`, `index.txt`, and CRL files if issuance/revocation management uses them
- backup time, the CA certificate SHA-256 fingerprint, and restoration instructions

```bash
# Inspect the public CA certificate only
openssl x509 -in files/pki/ca/ca.crt -noout -subject -issuer -dates -fingerprint -sha256
```

Encrypt the backup and store it on controlled offline media or in a secrets-management system. Do not keep an unencrypted tar archive.

First, restore it to an isolated temporary directory. Before replacement, verify the file count, types, permissions, public-key match, and certificate fingerprint.

Loss of `ca.key` does **not** immediately prevent verification of existing certificates. Verification still works if clients trust `ca.crt` and the certificates remain valid and unrevoked.

You can no longer issue, renew, or revoke certificates with the original CA. Recovery usually requires a new CA, reissuance of every certificate, and deployment of a new trust chain.

--------

## Issue Certificates with `cert.yml`

[`cert.yml`](https://github.com/pgsty/pigsty/blob/main/cert.yml) runs locally on the admin node and issues generic certificates with the Pigsty CA. Pass `cn` explicitly instead of relying on the generic script default:

```bash
./cert.yml -e cn=dbuser_dba
```

Default outputs:

```text
files/pki/misc/<cn>.key   # 0600
files/pki/misc/<cn>.crt   # 0600
files/pki/csr/<cn>.csr
```

| Parameter | Default                           | Meaning                   |
|:----------|:----------------------------------|:--------------------------|
| `cn`      | `pigsty`                          | Common Name; set explicitly in real use |
| `san`     | `[DNS:localhost, IP:127.0.0.1]`   | Subject Alternative Names |
| `org`     | `pigsty`                          | Organization              |
| `unit`    | `pigsty`                          | Organizational Unit       |
| `expire`  | `7300d`                           | Validity                   |
| `key`     | `files/pki/misc/<cn>.key`         | Private-key output path   |
| `crt`     | `files/pki/misc/<cn>.crt`         | Certificate output path   |
{.full-width}

Advanced examples:

```bash
# Pass DNS/IP SANs as a JSON list
./cert.yml -e cn=myservice \
  -e '{"san":["DNS:myservice.local","DNS:myservice","IP:10.10.10.50"]}'

# Issue a one-year certificate
./cert.yml -e cn=myservice \
  -e '{"san":["DNS:myservice.local","DNS:myservice","IP:10.10.10.50"]}' \
  -e expire=365d

# When customizing key/crt, provide both paths together
./cert.yml -e cn=custom \
  -e key=/secure/path/custom.key \
  -e crt=/secure/path/custom.crt
```

Verify the certificate without displaying or copying private-key content:

```bash
openssl x509 -in files/pki/misc/myservice.crt -noout -subject -issuer -dates -ext subjectAltName
openssl verify -CAfile files/pki/ca/ca.crt files/pki/misc/myservice.crt
```

A PostgreSQL client certificate's `cn` must match the database role expected by HBA/cert authentication. Install its private key with mode `0600`. With `sslmode=verify-full`, the destination hostname or IP must appear in the server certificate's SANs.

PostgreSQL server certificates (`files/pki/pgsql/<cls>-<seq>.crt`) include `localhost`, `<pg_cluster>`, `<pg_cluster>-<pg_seq>`, `<pg_cluster><pg_dns_suffix>`, instance IP, cluster VIP (`pg_vip_address`), node VIP (`vip_address`), the node IPs and VIP of the [`pg_service_provider`](/docs/pgsql/param#pg_service_provider) group, and the extra DNS names, IPv4 or IPv6 addresses in [`pg_sans`](/docs/pgsql/param/#pg_sans). The list accepts bare values or explicit `DNS:` and `IP:` prefixes. When this SAN list changes, `./pgsql.yml -l <cls> -t pg_cert,pg_reload` reissues them with the cluster's existing key and reloads PostgreSQL.

Nginx self-signed certificates (`files/pki/nginx/pigsty.crt`) include `i.pigsty`, `localhost`, all `domain` / `domains` values in `infra_portal`, all `infra` node IPs, and node `vip_address` when `vip_enabled`. The Nginx task skips reissuance while `pigsty.crt` exists on the control node: after changing domains or VIPs, remove `files/pki/nginx/pigsty.{key,crt}`, then rerun `./infra.yml -l infra -t nginx_cert,nginx_reload`.

--------

## Trust the CA Certificate

Distribute only the public `ca.crt`. Never distribute `ca.key`. Verify its SHA-256 fingerprint through a separate trusted channel before installation.

### Debian / Ubuntu

```bash
sudo cp ca.crt /usr/local/share/ca-certificates/pigsty-ca.crt
sudo update-ca-certificates
```

### RHEL / Rocky / AlmaLinux

```bash
sudo cp ca.crt /etc/pki/ca-trust/source/anchors/pigsty-ca.crt
sudo update-ca-trust
```

### macOS

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain ca.crt
```

### Windows (Administrator PowerShell)

```powershell
Import-Certificate -FilePath .\ca.crt -CertStoreLocation Cert:\LocalMachine\Root
```

Infra Nginx normally exposes the public CA certificate at `http://<infra_ip>/ca.crt`. Verify the fingerprint after download. HTTP transport alone does not prove certificate authenticity.

--------

## Nginx and Let's Encrypt

Pigsty v4.7 uses lego 5 or later for HTTP-01 issuance and renewal. Point public DNS for every name, including aliases, at the signing node. TCP port 80 must serve `/.well-known/acme-challenge/` from `nginx_home/acme` (default `/www/acme`), and the node must be able to reach the ACME server. Custom portals can include `http-01.conf.j2` to serve challenges even when the rest of the site requires authentication or redirects to HTTPS.

A public portal without an explicit `cert` or `key` enrolls under its lowercase primary domain. An explicit `acme: true` also enrolls it. Set `acme: false` or an empty string to opt out. Names under `*.pigsty` are always skipped. Other internal names require explicit enrollment and an ACME CA that accepts them. Set the same `acme` group name on multiple portals to combine their names on one SAN certificate. For a certificate managed outside Pigsty, supply both `cert` and `key`.

```yaml
infra_portal:
  home:
    domain: example.com
    domains: [www.example.com]
    acme: public-web
  grafana:
    domain: grafana.example.com
    endpoint: "${admin_ip}:3000"
    websocket: true
    acme: public-web
```

If other sites on the host depend on Certbot, arrange renewal for them before the first issuance. The `v4.7.0-b1` script attempts to disable the host's Certbot timers **before** issuance. Starting with `e4285df7`, it waits until every configured group has been issued and deployed successfully. Both versions affect host-wide timers without checking which other sites use them.

Run the following from the Pigsty source directory on the admin node. Each INFRA node keeps its own `/var/lib/lego`. With multiple nodes, replace the example IP with the inventory address that receives HTTP-01 requests and distribute the resulting certificate to the other TLS endpoints.

```bash
# A single-node deployment can use make cert. With multiple INFRA nodes, confirm the target first.
./infra.yml -i pigsty.yml -l 10.10.10.10 --list-hosts
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_cert_copy,nginx_reload,nginx_acme \
  --skip-tags nginx_clean,nginx_firewall -e acme_sign=true
```

[`acme_sign`](/docs/infra/param/#acme_sign) enables issuance during deployment and defaults to `false`. After initial issuance, `lego.timer` checks at midnight and noon local time with up to one hour of random delay. It renews only groups already issued on that host. Check the timer, its logs, and the certificate served to clients.

```bash
systemctl list-timers --all lego.timer
journalctl -u lego.service
sudo openssl x509 -in /etc/nginx/conf.d/cert/example.com.crt -noout -dates -ext subjectAltName
openssl s_client -connect example.com:443 -servername example.com -verify_hostname example.com -verify_return_error </dev/null
```

### Migrating from v4.6

1. Replace a portal’s `certbot` field with `acme`. You can omit it for a public domain with its own certificate. Keep the group name for shared certificates. `acme` takes precedence over the old name, including an explicit `false`.
2. Rename `certbot_sign` to `acme_sign`. The old name still works. Express any required account or CA options in [`acme_options`](/docs/infra/param/#acme_options) using lego syntax. Pigsty does not pass through `certbot_email` or `certbot_options`.
3. Install lego 5+ and run the issuance command on the original signing node. When lego has no certificate for a group, Pigsty can reuse a valid certificate from `/etc/letsencrypt/live/<group>/`. The migration affects Pigsty’s old renewal hook and the host’s `certbot.timer` and `certbot-renew.timer` as described above. Existing playbooks can use the `nginx_certbot` alias for `nginx_acme`.

lego keeps its originals in `/var/lib/lego/certificates/`. Pigsty checks the key pair, expiry, and primary hostname, then copies the files to `/etc/nginx/conf.d/cert/<domain>.{crt,key}`. If no new certificate is usable, it retains a valid deployed certificate for the managed portal or falls back to Pigsty’s CA. When it replaces files, it tests the Nginx configuration and, for a running service, verifies that a new worker starts. A failed deployment rolls back the file replacement. Correct the DNS or challenge path and retry a failed issuance.

--------

## Troubleshooting and Acceptance

| Symptom                              | Check                                                        |
|:-------------------------------------|:-------------------------------------------------------------|
| Browser rejects an internal cert     | Correct `ca.crt`, SAN hostname, and system time              |
| `verify-full` fails                  | Connection hostname, SAN, chain, and root certificate        |
| lego HTTP-01 fails                | DNS, port 80, ACME webroot, proxy/CDN, and rate limits       |
| Client still receives the old certificate | Check the signing node, group, lego logs, and certificate at each TLS endpoint |
| Permission denied                    | Private key `0600` (deployed Nginx key is `0640 root:nginx`) |
| Trust breaks after CA rotation       | Roll out client trust, then service certs, then reload services |
{.full-width}

For final acceptance, verify each result separately:

- The certificate content and SANs are correct.
- Chain validation succeeds.
- The service has loaded the new certificate.
- Target clients trust the certificate.
- The renewal timer is enabled and its execution results are available.

A generated file or successful playbook alone does not prove these results.
