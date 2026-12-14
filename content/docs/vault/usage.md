---
title: Usage
weight: 4985
description: Use VAULT through bao and HTTP APIs for KV secrets, Transit encryption, and AppRole credentials.
icon: fa-solid fa-bell-concierge
module: [VAULT]
categories: [Reference]
---

After [configuring](/docs/vault/config) and [deploying](/docs/vault/playbook) VAULT, use this page to get started.
The following engines and authentication methods are enabled by default:

| Path | Type | Purpose |
|:---|:---|:---|
| `secret/` | KV v2 secrets engine | Versioned static secrets such as passwords, API keys, and certificates |
| `transit/` | Transit secrets engine | Encryption as a service; applications send data for encryption/decryption while keys remain in VAULT |
| `auth/approle/` | AppRole authentication | Machine credentials for applications and automation |
| `auth/token/` | Token authentication | Built-in; maximum lease adjusted to ten years |
{.full-width}

OpenBao's API is largely compatible with HashiCorp Vault, so common Vault client libraries and tools generally work directly. See the [OpenBao documentation](https://openbao.org/docs/) for full usage.


--------

## Endpoint

Use HTTPS and verify the server certificate with the Pigsty CA. Select an endpoint for your deployment.

| Item | Value |
|:---|:---|
| Local proxy in [`demo/vault`](/docs/conf/vault/) | `https://127.0.0.1:18200` on hosts with a proxy only |
| Single member or VIP with name resolution | `https://vault.pigsty:8200` |
| CA certificate | `/etc/pki/ca.crt` on managed nodes; `files/pki/ca/ca.crt` on the admin node |
| TLS version | TLS 1.3 minimum |
{.full-width}

The local proxy forwards only to the active member. With a VIP and name resolution configured, `vault.pigsty` points to the VIP. A standby holding it forwards requests to the active member. Elections can cause `307` redirects or `5xx` errors. Retry reads after a short delay. Check whether a write took effect before retrying it.

```bash
export BAO_ADDR=https://127.0.0.1:18200     # Local proxy in demo/vault
# export BAO_ADDR=https://vault.pigsty:8200  # Use this with a service domain
export BAO_CACERT=/etc/pki/ca.crt
```

`bao` is installed with `openbao` on VAULT members. Other nodes can use `curl` with the [HTTP API](#http-api), or install `openbao` to obtain `bao`.


--------

## Administrator Login

Run these examples as root on a VAULT member with the root token. See [Administrator Credentials](/docs/vault/admin#administrator-credentials):

```bash
sudo -i                                     # BAO_ADDR and BAO_CACERT are set by /etc/profile.d/bao.sh
read -rs BAO_TOKEN && export BAO_TOKEN      # Enter the root token; input is hidden
bao secrets list                            # List enabled secrets engines
bao auth list                               # List enabled authentication methods
```

Use the root token only for administration. [Issue credentials with minimal privileges](#issue-application-credentials) to applications.


--------

## KV Secrets

`secret/` uses KV v2, which saves a new version on every write:

```bash
bao kv put secret/app/db username=dbuser_app password='S3cret!'   # Write a secret
bao kv get secret/app/db                                          # Read the latest version
bao kv get -field=password secret/app/db                          # Read one field
bao kv get -version=1 secret/app/db                               # Read a historical version
bao kv list secret/app                                            # List secrets under a path
bao kv metadata get secret/app/db                                 # Inspect version metadata
bao kv delete secret/app/db                                       # Soft-delete the latest version; recover with undelete
```

KV v2 policies and HTTP APIs use `secret/data/<path>` for secret reads/writes and `secret/metadata/<path>` for metadata.

Read the current version with `bao kv metadata get secret/app/db`. If it is `1`, include `"options": {"cas": 1}` in the HTTP write body. If a [response audit failure](/docs/vault/monitor#logs) returns HTTP 500 after version 2 has committed, retrying with the same condition will fail. Read back the result before proceeding to avoid overwriting another client’s update.


--------

## Transit Encryption

`transit/` provides encryption as a service. Applications send data for encryption or decryption without handling keys, suitable for encrypting sensitive database fields in the application layer.

```bash
bao write -f transit/keys/app                                    # Create the app encryption key
bao write transit/encrypt/app plaintext=$(echo -n 'hello' | base64)
# ciphertext    vault:v1:8SDd3WHDOjf7mq69CyCqYjBXAiQQAVZRkFM13ok481zoCmHnSeDX9vyf7w==
bao write -field=plaintext transit/decrypt/app \
  ciphertext='vault:v1:8SDd3WHDOjf7mq69CyCqYjBXAiQQAVZRkFM13ok481zoCmHnSeDX9vyf7w==' | base64 -d
bao write -f transit/keys/app/rotate                             # Rotate the key; old ciphertext remains readable
```

Base64-encode plaintext first. After rotation, new data uses the new key version, while older ciphertext remains decryptable. Use `transit/rewrap/app` to rewrap old ciphertext with the new version.


--------

## Issue Application Credentials

Create a policy with only the permissions each application needs, then issue machine credentials through AppRole:

```bash
# 1. Create a policy: read/write secret/app/ and use the app Transit key only
bao policy write app - <<'EOF'
path "secret/data/app/*"     { capabilities = ["create", "read", "update", "delete", "list"] }
path "secret/metadata/app/*" { capabilities = ["read", "list"] }
path "transit/encrypt/app"   { capabilities = ["update"] }
path "transit/decrypt/app"   { capabilities = ["update"] }
EOF

# 2. Create an AppRole whose login tokens use this policy
bao write auth/approle/role/app token_policies=app token_ttl=1h token_max_ttl=24h

# 3. Read role_id and secret_id and distribute them to the application
bao read -field=role_id auth/approle/role/app/role-id
bao write -f -field=secret_id auth/approle/role/app/secret-id
```

`role_id` acts as a username and `secret_id` as a password. Applications exchange them for a short-lived token, then use that token to access secrets. The examples below assume the application receives `ROLE_ID` and `SECRET_ID` as environment variables through a secure channel.

```bash
bao write auth/approle/login role_id="${ROLE_ID:?}" secret_id="${SECRET_ID:?}"
```

Deliver `secret_id` through a secure channel. Restrict credentials further with `secret_id_ttl`, `secret_id_num_uses`, and `token_bound_cidrs` as needed.

Clients connect to OpenBao directly, and a request forwarded by a standby keeps the original client address. Audit logs and `token_bound_cidrs` therefore see the real source whichever member receives the request.


--------

## HTTP API

Clients without `bao` can call the HTTP API directly. For example, log in with AppRole and read a secret:

```bash
CA="${BAO_CACERT:-/etc/pki/ca.crt}"
URL="${BAO_ADDR:?Set BAO_ADDR for your endpoint first}"

# Log in with AppRole to obtain a client token
TOKEN=$(jq -n '{role_id: env.ROLE_ID, secret_id: env.SECRET_ID}' | \
  curl -fsS --cacert "$CA" --data-binary @- "$URL/v1/auth/approle/login" | jq -er .auth.client_token)

# Read a KV v2 secret; note data/ in the path
curl -s --cacert $CA -H "X-Vault-Token: $TOKEN" $URL/v1/secret/data/app/db | jq .data.data
```

Unauthenticated endpoints support health checks and monitoring:

```bash
curl -s --cacert /etc/pki/ca.crt "$BAO_ADDR/v1/sys/health?standbyok=true"   # Health of the responding member
curl -s --cacert /etc/pki/ca.crt "$BAO_ADDR/v1/sys/leader"                  # Active member
```


--------

## Reserved Paths

These paths and names are used by Pigsty or reserved for future features; do not use them for applications:

| Path / Name | Purpose |
|:---|:---|
| `tde/<pg_cluster>` | KV v2 mount created by [`pgsql-tde.yml`](/docs/pgsql/admin/tde/) on a single node for separate database and WAL keys |
| `kes/<minio_cluster>` | Reserved for MINIO KES keys, KV v2, one per object-storage cluster |
| `tde-<pg_cluster>` | Read-only policy created by `pgsql-tde.yml` for the database to read the keys |
| `kes-*` | Policy names reserved for KES |
| `vault-backup` policy | Backup token; read-only access to `sys/storage/raft/snapshot` |
{.full-width}

Before whole-cluster removal, [`vault-rm.yml`](/docs/vault/playbook#vault-rmyml) attempts to list `tde/*` and `kes/*` mounts. A failed lookup only raises a warning. Verify all consumers independently.
