---
title: FAQ
weight: 4860
description: VIBE module frequently asked questions.
icon: fas fa-question-circle
module: [VIBE]
categories: [Reference]
---

--------

## Deployment

### code-server package not found

Make sure that [`NODE`](/docs/node) and the repository configuration are ready:

```bash
yum repolist    # EL
apt-cache policy   # Debian/Ubuntu, read-only inspection
./infra.yml -l infra -t repo --check
```

### JupyterLab Is Missing or Installation Fails

1. `jupyter_enabled` defaults to `false`; only `conf/vibe.yml` explicitly enables it. For `-t jupyter`, enable it in inventory or pass `-e jupyter_enabled=true`.
2. `jupyter_install` automatically installs the `uv` package via the configured repository before calling `uv venv` to create `jupyter_venv` and installing `jupyterlab` / `ipykernel`. If installation fails, verify repository access (`pigsty-infra`) and network/PyPI reachability.

```bash
which uv
./vibe.yml -l <host> -t jupyter -e jupyter_enabled=true
```

--------

## Access

### Cannot access `/code/` or `/jupyter/`

1. Check service status
2. Check port listening
3. Check Nginx config

```bash
systemctl status code-server
systemctl status jupyter
ss -tlnp | grep 8443
ss -tlnp | grep 8888
nginx -t
```

### WebSocket connection fails

Ensure Nginx enables WebSocket (default is enabled).
If using custom `infra_portal`, set `websocket: true`.

--------

## Password and Token

### Change Code-Server password

First, save the new password in the inventory. This keeps it out of shell history:

```bash
./vibe.yml -l <host> -t code_config,code_launch --check
./vibe.yml -l <host> -t code_config,code_launch
```

### Change JupyterLab token

Set [`jupyter_password`](/docs/vibe/param/#jupyter_password) to a high-entropy random token in the inventory. The current template allows any Origin and disables XSRF checks. Never use an example token, pass `-e jupyter_password=...` on the command line, or expose TCP/8888 directly.

`jupyter_launch` automatically restarts `jupyter` when the configuration changes. If the inventory omits `jupyter_enabled: true`, add `-e jupyter_enabled=true`.

```bash
./vibe.yml -l <host> -e jupyter_enabled=true -t jupyter_config,jupyter_launch --check
./vibe.yml -l <host> -e jupyter_enabled=true -t jupyter_config,jupyter_launch
```

--------

## Claude Code

### CLI not found

Check the `pigsty-infra` repository and the `claude_install` task. The task removes the old `claude` package before installing `claude-code` by default.

```bash
which claude
rpm -q claude-code || dpkg -l claude-code
./vibe.yml -l <host> -t claude_install
```

If `claude_enabled` is disabled in the inventory, enable it for this installation only. The role removes the legacy package before installing `claude-code`.

```bash
./vibe.yml -l '<host>' -t claude_install -e claude_enabled=true
```


### Codex CLI not found

Codex CLI also uses the native `pigsty-infra` package `codex`:

```bash
which codex
rpm -q codex || dpkg -l codex
./vibe.yml -l <host> -t codex_install
```

Ensure `codex_enabled: true` and that the node has the `pigsty-infra` repository. VIBE installs Codex CLI but does not generate its configuration.

### API key not set

```bash
export ANTHROPIC_API_KEY=sk-ant-xxx
# Or add to claude_env and run ./vibe.yml -l <host> -t claude_config
```

### Telemetry not showing

1. **Check the `infra` group and `claude_env`.** `claude_config` merges the existing `env`, the role defaults, and explicit `claude_env` overrides in that order. A nonempty `infra` group supplies the default OTEL endpoints. A `null` override removes the key.
2. **Verify `admin_ip` and control-plane reachability**: OTEL endpoints default to `admin_ip` (falling back to `127.0.0.1` when unset). Check VictoriaMetrics and VictoriaLogs reachability:

```bash
curl http://<admin_ip>:8428/api/v1/status/buildinfo
curl http://<admin_ip>:9428/select/logsql/stats_query
```

Verify that the OTEL endpoints in `~/.claude/settings.json` (`http://<admin_ip>:8428/opentelemetry/v1/metrics` and `http://<admin_ip>:9428/insert/opentelemetry/v1/logs`) are reachable and were not overridden or nulled out via `claude_env`.

--------

## Extensions and Plugins

### Code-Server extension install fails

- Check network
- Try switching `code_gallery`
- Or install VSIX manually

```bash
code-server --install-extension /path/to/extension.vsix
```

### JupyterLab extension install fails

```bash
source /data/venv/bin/activate
pip install jupyterlab-git
systemctl restart jupyter
```
