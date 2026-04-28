# OpenClaw Gateway & Infrastructure Reference

## Configuration
> Source: https://docs.openclaw.ai/gateway/configuration

Config file: `~/.openclaw/openclaw.json` (JSON5 supported). If missing, safe defaults used.

### Editing Config
- `openclaw onboard` / `openclaw configure` — interactive wizard
- `openclaw config get/set/unset` — CLI one-liners
- Control UI at `http://127.0.0.1:18789` → Config tab
- Direct edit — gateway watches file and hot-reloads

### Minimal Config
```json
{
  "agents": { "defaults": { "workspace": "~/.openclaw/workspace" } },
  "channels": { "whatsapp": { "allowFrom": ["+15555550123"] } }
}
```

### DM Policies
| Policy | Behavior |
|--------|----------|
| `"pairing"` (default) | Unknown senders get one-time pairing code |
| `"allowlist"` | Only senders in `allowFrom` |
| `"open"` | Allow all DMs (requires `allowFrom: ["*"]`) |
| `"disabled"` | Ignore all DMs |

### Model Config
```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-6",
        "fallbacks": ["openai/gpt-5.4"]
      },
      "models": {
        "anthropic/claude-sonnet-4-6": { "alias": "Sonnet" }
      }
    }
  }
}
```
- `agents.defaults.models` = model catalog + allowlist for `/model`
- Model refs: `provider/model` format
- `agents.defaults.imageMaxDimensionPx`: transcript image downscaling (default: 1200)

### Session Config
```json
{
  "session": {
    "dmScope": "per-channel-peer",
    "threadBindings": { "enabled": true, "idleHours": 24, "maxAgeHours": 0 },
    "reset": { "mode": "daily", "atHour": 4, "idleMinutes": 120 }
  }
}
```
- `dmScope`: `"main"` | `"per-peer"` | `"per-channel-peer"` | `"per-account-channel-peer"`

### Sandboxing
```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main",
        "scope": "agent"
      }
    }
  }
}
```
- `mode`: `"off"` | `"non-main"` | `"all"`
- `scope`: `"session"` | `"agent"` | `"shared"`
- Build image first: `scripts/sandbox-setup.sh`

### Heartbeat
```json
{
  "agents": { "defaults": { "heartbeat": { "every": "30m", "target": "last" } } }
}
```
- `every`: duration string (`"30m"`, `"2h"`, `"0m"` to disable)
- `target`: `"last"` | `"none"` | `"<channel-id>"`

### Cron
```json
{
  "cron": {
    "enabled": true,
    "maxConcurrentRuns": 2,
    "sessionRetention": "24h",
    "runLog": { "maxBytes": "2mb", "keepLines": 2000 }
  }
}
```

### Webhooks (Hooks)
```json
{
  "hooks": {
    "enabled": true,
    "token": "shared-secret",
    "path": "/hooks",
    "defaultSessionKey": "hook:ingress",
    "mappings": [{ "match": { "path": "gmail" }, "action": "agent", "agentId": "main", "deliver": true }]
  }
}
```
- Use dedicated `hooks.token` — don't reuse gateway token
- Auth is header-only (`Authorization: Bearer` or `x-openclaw-token`)
- `hooks.path` cannot be `/`

### Config Includes ($include)
```json
{
  "gateway": { "port": 18789 },
  "agents": { "$include": "./agents.json5" },
  "broadcast": { "$include": ["./clients/a.json5", "./clients/b.json5"] }
}
```
- Single file: replaces containing object
- Array of files: deep-merged in order (later wins)
- Nested includes: up to 10 levels deep

### Hot Reload
| Mode | Behavior |
|------|----------|
| `"hybrid"` (default) | Hot-applies safe changes, auto-restarts for critical |
| `"hot"` | Hot-applies only, logs warning for restart-needed |
| `"restart"` | Restarts on any change |
| `"off"` | No file watching |

**Hot-applies (no restart):** channels, agent, models, routing, hooks, cron, session, messages, tools, browser, skills, mcp, audio, UI, logging, bindings

**Needs restart:** gateway.* (port, bind, auth, tailscale, TLS, HTTP), discovery, canvasHost, plugins

### Environment Variables
- `.env` from cwd, then `~/.openclaw/.env` (neither overrides existing env)
- `env.vars` in config for inline vars
- `${VAR_NAME}` substitution in config strings (uppercase only)
- SecretRef objects: `source: "env"` | `"file"` | `"exec"`

### Config RPC
- `config.schema.lookup` — inspect one subtree
- `config.get` — current snapshot + hash
- `config.patch` — partial updates (JSON merge patch)
- `config.apply` — full replace
- Rate limited: 3 req/60s per deviceId+clientIp

### Strict Validation
- Unknown keys = gateway refuses to start
- `openclaw doctor` to see issues, `--fix` to repair
- Last-known-good copy kept after successful startup
- Invalid configs saved as `.clobbered.*`, restored from backup

---

## Remote Access
> Source: https://docs.openclaw.ai/gateway/remote

### Core Idea
Gateway WS binds to loopback on port 18789. For remote use, forward via SSH or use tailnet/VPN.

### SSH Tunnel
```bash
ssh -N -L 18789:127.0.0.1:18789 user@host
```
Then `openclaw health`, `openclaw status --deep`, etc. work via `ws://127.0.0.1:18789`.

### CLI Remote Defaults
```json
{
  "gateway": {
    "mode": "remote",
    "remote": {
      "url": "ws://127.0.0.1:18789",
      "token": "your-token"
    }
  }
}
```

### Credential Precedence
**Local mode:** `OPENCLAW_GATEWAY_TOKEN` → `gateway.auth.token` → `gateway.remote.token`
**Remote mode:** `gateway.remote.token` → `OPENCLAW_GATEWAY_TOKEN` → `gateway.auth.token`

Explicit `--token`/`--password` always wins. CLI URL overrides (`--url`) never reuse implicit credentials.

### Security Rules
- **Keep gateway loopback-only** unless you're sure
- Plaintext `ws://` is loopback-only by default
- Non-loopback binds must use gateway auth
- `gateway.remote.tlsFingerprint` pins remote TLS cert for `wss://`
- Tailscale Serve authenticates via identity headers when `gateway.auth.allowTailscale: true`

### Persistent SSH Tunnel (macOS)
Add to `~/.ssh/config`:
```
Host remote-gateway
  HostName <REMOTE_IP>
  User <REMOTE_USER>
  LocalForward 18789 127.0.0.1:18789
  IdentityFile ~/.ssh/id_rsa
```
Create LaunchAgent at `~/Library/LaunchAgents/ai.openclaw.ssh-tunnel.plist` with KeepAlive + RunAtLoad.

---

## Tailscale Integration
> Source: https://docs.openclaw.ai/gateway/tailscale

### Modes
| Mode | Description |
|------|-------------|
| `"serve"` | Tailnet-only via `tailscale serve`. Gateway stays on `127.0.0.1`. |
| `"funnel"` | Public HTTPS via `tailscale funnel`. Requires shared password. |
| `"off"` (default) | No Tailscale automation |

### Recommended: Tailnet-Only (Serve)
```json
{
  "gateway": {
    "bind": "loopback",
    "tailscale": { "mode": "serve" }
  }
}
```

### Direct Tailnet Bind (No Serve)
```json
{
  "gateway": {
    "bind": "tailnet",
    "auth": { "mode": "token", "token": "your-token" }
  }
}
```
**Warning:** `127.0.0.1:18789` will NOT work in this mode.

### Public Internet (Funnel + Password)
```json
{
  "gateway": {
    "bind": "loopback",
    "tailscale": { "mode": "funnel" },
    "auth": { "mode": "password", "password": "replace-me" }
  }
}
```
Funnel refuses to start without password auth.

### Auth with Tailscale Serve
When `tailscale.mode: "serve"` + `gateway.auth.allowTailscale: true`:
- Control UI/WS auth uses Tailscale identity headers (no token needed)
- OpenClaw verifies via `tailscale whois` + `x-forwarded-for` match
- HTTP API endpoints (`/v1/*`, `/tools/invoke`) still use normal HTTP auth
- Set `allowTailscale: false` to require token/password everywhere

### Key Config
- `gateway.tailscale.resetOnExit`: undo serve/funnel config on shutdown
- `gateway.bind`: `"loopback"` | `"tailnet"` | `"lan"` | `"auto"` | `"custom"`
- Funnel requires: Tailscale v1.38.3+, MagicDNS, HTTPS, funnel node attribute
- Funnel only supports ports 443, 8443, 10000

---

## Security
> Source: https://docs.openclaw.ai/gateway/security

### Trust Model
**Personal assistant model:** one trusted operator boundary per gateway. NOT designed for hostile multi-tenant/multi-user.

### Quick Audit
```bash
openclaw security audit
openclaw security audit --deep    # includes live gateway probe
openclaw security audit --fix     # auto-fix common issues
openclaw security audit --json    # machine-readable output
```

### Hardened Baseline (Copy-Paste)
```json
{
  "gateway": {
    "mode": "local",
    "bind": "loopback",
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

### Auth Modes
| Mode | Description |
|------|-------------|
| `"none"` | Private ingress only |
| `"token"` | Shared secret (default when `OPENCLAW_GATEWAY_TOKEN` set) |
| `"password"` | Shared password |
| `"trusted-proxy"` | Identity-aware reverse proxy |

### Credential Storage Map
| Credential | Path |
|-----------|------|
| WhatsApp | `~/.openclaw/credentials/whatsapp/<accountId>/creds.json` |
| Telegram | config/env or `channels.telegram.tokenFile` |
| Discord | config/env or SecretRef |
| Pairing allowlists | `~/.openclaw/credentials/<channel>-allowFrom.json` |
| Model auth | `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` |
| File secrets | `~/.openclaw/secrets.json` |

### Context Visibility
- `"all"` (default) — keep all supplemental context
- `"allowlist"` — filter to allowed senders only
- `"allowlist_quote"` — like allowlist but keeps one quoted reply

### Audit Priority Order
1. Open DMs/groups + tools enabled → lock down first
2. Public network exposure → fix immediately
3. Browser control remote exposure → tailnet-only
4. File permissions → no group/world-readable
5. Plugins → only load trusted ones
6. Model choice → prefer modern instruction-hardened models

---

## Troubleshooting
> Source: https://docs.openclaw.ai/gateway/troubleshooting

### Command Ladder (Run These First)
```bash
openclaw status
openclaw gateway status
openclaw logs --follow
openclaw doctor
openclaw channels status --probe
```

### Common Issues

**Split brain installs:**
- `openclaw --version` shows mismatch with `meta.lastTouchedVersion`
- Fix: update PATH, `openclaw gateway install --force`, restart

**Anthropic 429 long context:**
- Disable `context1m` for that model, or use eligible credential, or configure fallback models

**No replies:**
- Check: pairing pending, mention gating, allowlist mismatches
- `openclaw pairing list --channel <channel>`

**Dashboard won't connect:**
- Check: URL, auth mode/token, secure context
- Common codes: `AUTH_TOKEN_MISSING`, `AUTH_TOKEN_MISMATCH`, `PAIRING_REQUIRED`
- Scope upgrade deadlock: see devices CLI, may need to wipe `~/.openclaw/devices/paired.json`

**Gateway won't start:**
- `gateway.mode=local` must be set
- Non-loopback bind needs auth
- Port conflict: `EADDRINUSE`
- Stale services: `openclaw gateway status --deep`

**Config auto-restored:**
- Invalid config saved as `.clobbered.*`
- Check with `openclaw config validate`
- Fix and restart

### Auth Detail Codes
| Code | Meaning | Fix |
|------|---------|-----|
| `AUTH_TOKEN_MISSING` | No token sent | Set token in client |
| `AUTH_TOKEN_MISMATCH` | Wrong token | Check `gateway.auth.token`, retry |
| `AUTH_DEVICE_TOKEN_MISMATCH` | Stale device token | `openclaw devices rotate` |
| `PAIRING_REQUIRED` | Device needs approval | `openclaw devices list` → `approve` |

### Health Monitoring Config
```json
{
  "gateway": {
    "channelHealthCheckMinutes": 5,
    "channelStaleEventThresholdMinutes": 30,
    "channelMaxRestartsPerHour": 10
  }
}
```
- Set `channelHealthCheckMinutes: 0` to disable globally
- Per-channel: `channels.<provider>.healthMonitor.enabled`
