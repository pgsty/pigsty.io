---
title: CA and Certificates
weight: 3107
description: Manage Pigsty's self-signed CA, service certificates, and public Certbot certificates.
icon: fa-solid fa-shield-halved
categories: [Task]
---

Pigsty maintains a self-signed Certificate Authority (CA) on the admin node by default. It signs certificates for PostgreSQL, Patroni, etcd, Silo, Nginx, and other internal services. Public Nginx entries can use Certbot/Let's Encrypt certificates configured through `infra_portal`.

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

Each `infra_portal` entry can specify a `certbot` certificate name. `/etc/nginx/sign-cert` uses Certbot `webroot`, combines `domain` and `domains` for each certificate name, then calls `/etc/nginx/link-cert` and validates with `nginx -t`.

For existing certificates, `sign-cert` uses `--renew-with-new-domains` to match the configured domain set exactly. `link-cert` requires nonempty `fullchain.pem` / `privkey.pem`, a nonexpired certificate (`openssl x509 -checkend 0`), and a match for the portal's primary `domain` (`openssl x509 -checkhost`). Any failure falls back to `/etc/nginx/conf.d/cert/pigsty.{crt,key}`. After deployment, still inspect the full SAN list and validity period.

Prerequisites:

- Public DNS A/AAAA records resolve to the intended Infra node.
- Port 80 is publicly reachable for HTTP-01, and Nginx serves the ACME webroot.
- `certbot_email` is valid and the Certbot package is installed.
- Portal domains, additional domains, and certificate names are exact.

```yaml
certbot_email: dba@example.com
infra_portal:
  home:
    domain: example.com
    domains: [www.example.com]
    certbot: example.com
  grafana:
    domain: grafana.example.com
    endpoint: "${admin_ip}:3000"
    websocket: true
    certbot: grafana.example.com
```

Update the Nginx configuration and issue certificates:

```bash
dig +short example.com
./infra.yml -l infra -t nginx_config,nginx_launch

./infra.yml -l infra -t nginx_certbot,nginx_reload -e certbot_sign=true
```

> [!WARNING] Verify issuance separately
> `nginx_certbot` uses `ignore_errors: true`. A continuing or successful playbook does not prove certificate issuance. Check Certbot state, certificate files, Nginx configuration, and an actual TLS handshake.

```bash
certbot certificates
test -r /etc/letsencrypt/live/example.com/fullchain.pem
nginx -t
openssl s_client -connect example.com:443 -servername example.com </dev/null
```

Renewal scheduling depends on the Certbot package for the operating system. Do not add a duplicate cron job before checking existing timers and cron configuration:

```bash
systemctl list-timers --all | grep -i certbot
certbot renew --dry-run
```

Updating certificate files alone does not reload them into Nginx. During `nginx_config`, Pigsty writes `/etc/letsencrypt/renewal-hooks/deploy/10-reload-nginx` from `roles/infra/templates/nginx/certbot-deploy-hook`. After successful renewal, it runs `/etc/nginx/link-cert`, `nginx -t`, and `systemctl reload nginx.service`. With an external renewal mechanism, ensure it uses this hook directory or performs the same three steps.

--------

## Troubleshooting and Acceptance

| Symptom                              | Check                                                        |
|:-------------------------------------|:-------------------------------------------------------------|
| Browser rejects an internal cert     | Correct `ca.crt`, SAN hostname, and system time              |
| `verify-full` fails                  | Connection hostname, SAN, chain, and root certificate        |
| Certbot HTTP-01 fails                | DNS, port 80, ACME webroot, proxy/CDN, and rate limits       |
| Playbook succeeds but old cert remains | Ignored `nginx_certbot` errors, `link-cert`, and Nginx reload |
| Permission denied                    | Private key `0600` (deployed Nginx key is `0640 root:nginx`) |
| Trust breaks after CA rotation       | Roll out client trust, then service certs, then reload services |
{.full-width}

For final acceptance, verify each result separately:

- The certificate content and SANs are correct.
- Chain validation succeeds.
- The service has loaded the new certificate.
- Target clients trust the certificate.
- Renewal is configured and passes a dry run.

A generated file or successful playbook alone does not prove these results.
