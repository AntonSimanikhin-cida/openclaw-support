# OpenClaw Documentation Reference — Index

Compressed local reference for OpenClaw (self-hosted AI agent runtime).
Source: https://docs.openclaw.ai/

Last updated: 2026-04-28

---

## Reference Files

| # | File | Topics | Key Source URLs |
|---|------|--------|-----------------|
| 01 | [01-architecture.md](./01-architecture.md) | Features, Multi-Agent Routing, Agent Workspace, Agent Loop, Memory, Context Engine | [features](https://docs.openclaw.ai/concepts/features), [multi-agent](https://docs.openclaw.ai/concepts/multi-agent), [workspace](https://docs.openclaw.ai/concepts/agent-workspace), [agent-loop](https://docs.openclaw.ai/concepts/agent-loop), [memory](https://docs.openclaw.ai/concepts/memory), [context-engine](https://docs.openclaw.ai/concepts/context-engine) |
| 02 | [02-gateway.md](./02-gateway.md) | Configuration, Remote Access, Tailscale, Security, Troubleshooting | [configuration](https://docs.openclaw.ai/gateway/configuration), [remote](https://docs.openclaw.ai/gateway/remote), [tailscale](https://docs.openclaw.ai/gateway/tailscale), [security](https://docs.openclaw.ai/gateway/security), [troubleshooting](https://docs.openclaw.ai/gateway/troubleshooting) |
| 03 | [03-channels.md](./03-channels.md) | All Channels, Pairing, Routing, Telegram, WhatsApp, Discord, Slack, Signal, Matrix, iMessage | [channels](https://docs.openclaw.ai/channels/chat-channels), [pairing](https://docs.openclaw.ai/channels/pairing), [routing](https://docs.openclaw.ai/channels/channel-routing), [telegram](https://docs.openclaw.ai/channels/telegram), [whatsapp](https://docs.openclaw.ai/channels/whatsapp), [discord](https://docs.openclaw.ai/channels/discord), [slack](https://docs.openclaw.ai/channels/slack), [signal](https://docs.openclaw.ai/channels/signal), [matrix](https://docs.openclaw.ai/channels/matrix) |
| 04 | [04-cli.md](./04-cli.md) | CLI Commands: gateway, config, agents, sessions, channels, devices, pairing, tasks, approvals | [cli](https://docs.openclaw.ai/reference/cli) |
| 05 | [05-tools-automation.md](./05-tools-automation.md) | Browser, Exec, Image Gen, Plugins, Skills, Cron, Hooks, Background Tasks, Standing Orders | [tools](https://docs.openclaw.ai/tools/tools-and-plugins), [browser](https://docs.openclaw.ai/tools/browser), [exec-approvals](https://docs.openclaw.ai/tools/exec-approvals), [plugins](https://docs.openclaw.ai/tools/plugin), [skills](https://docs.openclaw.ai/tools/skills) |
| 06 | [06-security-install.md](./06-security-install.md) | Installation (Node/Docker), Service Management, Security Model, Auth, Env Vars, Updating | [install](https://docs.openclaw.ai/install), [docker](https://docs.openclaw.ai/install/docker), [node](https://docs.openclaw.ai/install/node), [security](https://docs.openclaw.ai/gateway/security) |
| 07 | [07-providers-models.md](./07-providers-models.md) | Anthropic, OpenAI, Google, Ollama, OpenRouter, Model Failover, 65+ Providers | [anthropic](https://docs.openclaw.ai/models/anthropic), [openai](https://docs.openclaw.ai/models/openai), [google](https://docs.openclaw.ai/models/google), [ollama](https://docs.openclaw.ai/models/ollama), [openrouter](https://docs.openclaw.ai/models/openrouter) |

---

## Quick Lookup

### Common Tasks
| Task | Where to Look |
|------|---------------|
| First-time setup | 06 → Installation |
| Add a channel | 03 → specific channel section |
| Configure model/provider | 07 → specific provider |
| Lock down security | 02 → Security, 06 → Hardened Baseline |
| Add an agent | 01 → Multi-Agent Routing, 04 → Agents Commands |
| Set up cron/automation | 05 → Cron / Scheduled Tasks |
| Browser automation | 05 → Browser Automation |
| Troubleshoot issues | 02 → Troubleshooting, 04 → CLI (doctor, status) |
| Remote access | 02 → Remote Access, Tailscale |
| Device pairing issues | 03 → Pairing, 04 → Devices Commands |

### Key Paths
| Path | Purpose |
|------|---------|
| `~/.openclaw/openclaw.json` | Main config |
| `~/.openclaw/workspace` | Default agent workspace |
| `~/.openclaw/agents/<id>/` | Per-agent state + sessions |
| `~/.openclaw/credentials/` | Channel auth + pairing state |
| `~/.openclaw/devices/` | Device pairing state |
| `~/.openclaw/exec-approvals.json` | Exec approval policy |

### Essential CLI
```bash
openclaw status --deep          # full status check
openclaw doctor --fix           # diagnose + auto-fix
openclaw logs --follow          # tail logs
openclaw security audit --deep  # security scan
openclaw channels status --probe # channel health
```

---

## Notes
- 5 URLs returned error pages during scrape and have no local content: `tools/web-search`, `concepts/model-fallback`, `concepts/model-routing`, `concepts/sessions`, `cli/tools`. These pages likely don't exist at those paths or have been moved/renamed. The topics they'd cover (web search tools, model fallback/routing, sessions, CLI tools) are partially covered in other reference files.
- Coverage: 52 out of 57 scraped pages had usable content (~91%).
- This reference is compressed for context efficiency. For full details, use the source URLs linked in each section.
