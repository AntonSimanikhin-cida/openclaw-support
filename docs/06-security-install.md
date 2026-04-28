# OpenClaw Security & Installation Reference

## Installation
> Source: https://docs.openclaw.ai/install

### Requirements
- **Node.js 22.14+** (Node 24 recommended)
- npm global install: `npm install -g openclaw`

### Install Node (Linux/Ubuntu)
```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### Install Node (macOS)
```bash
brew install node
```

### First-Time Setup
```bash
openclaw onboard                    # interactive wizard
openclaw onboard --mode local       # sets gateway.mode=local
openclaw setup --workspace <path>   # seed workspace on new machine
```

### PATH Fix (`openclaw: command not found`)
```bash
npm prefix -g                       # find global prefix
export PATH="$(npm prefix -g)/bin:$PATH"  # add to ~/.bashrc or ~/.zshrc
```

### Linux Permission Fix (EACCES)
```bash
mkdir -p "$HOME/.npm-global"
npm config set prefix "$HOME/.npm-global"
export PATH="$HOME/.npm-global/bin:$PATH"
```

---

## Docker Installation
> Source: https://docs.openclaw.ai/install/docker

Docker is **optional**. Use it for isolated/containerized gateway.

### Quick Setup
```bash
./scripts/docker/setup.sh           # build + onboard + start
```

### Pre-built Image
```bash
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
./scripts/docker/setup.sh
```
Tags: `main`, `latest`, `<version>` (e.g. `2026.2.26`).

### Manual Flow
```bash
docker build -t openclaw:local -f Dockerfile .
docker compose run --rm --no-deps --entrypoint node openclaw-gateway \
  dist/index.js onboard --mode local --no-install-daemon
docker compose up -d openclaw-gateway
```

### Key Environment Variables
| Variable | Purpose |
|----------|---------|
| `OPENCLAW_IMAGE` | Use remote image instead of building |
| `OPENCLAW_EXTRA_MOUNTS` | Extra host bind mounts |
| `OPENCLAW_SANDBOX` | Opt in to sandbox bootstrap |
| `OPENCLAW_HOME_VOLUME` | Persist `/home/node` in named volume |

### Health Checks
- `/healthz` — liveness (no auth)
- `/readyz` — readiness (waits for channels/hooks)

### Prerequisites
- Docker Desktop/Engine + Docker Compose v2
- At least 2 GB RAM (pnpm install OOM-killed on 1 GB)
- Review `DOCKER-USER` firewall policy for VPS/public hosts

---

## Service Management
> Source: https://docs.openclaw.ai/reference/cli/daemon

### Install as Service
```bash
openclaw gateway install              # launchd (macOS) / systemd (Linux) / schtasks (Windows)
openclaw gateway install --port 18789 --runtime node --token <token>
```

### Manage Service
```bash
openclaw gateway start / stop / restart
openclaw gateway status --deep        # includes system service scan
openclaw gateway uninstall
```

Legacy alias: `openclaw daemon ...`

### Linux (systemd)
Service runs as **user-level** systemd unit:
```bash
systemctl --user start openclaw-gateway
systemctl --user stop openclaw-gateway
systemctl --user status openclaw-gateway
```

---

## Security Model
> Source: https://docs.openclaw.ai/gateway/security

### Trust Model
**Personal assistant model:** one trusted operator boundary per gateway. NOT designed for hostile multi-tenant.

### Quick Audit
```bash
openclaw security audit               # quick scan
openclaw security audit --deep         # live gateway probe
openclaw security audit --fix          # auto-fix common issues
openclaw security audit --json         # machine-readable
```

### Auth Modes
| Mode | Description |
|------|-------------|
| `"none"` | Private ingress only |
| `"token"` | Shared secret (default when `OPENCLAW_GATEWAY_TOKEN` set) |
| `"password"` | Shared password |
| `"trusted-proxy"` | Identity-aware reverse proxy |

### Hardened Baseline
```json
{
  "gateway": { "mode": "local", "bind": "loopback",
    "auth": { "mode": "token", "token": "replace-with-long-random-token" }
  },
  "session": { "dmScope": "per-channel-peer" },
  "tools": {
    "profile": "messaging",
    "deny": ["group:automation", "group:runtime", "group:fs", "sessions_spawn", "sessions_send"],
    "fs": { "workspaceOnly": true },
    "exec": { "security": "deny", "ask": "always" },
    "elevated": { "enabled": false }
  },
  "channels": {
    "whatsapp": { "dmPolicy": "pairing", "groups": { "*": { "requireMention": true } } }
  }
}
```

### Credential Storage
| Credential | Path |
|-----------|------|
| WhatsApp | `~/.openclaw/credentials/whatsapp/<accountId>/creds.json` |
| Telegram | config/env or `channels.telegram.tokenFile` |
| Discord | config/env or SecretRef |
| Pairing allowlists | `~/.openclaw/credentials/<channel>-allowFrom.json` |
| Model auth | `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` |
| File secrets | `~/.openclaw/secrets.json` |
| Exec approvals | `~/.openclaw/exec-approvals.json` |
| Devices | `~/.openclaw/devices/paired.json`, `pending.json` |

### Context Visibility
- `"all"` (default) — keep all supplemental context
- `"allowlist"` — filter to allowed senders only
- `"allowlist_quote"` — like allowlist but keeps one quoted reply

### Audit Priority
1. Open DMs/groups + tools enabled → lock down first
2. Public network exposure → fix immediately
3. Browser control remote exposure → tailnet-only
4. File permissions → no group/world-readable
5. Plugins → only load trusted
6. Model choice → prefer modern instruction-hardened models

---

## Environment Variables
> Source: https://docs.openclaw.ai/gateway/configuration

### .env Loading
- `.env` from cwd, then `~/.openclaw/.env` (neither overrides existing env)
- `env.vars` in config for inline vars
- `${VAR_NAME}` substitution in config strings (uppercase only)

### Key Env Vars
| Variable | Purpose |
|----------|---------|
| `OPENCLAW_GATEWAY_TOKEN` | Gateway auth token |
| `OPENCLAW_GATEWAY_PASSWORD` | Gateway auth password |
| `OPENCLAW_CONFIG_PATH` | Override config file path |
| `OPENCLAW_STATE_DIR` | Override state directory |
| `OPENCLAW_PROFILE` | Use profile-scoped workspace |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token (default account) |
| `DISCORD_BOT_TOKEN` | Discord bot token (default account) |
| `SLACK_APP_TOKEN` / `SLACK_BOT_TOKEN` | Slack tokens |
| `OPENAI_API_KEY` | OpenAI provider |
| `ANTHROPIC_API_KEY` | Anthropic provider |
| `GEMINI_API_KEY` / `GOOGLE_API_KEY` | Google provider |

### SecretRef Objects
```json
{ "source": "env", "provider": "default", "id": "MY_SECRET_VAR" }
```
Sources: `"env"` | `"file"` | `"exec"`

---

## Updating
```bash
openclaw update                       # update to latest
openclaw doctor                       # diagnose post-update issues
openclaw doctor --fix                 # auto-fix
```

## Uninstall
```bash
openclaw uninstall                    # remove OpenClaw
```

## Backup
```bash
openclaw backup                       # backup state + config
```
