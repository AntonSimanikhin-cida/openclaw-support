# OpenClaw Architecture & Concepts Reference

## Features Overview
> Source: https://docs.openclaw.ai/concepts/features

**Channels:** Discord, Google Chat, iMessage (legacy), IRC, Signal, Slack, Telegram, WebChat, WhatsApp (built-in). Plugins add: BlueBubbles, Feishu, LINE, Matrix, Mattermost, MS Teams, Nextcloud Talk, Nostr, QQ Bot, Synology Chat, Tlon, Twitch, Zalo. Optional: Voice Call, WeChat.

**Agent:** Embedded runtime with tool streaming, multi-agent routing, isolated sessions. Streaming + chunking for long responses.

**Auth/Providers:** 35+ model providers. OAuth subscription auth. Custom/self-hosted support (vLLM, SGLang, Ollama, any OpenAI/Anthropic-compatible endpoint).

**Media:** Images, audio, video, documents in/out. Image/video generation. Voice note transcription. TTS with multiple providers.

**Tools/Automation:** Browser automation, exec, sandboxing. Web search (Brave, DuckDuckGo, Exa, Firecrawl, Gemini, Grok, Kimi, MiniMax, Ollama, Perplexity, SearXNG, Tavily). Cron jobs, heartbeat scheduling. Skills, plugins, workflow pipelines (Lobster).

**Apps/UI:** WebChat, browser Control UI, macOS menu bar app, iOS node (pairing, Canvas, camera, screen recording, location, voice), Android node (pairing, chat, voice, Canvas, camera, device commands).

---

## Multi-Agent Routing
> Source: https://docs.openclaw.ai/concepts/multi-agent

### What is an Agent
A fully scoped "brain" with its own:
- **Workspace** (SOUL.md, AGENTS.md, USER.md, persona rules)
- **State directory** (`agentDir`): `~/.openclaw/agents/<agentId>/agent` — auth profiles, model registry, per-agent config
- **Session store**: `~/.openclaw/agents/<agentId>/sessions`

Auth profiles are per-agent at `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`. **Never reuse agentDir across agents** (causes auth/session collisions).

### Key Paths
| Path | Purpose |
|------|---------|
| `~/.openclaw/openclaw.json` | Main config (or `OPENCLAW_CONFIG_PATH`) |
| `~/.openclaw` | State dir (or `OPENCLAW_STATE_DIR`) |
| `~/.openclaw/workspace` | Default workspace (or `workspace-<agentId>`) |
| `~/.openclaw/agents/<agentId>/agent` | Agent state dir |
| `~/.openclaw/agents/<agentId>/sessions` | Session store |

### Single-Agent Mode (Default)
- `agentId` defaults to `main`
- Sessions keyed as `agent:main:<mainKey>`
- Workspace: `~/.openclaw/workspace` (or `workspace-<profile>` when `OPENCLAW_PROFILE` is set)

### Adding Agents
```
openclaw agents add coding
openclaw agents add social
openclaw agents list --bindings
```

### Routing Rules (Most-Specific Wins)
1. **peer match** — exact DM/group/channel id
2. **parentPeer** — thread inheritance
3. **guildId + roles** — Discord role routing
4. **guildId** — Discord
5. **teamId** — Slack
6. **accountId match** — per-account fallback
7. **channel-level** — `accountId: "*"`
8. **default agent** — `agents.list[].default`, else first list entry, else `main`

Tie-breaking: first in config order wins. Multiple match fields = AND semantics. Binding without `accountId` = default account only. Use `accountId: "*"` for channel-wide fallback.

### DM Split (One WhatsApp Number, Multiple Agents)
Match on sender E.164 with `peer.kind: "direct"`. Replies come from same number.
```json
{
  "bindings": [
    { "agentId": "alex", "match": { "channel": "whatsapp", "peer": { "kind": "direct", "id": "+15551230001" } } },
    { "agentId": "mia", "match": { "channel": "whatsapp", "peer": { "kind": "direct", "id": "+15551230002" } } }
  ]
}
```

### Per-Agent Sandbox & Tools
Each agent can have own sandbox mode and tool restrictions:
- `sandbox.mode`: `"off"` | `"all"`
- `sandbox.scope`: `"agent"` | `"shared"`
- `tools.allow` / `tools.deny`: whitelist/blacklist tools per agent
- `tools.elevated` is global, NOT per-agent

### Cross-Agent Memory Search
Add `agents.list[].memorySearch.qmd.extraCollections` to let one agent search another's QMD transcripts.

### Multiple Accounts
Channels supporting multi-account: whatsapp, telegram, discord, slack, signal, imessage, irc, line, googlechat, mattermost, matrix, nextcloud-talk, bluebubbles, zalo, nostr, feishu.

Set `channels.<channel>.defaultAccount` for default when `accountId` omitted.

---

## Agent Workspace
> Source: https://docs.openclaw.ai/concepts/agent-workspace

The workspace is the agent's home directory and default cwd. **Not a hard sandbox** — absolute paths can reach host unless sandboxing enabled.

### Default Location
- `~/.openclaw/workspace` (default)
- `~/.openclaw/workspace-<profile>` when `OPENCLAW_PROFILE` is set
- Override: `agents.defaults.workspace` in config

### Workspace Files
| File | Purpose | Loaded |
|------|---------|--------|
| `AGENTS.md` | Operating instructions, rules, priorities | Every session |
| `SOUL.md` | Persona, tone, boundaries | Every session |
| `USER.md` | Who the user is | Every session |
| `IDENTITY.md` | Agent name, vibe, emoji | Bootstrap |
| `TOOLS.md` | Local tool conventions (guidance only) | Every session |
| `HEARTBEAT.md` | Heartbeat checklist (keep short) | Heartbeat runs |
| `BOOT.md` | Startup checklist on gateway restart | On restart |
| `BOOTSTRAP.md` | One-time first-run ritual | First run only |
| `memory/YYYY-MM-DD.md` | Daily memory log | Today + yesterday |
| `MEMORY.md` | Curated long-term memory | DM sessions only |
| `skills/` | Workspace-specific skills (highest precedence) | Always |
| `canvas/` | Canvas UI files for node displays | When needed |

### Config Keys
- `agents.defaults.skipBootstrap: true` — disable bootstrap file creation
- `agents.defaults.bootstrapMaxChars`: per-file limit (default: 12000)
- `agents.defaults.bootstrapTotalMaxChars`: total limit (default: 60000)

### What's NOT in Workspace
These live under `~/.openclaw/` — do NOT commit:
- `openclaw.json` (config)
- `agents/<agentId>/agent/auth-profiles.json` (auth)
- `credentials/` (channel/provider state)
- `agents/<agentId>/sessions/` (transcripts)
- `skills/` (managed skills)

### Git Backup
Recommended: private git repo for workspace. Run `openclaw setup --workspace <path>` on new machine to seed missing files.

---

## Agent Loop
> Source: https://docs.openclaw.ai/concepts/agent-loop

The full run: intake -> context assembly -> model inference -> tool execution -> streaming replies -> persistence.

### Flow
1. `agent` RPC validates params, resolves session, returns `{ runId, acceptedAt }`
2. `agentCommand` runs: resolves model, loads skills, calls `runEmbeddedPiAgent`
3. `runEmbeddedPiAgent`: serializes via per-session + global queues, resolves model + auth, subscribes to events, enforces timeout
4. Events streamed: `lifecycle`, `assistant`, `tool`

### Queueing
- Runs serialized per session key (prevents races)
- Session write lock (process-aware, file-based)
- Queue modes: collect/steer/followup

### Hook Points
**Internal hooks (Gateway):**
- `agent:bootstrap` — modify bootstrap context before system prompt finalized

**Plugin hooks:**
- `before_model_resolve` — override provider/model before resolution
- `before_prompt_build` — inject context, system prompt additions
- `before_agent_reply` — claim turn, return synthetic reply
- `agent_end` — inspect final messages
- `before_compaction` / `after_compaction`
- `before_tool_call` / `after_tool_call` — intercept tool params/results
- `before_install` — block skill/plugin installs
- `message_received` / `message_sending` / `message_sent`
- `session_start` / `session_end`
- `gateway_start` / `gateway_stop`

### Timeouts
| Timeout | Default | Config |
|---------|---------|--------|
| `agent.wait` | 30s | `timeoutMs` param |
| Agent runtime | 172800s (48h) | `agents.defaults.timeoutSeconds` |
| Model idle | 120s cap | `models.providers.<id>.timeoutSeconds` |
| Provider HTTP | per-provider | `models.providers.<id>.timeoutSeconds` |

### Reply Suppression
- `NO_REPLY` / `no_reply` token filtered from outgoing payloads
- Messaging tool duplicates removed
- Fallback error reply if no renderable payloads remain

---

## Memory
> Source: https://docs.openclaw.ai/concepts/memory

Memory is plain Markdown files in workspace. No hidden state.

### Memory Files
- `MEMORY.md` — long-term durable facts. Loaded every DM session.
- `memory/YYYY-MM-DD.md` — daily notes. Today + yesterday loaded automatically.
- `DREAMS.md` (optional) — dreaming sweep summaries for human review.

### Memory Tools
- `memory_search` — semantic search (hybrid: vector + keyword)
- `memory_get` — read specific file/line range

### Memory Backends
| Backend | Description |
|---------|-------------|
| **Builtin** (default) | SQLite-based, keyword + vector + hybrid search |
| **QMD** | Local-first sidecar, reranking, query expansion, external dirs |
| **Honcho** | AI-native cross-session, user modeling, multi-agent |
| **LanceDB** | LanceDB-backed, OpenAI-compatible embeddings, Ollama support |

### Auto-Detection
Embedding provider auto-detected from API keys: OpenAI, Gemini, Voyage, Mistral.

### Automatic Memory Flush
Before compaction, a silent turn reminds agent to save important context. On by default. Prevents context loss during compaction.

### Dreaming (Optional)
Background consolidation: short-term -> long-term (`MEMORY.md`).
- Opt-in (disabled by default)
- Auto-managed cron job when enabled
- Must pass score, recall frequency, query diversity gates
- Summaries written to `DREAMS.md` for review

### CLI
```
openclaw memory status        # Check index status
openclaw memory search "q"    # Search from CLI
openclaw memory index --force  # Rebuild index
openclaw memory rem-backfill --path ./memory --stage-short-term  # Backfill
openclaw memory rem-backfill --rollback  # Undo backfill
```

---

## Context Engine
> Source: https://docs.openclaw.ai/concepts/context-engine

Controls how model context is built: which messages to include, how to summarize, cross-session recall.

### Default: Legacy Engine
- Ingest: no-op (session manager handles persistence)
- Assemble: pass-through (existing sanitize -> validate -> limit pipeline)
- Compact: built-in summarization (summary of older msgs + recent msgs intact)
- After turn: no-op

### Lifecycle Points
1. **Ingest** — new message added to session
2. **Assemble** — before each model run, return ordered messages within token budget
3. **Compact** — context window full or `/compact` command
4. **After turn** — post-run cleanup, background compaction

### Plugin Engine Config
```json
{
  "plugins": {
    "slots": {
      "contextEngine": "my-engine"
    },
    "entries": {
      "my-engine": { "enabled": true }
    }
  }
}
```

### ownsCompaction
- `true`: Engine owns all compaction. Pi's auto-compaction disabled. Engine handles `/compact`, overflow, proactive compaction.
- `false`/unset: Pi's auto-compaction may still run. Engine's `compact()` called for `/compact` and overflow.

### Gotchas
- Only one engine active at runtime (exclusive slot)
- Engine errors = runs fail (no automatic fallback to legacy)
- Switching engines: existing sessions keep history, new engine takes over future runs
- Uninstalling active engine resets slot to `"legacy"` automatically
