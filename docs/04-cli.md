# OpenClaw CLI Reference

## Gateway Commands
> Source: https://docs.openclaw.ai/reference/cli/gateway

### Run Gateway
```bash
openclaw gateway              # run local gateway (foreground)
openclaw gateway run          # alias
```
Requires `gateway.mode=local` in config. Use `--allow-unconfigured` for dev/ad-hoc.

### Key Options
| Flag | Description |
|------|-------------|
| `--port <port>` | WebSocket port (default 18789) |
| `--bind <mode>` | `loopback` \| `lan` \| `tailnet` \| `auto` \| `custom` |
| `--auth <mode>` | `token` \| `password` |
| `--token <token>` | Token override |
| `--tailscale <mode>` | `off` \| `serve` \| `funnel` |
| `--force` | Kill existing listener on port |
| `--dev` | Create dev config + workspace if missing |
| `--verbose` | Verbose logs |
| `--compact` | Alias for `--ws-log compact` |

### Query Running Gateway
All use WebSocket RPC. Common flags: `--json`, `--url <url>`, `--token <token>`, `--timeout <ms>`.

```bash
openclaw gateway health               # liveness check
openclaw gateway usage-cost --days 7   # usage/cost summary
openclaw gateway stability             # diagnostic stability recorder
openclaw gateway diagnostics export    # export diagnostics bundle
openclaw gateway status                # status overview
openclaw gateway status --deep         # deep probe
openclaw gateway probe                 # probe channels/services
```

HTTP endpoints: `/healthz` (liveness), `/readyz` (readiness — waits for channels/hooks to settle).

### Service Management
```bash
openclaw gateway install     # install as service (launchd/systemd/schtasks)
openclaw gateway uninstall
openclaw gateway start / stop / restart
```
Install options: `--port`, `--runtime <node|bun>`, `--token`, `--force`.

Legacy alias: `openclaw daemon ...` maps to same commands.

---

## Config Commands
> Source: https://docs.openclaw.ai/reference/cli/config

```bash
openclaw config file                    # print config file path
openclaw config schema                  # JSON schema for openclaw.json
openclaw config get <path>              # read value
openclaw config set <path> <value>      # write value
openclaw config unset <path>            # remove value
openclaw config validate                # validate config
openclaw config --section <section>     # interactive wizard for section
```

### Paths
Dot or bracket notation: `agents.defaults.workspace`, `agents.list[0].id`.

### Values
Parsed as JSON5 when possible. `--strict-json` forces JSON5 parsing. `--merge` for additive map updates. `--replace` for full replacement.

### SecretRef Mode
```bash
openclaw config set channels.discord.token \
  --ref-provider default --ref-source env --ref-id DISCORD_BOT_TOKEN
```

### Guided Sections
`workspace`, `model`, `web`, `gateway`, `daemon`, `channels`, `plugins`, `skills`, `health`.

---

## Agents Commands
> Source: https://docs.openclaw.ai/reference/cli/agents

```bash
openclaw agents list                      # list agents
openclaw agents list --bindings           # with routing rules
openclaw agents add <name>                # add agent
  --workspace <dir> --model <id> --bind <channel[:accountId]>
openclaw agents bindings                  # list bindings
openclaw agents bind --agent <id> --bind <channel[:accountId]>
openclaw agents unbind --agent <id> --bind <channel[:accountId]>
openclaw agents unbind --agent <id> --all
openclaw agents set-identity --agent <id> --avatar <path>
openclaw agents delete <id>
```

### Binding Scope
- Without `accountId`: matches default account only
- `accountId: "*"`: channel-wide fallback (less specific)
- Binding upgrade: adding explicit `accountId` replaces existing channel-only binding
- `main` is reserved, cannot be used as new agent id

---

## Sessions Commands
> Source: https://docs.openclaw.ai/reference/cli/sessions

```bash
openclaw sessions                         # list sessions
openclaw sessions --agent <id>            # one agent
openclaw sessions --all-agents            # all agents
openclaw sessions --active 120            # active in last 120 min
openclaw sessions --verbose --json
```

### Cleanup
```bash
openclaw sessions cleanup --dry-run       # preview
openclaw sessions cleanup --enforce       # apply even in warn mode
openclaw sessions cleanup --all-agents --dry-run
openclaw sessions cleanup --fix-missing   # remove orphans
```
Uses `session.maintenance` settings from config.

---

## Channels Commands
> Source: https://docs.openclaw.ai/reference/cli/channels

```bash
openclaw channels list                    # list channels
openclaw channels status                  # config-only status
openclaw channels status --probe          # live probe
openclaw channels capabilities            # feature/scope probe
openclaw channels resolve --channel slack "#general" "@jane"
openclaw channels logs --channel all
```

### Account Management
```bash
openclaw channels add --channel telegram --token <bot-token>
openclaw channels remove --channel telegram --delete
openclaw channels login --channel whatsapp
openclaw channels logout --channel whatsapp
```

---

## Devices Commands
> Source: https://docs.openclaw.ai/reference/cli/devices

```bash
openclaw devices list                     # pending + paired
openclaw devices approve <requestId>      # approve pairing
openclaw devices approve --latest         # preview latest pending
openclaw devices reject <requestId>
openclaw devices remove <deviceId>
openclaw devices clear --yes              # clear all paired
openclaw devices clear --yes --pending    # clear pending only
openclaw devices rotate --device <id> --role <role> [--scope <scope...>]
openclaw devices revoke --device <id> --role <role>
```

Scope upgrade: if paired device asks for broader access, existing approval stays; new pending request created.

---

## Pairing Commands
> Source: https://docs.openclaw.ai/reference/cli/pairing

```bash
openclaw pairing list <channel>
openclaw pairing approve <channel> <CODE>
```

---

## Tasks Commands
> Source: https://docs.openclaw.ai/reference/cli/tasks

```bash
openclaw tasks list                       # list background tasks
openclaw tasks list --runtime acp         # filter: subagent|acp|cron|cli
openclaw tasks list --status running      # filter: queued|running|succeeded|failed|timed_out|cancelled|lost
openclaw tasks show <lookup>              # by task/run ID or session key
openclaw tasks notify <lookup> <policy>   # done_only|state_changes|silent
openclaw tasks cancel <lookup>
openclaw tasks audit                      # audit task health
openclaw tasks maintenance --apply        # run maintenance
openclaw tasks flow list / show / cancel  # Task Flow state
```

---

## Approvals & Exec Policy
> Source: https://docs.openclaw.ai/reference/cli/approvals

```bash
openclaw approvals get                    # local exec policy
openclaw approvals get --gateway          # gateway exec policy
openclaw approvals get --node <id>        # node exec policy
openclaw exec-policy show                 # effective merge
openclaw exec-policy preset yolo          # YOLO mode
openclaw exec-policy preset cautious      # cautious mode
openclaw exec-policy set --host gateway --security full --ask off
```
Precedence: host approvals file = enforceable source of truth. `tools.exec` policy can narrow/broaden intent, but effective result derived from host rules.

---

## Other Essential Commands
```bash
openclaw onboard                          # interactive first-time setup
openclaw setup --workspace <path>         # seed workspace on new machine
openclaw configure                        # interactive config wizard
openclaw doctor                           # diagnose issues
openclaw doctor --fix                     # auto-fix common problems
openclaw status                           # quick status
openclaw status --deep                    # deep probe
openclaw health                           # gateway health check
openclaw logs --follow                    # tail gateway logs
openclaw update                           # update OpenClaw
openclaw reset                            # reset state
openclaw backup                           # backup state
openclaw uninstall                        # uninstall
openclaw security audit                   # security audit
openclaw security audit --deep --fix      # deep audit + auto-fix
openclaw memory status                    # memory index status
openclaw memory search "query"            # search memory
openclaw memory index --force             # rebuild index
openclaw secrets list                     # list configured secrets
```

---

## Common Patterns
- `--json` flag available on most commands for machine-readable output
- `--url`/`--token`/`--password` for remote gateway targeting
- When `--url` is set, no fallback to config/env credentials — must pass explicitly
- `NO_COLOR=1` or `--no-color` disables ANSI output
