# OpenClaw Tools & Automation Reference

## Tool Profiles
> Source: https://docs.openclaw.ai/tools/tools-and-plugins

### Built-in Tool Profiles
| Profile | Includes |
|---------|----------|
| `"messaging"` | Core messaging tools only |
| `"coding"` | Messaging + `web_search` + `web_fetch` (no `browser`) |
| `"full"` | All available tools |

### Tool Control
```json
{
  "tools": {
    "profile": "coding",
    "allow": ["tool_a"],
    "deny": ["group:automation", "group:runtime"],
    "alsoAllow": ["browser"],
    "fs": { "workspaceOnly": true },
    "exec": { "security": "deny", "ask": "always" },
    "elevated": { "enabled": false }
  }
}
```
Per-agent: `agents.list[].tools.allow` / `tools.deny`.

---

## Browser Automation
> Source: https://docs.openclaw.ai/tools/browser

OpenClaw runs a dedicated Chrome/Brave/Edge/Chromium profile (isolated from your personal browser). Managed via local control service inside Gateway (loopback only).

### Quick Start
```bash
openclaw browser --browser-profile openclaw doctor
openclaw browser --browser-profile openclaw start
openclaw browser --browser-profile openclaw open https://example.com
openclaw browser --browser-profile openclaw snapshot
```

### Enable in Config
```json
{
  "browser": { "enabled": true },
  "tools": { "profile": "coding", "alsoAllow": ["browser"] }
}
```

### Profiles
- `openclaw` — isolated agent-only browser (orange accent)
- `user` — attaches to your real Chrome session via Chrome MCP
- Custom profiles: `work`, `remote`, etc.

### Plugin Control
Disable bundled browser plugin to replace:
```json
{ "plugins": { "entries": { "browser": { "enabled": false } } } }
```

### Remote Browser Options
- **Node browser proxy** — zero-config default (node on browser machine)
- **Browserless** — hosted remote CDP
- **Browserbase** — cloud browser service
- **Direct WebSocket CDP** — custom endpoint

### Security
Browser changes require Gateway restart. SSRF policy blocks private/internal endpoints by default.

---

## Code Execution
> Source: https://docs.openclaw.ai/tools/code-execution

### `code_execution` (Remote Python)
Sandboxed remote Python on xAI's Responses API. NOT local exec.
- Use for: calculations, tabulation, statistics, chart analysis
- Requires: `XAI_API_KEY` or `plugins.entries.xai.config.webSearch.apiKey`

### `exec` (Local Shell)
Runs commands on gateway host or paired node.
- `tools.exec.security`: `"deny"` | `"allowlist"` | `"full"`
- `tools.exec.ask`: `"off"` | `"on-miss"` | `"always"`
- `tools.exec.host`: `"auto"` | `"sandbox"` | `"gateway"` | `"node"`

---

## Exec Approvals
> Source: https://docs.openclaw.ai/tools/exec-approvals

Safety interlock: commands allowed only when policy + allowlist + user approval all agree.

### Effective Policy
```bash
openclaw approvals get              # local
openclaw approvals get --gateway    # gateway host
openclaw approvals get --node <id>  # node host
openclaw exec-policy show           # merged view
```

### Settings
File: `~/.openclaw/exec-approvals.json`

### Policy Knobs
| Setting | Values | Description |
|---------|--------|-------------|
| `security` | `deny` \| `allowlist` \| `full` | What can run |
| `ask` | `off` \| `on-miss` \| `always` | When to prompt |
| `askFallback` | `deny` \| `full` | What to do if no UI available |
| `autoAllowSkills` | bool | Auto-allow skill CLIs |

### YOLO Mode
Open both layers:
```json
{ "tools": { "exec": { "security": "full", "ask": "off" } } }
```
Plus set local approvals: `openclaw exec-policy preset yolo`

### Approval Flow
- Gateway-authenticated callers = trusted operators
- Paired nodes extend operator capability to node host
- macOS: node service forwards `system.run` to macOS app over local IPC

---

## Image Generation
> Source: https://docs.openclaw.ai/tools/image-generation

`image_generate` tool — auto-enabled when a provider is available.

### Config
```json
{
  "agents": { "defaults": {
    "imageGenerationModel": {
      "primary": "openai/gpt-image-2",
      "timeoutMs": 180000,
      "fallbacks": ["google/gemini-3.1-flash-image-preview"]
    }
  }}
}
```

### Providers
| Provider | Default Model | Edit Support | Auth |
|----------|---------------|-------------|------|
| OpenAI | `gpt-image-2` | Yes (4 img) | `OPENAI_API_KEY` or Codex OAuth |
| Google | `gemini-3.1-flash-image-preview` | Yes | `GEMINI_API_KEY` |
| DeepInfra | `FLUX-1-schnell` | Yes (1 img) | `DEEPINFRA_API_KEY` |
| fal | `flux/dev` | Yes | `FAL_KEY` |
| OpenRouter | `gemini-3.1-flash-image-preview` | Yes (5 img) | `OPENROUTER_API_KEY` |
| xAI | `grok-imagine-image` | Yes (5 img) | `XAI_API_KEY` |
| MiniMax | `image-01` | Subject ref | `MINIMAX_API_KEY` |
| ComfyUI | workflow | Yes | `COMFY_API_KEY` |

---

## Plugins
> Source: https://docs.openclaw.ai/tools/plugin

### Install
```bash
openclaw plugins list                          # what's loaded
openclaw plugins install @openclaw/voice-call  # from npm
openclaw plugins install ./my-plugin           # local path
openclaw gateway restart                       # required after install
```

### Plugin Types
- **Native:** `openclaw.plugin.json` + runtime module (in-process)
- **Bundle:** Codex/Claude/Cursor-compatible layout, mapped to OpenClaw features

### Configuration
```json
{ "plugins": { "entries": { "<id>": { "enabled": true, "config": { ... } } } } }
```

### Official Installable Plugins (npm)
Matrix, Microsoft Teams, Nostr, Voice Call, Zalo, Zalo Personal

### Core Plugins (shipped)
Model providers: `anthropic`, `google`, `openai`, `openrouter`, `mistral`, `together`, many more.
Channels: `whatsapp`, `telegram`, `discord`, `slack`, `signal`, etc.
Tools: `browser`, `brave-search`, `tavily`, etc.

### Plugin Slots
Exclusive categories — only one plugin per slot at runtime (e.g., `contextEngine`).

---

## Cron / Scheduled Tasks
> Source: https://docs.openclaw.ai/tools/scheduled-tasks

### Config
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

### CLI
```bash
openclaw cron list
openclaw cron add "0 9 * * *" "Good morning check"
openclaw cron enable/disable <id>
openclaw cron delete <id>
openclaw cron run <id>       # trigger now
openclaw cron logs <id>
```

---

## Background Tasks
> Source: https://docs.openclaw.ai/tools/background-tasks

Durable background work: sub-agents, ACP sessions, cron runs.

### CLI
```bash
openclaw tasks list
openclaw tasks show <id>
openclaw tasks cancel <id>
openclaw tasks audit
openclaw tasks maintenance --apply
```

### Task Flow
Chained multi-step workflows with dependencies.

---

## Skills
> Source: https://docs.openclaw.ai/tools/skills

Reusable prompt templates that teach agents specific workflows.

### Locations (Precedence)
1. `workspace/skills/` (highest — workspace-specific)
2. `~/.openclaw/skills/` (managed skills)
3. Plugin-bundled skills (loaded on demand)
4. ClawHub community skills

### Install
```bash
openclaw skills install <name>
openclaw skills list
```

### Config
```json
{
  "agents": { "defaults": { "skills": { "allow": ["*"], "deny": [] } } }
}
```
Per-agent: `agents.list[].skills`.

---

## Hooks (Webhooks)
> Source: https://docs.openclaw.ai/tools/hooks

Inbound webhooks that trigger agent runs.

### Config
```json
{
  "hooks": {
    "enabled": true,
    "token": "shared-secret",
    "path": "/hooks",
    "defaultSessionKey": "hook:ingress",
    "mappings": [{
      "match": { "path": "gmail" },
      "action": "agent",
      "agentId": "main",
      "deliver": true
    }]
  }
}
```
- Use dedicated `hooks.token` — don't reuse gateway token
- Auth: `Authorization: Bearer` or `x-openclaw-token` header
- `hooks.path` cannot be `/`

---

## Standing Orders
> Source: https://docs.openclaw.ai/tools/standing-orders

Persistent instructions that apply to specific triggers/conditions without needing cron schedules.

---

## Elevated Mode
> Source: https://docs.openclaw.ai/tools/elevated-mode

Grants agent expanded capabilities for the current session.
- `/elevated on` — enable, `/elevated off` — disable
- `tools.elevated.enabled: false` — disable globally
- When `elevated: "full"`, exec approvals are skipped

---

## Other Tools
| Tool | Purpose |
|------|---------|
| `web_search` | Search via Brave, DuckDuckGo, Exa, Tavily, etc. |
| `web_fetch` | Fetch web page content |
| `memory_search` / `memory_get` | Search/read agent memory |
| `apply_patch` | Apply diffs to files |
| `image_generate` | Generate/edit images |
| `tts` | Text to speech |
| `music_generate` | Generate music |
| `video_generate` | Generate video |
| `pdf` | Read/process PDFs |
| `llm_task` | Delegate subtask to another LLM |
| `btw` | Side question without changing session context |
| `agent_send` | Send message to another agent |
