# OpenClaw Channels Reference

## Channel Overview
> Source: https://docs.openclaw.ai/channels/chat-channels

**Built-in:** Discord, Google Chat, iMessage (legacy), IRC, Signal, Slack, Telegram, WebChat, WhatsApp.
**Bundled plugins:** BlueBubbles, Feishu, LINE, Matrix, Mattermost, MS Teams, Nextcloud Talk, Nostr, QQ Bot, Synology Chat, Tlon, Twitch, Zalo.
**External plugins:** Voice Call (Plivo/Twilio), WeChat.

Channels run simultaneously. Routing is deterministic — replies go back to the originating channel. Fastest setup: Telegram (just a bot token). WhatsApp requires QR pairing and stores more state.

---

## Pairing
> Source: https://docs.openclaw.ai/channels/pairing

Two types:
1. **DM pairing** — who can talk to the bot
2. **Node device pairing** — which devices/nodes can join the gateway

### DM Pairing
When `dmPolicy: "pairing"`, unknown senders get an 8-char code (uppercase, no ambiguous chars). Expires 1 hour. Max 3 pending per channel.

```bash
openclaw pairing list <channel>
openclaw pairing approve <channel> <CODE>
```

Supported: `bluebubbles`, `discord`, `feishu`, `googlechat`, `imessage`, `irc`, `line`, `matrix`, `mattermost`, `msteams`, `nextcloud-talk`, `nostr`, `signal`, `slack`, `telegram`, `whatsapp`, `zalo`, `zalouser`.

**State:** `~/.openclaw/credentials/<channel>-pairing.json` (pending), `<channel>-allowFrom.json` (approved). Non-default accounts: `<channel>-<accountId>-allowFrom.json`.

**DM pairing ≠ group access.** Approving DM pairing does NOT grant group command access.

### Node Device Pairing
```bash
openclaw devices list
openclaw devices approve <requestId>
openclaw devices reject <requestId>
```

**Pair via Telegram** (recommended for iOS): message `/pair` to bot → get setup code → paste in iOS app → `/pair pending` → approve.

**Auto-approve CIDRs** (nodes only):
```json
{ "gateway": { "nodes": { "pairing": { "autoApproveCidrs": ["192.168.1.0/24"] } } } }
```
Only fresh `role: node` with no scopes. Operators/browsers still manual.

**State:** `~/.openclaw/devices/pending.json`, `paired.json`.

---

## Channel Routing
> Source: https://docs.openclaw.ai/channels/channel-routing

Routing is deterministic. Model does not choose a channel.

### Session Keys
- DMs: `agent:<agentId>:<mainKey>` (default `agent:main:main`)
- Groups: `agent:<agentId>:<channel>:group:<id>`
- Channels/rooms: `agent:<agentId>:<channel>:channel:<id>`
- Threads: append `:thread:<threadId>` (Slack/Discord) or `:topic:<topicId>` (Telegram)

### Agent Selection (most-specific wins)
1. Exact peer match (bindings with `peer.kind` + `peer.id`)
2. Parent peer (thread inheritance)
3. Guild + roles (Discord)
4. Guild (Discord)
5. Team (Slack)
6. Account match (`accountId`)
7. Channel match (`accountId: "*"`)
8. Default agent

### Broadcast Groups
Run multiple agents for same peer:
```json
{ "broadcast": { "strategy": "parallel", "120363403215116621@g.us": ["alfred", "baerbel"] } }
```

---

## Telegram
> Source: https://docs.openclaw.ai/channels/telegram

Production-ready via grammY. Long polling default, webhook optional.

### Quick Setup
1. BotFather → `/newbot` → save token
2. Config:
```json
{
  "channels": { "telegram": {
    "enabled": true, "botToken": "123:abc",
    "dmPolicy": "pairing",
    "groups": { "*": { "requireMention": true } }
  }}
}
```
Env fallback: `TELEGRAM_BOT_TOKEN=...`
3. `openclaw gateway` → `openclaw pairing approve telegram <CODE>`

### Telegram-Side Settings
- **Privacy mode:** bots default to Privacy Mode (limited group visibility). Disable via `/setprivacy` OR make bot admin. Remove+re-add bot after toggling.
- `/setjoingroups` — allow/deny group adds
- Admin bots receive all group messages

### Access Control
- **DM:** `dmPolicy` = `pairing` | `allowlist` | `open` | `disabled`
- **`allowFrom`:** numeric Telegram user IDs only. `telegram:` / `tg:` prefixes accepted.
- **Groups:** `channels.telegram.groups` (allowlist of group chat IDs, negative numbers). `groupPolicy` = `open` | `allowlist` (default) | `disabled`
- **`groupAllowFrom`:** user IDs for group sender filtering. Falls back to `allowFrom` if unset. Do NOT put group chat IDs here.
- **Security (2026.2.25+):** group sender auth does NOT inherit DM pairing approvals
- **Mentions:** require `@botusername` or configured `mentionPatterns`

### Finding IDs
- DM bot → `openclaw logs --follow` → read `from.id` (user) or `chat.id` (group)
- Or `curl "https://api.telegram.org/bot<token>/getUpdates"`

---

## WhatsApp
> Source: https://docs.openclaw.ai/channels/whatsapp

Production-ready via Baileys (WhatsApp Web). Gateway owns linked session.

### Install
On-demand via `openclaw onboard`, `openclaw channels add --channel whatsapp`, or `openclaw channels login --channel whatsapp`. Manual: `openclaw plugins install @openclaw/whatsapp`.

### Quick Setup
1. Config access policy:
```json
{
  "channels": { "whatsapp": {
    "dmPolicy": "pairing",
    "allowFrom": ["+15551234567"],
    "groupPolicy": "allowlist",
    "groupAllowFrom": ["+15551234567"]
  }}
}
```
2. `openclaw channels login --channel whatsapp` (QR pairing)
3. `openclaw gateway`
4. `openclaw pairing approve whatsapp <CODE>`

### Deployment Patterns
- **Dedicated number (recommended):** cleaner allowlists, no self-chat confusion
- **Personal number:** set `selfChatMode: true`, `allowFrom` includes your number

### Runtime
- Gateway owns WhatsApp socket + reconnect loop
- Status/broadcast chats ignored (`@status`, `@broadcast`)
- DMs use `session.dmScope` (default `main`); groups isolated
- Proxy: honors `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY`

### Privacy
Plugin hooks for WhatsApp are OFF by default (personal content). Opt-in:
```json
{ "channels": { "whatsapp": { "pluginHooks": { "messageReceived": true } } } }
```

---

## Discord
> Source: https://docs.openclaw.ai/channels/discord

Full DMs + guild channels via official Discord gateway.

### Quick Setup
1. Discord Developer Portal → New Application → Bot → set username
2. Enable **Message Content Intent** (required), **Server Members Intent** (recommended)
3. Copy bot token → `export DISCORD_BOT_TOKEN="..."`
4. OAuth2 URL Generator → `bot` + `applications.commands` → permissions: View Channels, Send Messages, Read Message History, Embed Links, Attach Files
5. Config:
```json
{
  "channels": { "discord": {
    "enabled": true,
    "token": { "source": "env", "provider": "default", "id": "DISCORD_BOT_TOKEN" }
  }}
}
```
6. DM bot → `openclaw pairing approve discord <CODE>`

### Guild Workspace Setup
```json
{
  "channels": { "discord": {
    "groupPolicy": "allowlist",
    "guilds": { "SERVER_ID": { "requireMention": false, "users": ["USER_ID"] } }
  }}
}
```

### Runtime
- Guild channels = isolated sessions (`agent:<agentId>:discord:channel:<channelId>`)
- Group DMs ignored by default (`dm.groupEnabled=false`)
- Slash commands run in isolated command sessions
- Forum channels supported via thread creation

### Role-Based Agent Routing
Route different Discord roles to different agents via `guildId` + `roles` in bindings.

---

## Slack
> Source: https://docs.openclaw.ai/channels/slack

Production-ready. Socket Mode (default) or HTTP Request URLs.

### Quick Setup (Socket Mode)
1. Create Slack app from manifest
2. Generate App-Level Token (`xapp-...`) with `connections:write`
3. Install app → copy Bot Token (`xoxb-...`)
4. Config:
```json
{
  "channels": { "slack": {
    "enabled": true, "mode": "socket",
    "appToken": "xapp-...", "botToken": "xoxb-..."
  }}
}
```
Env: `SLACK_APP_TOKEN`, `SLACK_BOT_TOKEN`

### HTTP Mode
```json
{
  "channels": { "slack": {
    "enabled": true, "mode": "http",
    "botToken": "xoxb-...", "signingSecret": "...",
    "webhookPath": "/slack/events"
  }}
}
```
Each multi-account HTTP needs unique `webhookPath`.

### Key Scopes (Manifest)
Bot scopes: `app_mentions:read`, `assistant:write`, `channels:history`, `channels:read`, `chat:write`, `commands`, `files:read`, `files:write`, `groups:history`, `groups:read`, `im:history`, `im:read`, `im:write`, `mpim:history`, `mpim:read`, `mpim:write`, `reactions:read`, `reactions:write`, `users:read`

Optional: `chat:write.customize` (agent identity on messages)

### Behavior
- Multi-person DMs route as group chats (group policy applies)
- Thread sessions: `:thread:<threadId>` appended to session key
- Slack team routing via `teamId` in bindings

---

## Signal
> Source: https://docs.openclaw.ai/channels/signal

External CLI integration via `signal-cli` (HTTP JSON-RPC + SSE).

### Prerequisites
- `signal-cli` installed (JVM or native build)
- Phone number for SMS verification
- Browser for captcha (`signalcaptchas.org`)

### Quick Setup
```json
{
  "channels": { "signal": {
    "enabled": true, "account": "+15551234567",
    "cliPath": "signal-cli", "dmPolicy": "pairing",
    "allowFrom": ["+15557654321"]
  }}
}
```

### Setup Paths
- **Path A (QR link):** `signal-cli link -n "OpenClaw"` → scan with Signal
- **Path B (SMS register):** `signal-cli -a +<NUMBER> register` → captcha → verify

### Key Notes
- Use a **separate number** for bot (personal number = own messages ignored)
- DMs share agent main session; groups isolated
- `allowFrom`: phone numbers or `uuid:<id>`

---

## Matrix
> Source: https://docs.openclaw.ai/channels/matrix

Bundled plugin using `matrix-js-sdk`. Supports DMs, rooms, threads, media, reactions, E2EE.

### Setup
```json
{
  "channels": { "matrix": {
    "enabled": true,
    "homeserver": "https://matrix.example.org",
    "accessToken": "syt_xxx",
    "dm": { "policy": "pairing" }
  }}
}
```
Or password-based: `userId` + `password` (token cached after first login).

### Auto-Join
- Default: `off` (bot won't join new rooms)
- `"allowlist"` + `autoJoinAllowlist` for selective
- `"always"` for all invites

### E2EE
Enable encryption → `openclaw matrix encryption setup`. Supports cross-signing, room-key backup, device verification.

### Credentials
`~/.openclaw/credentials/matrix/credentials.json` (default account), `credentials-<accountId>.json` (named accounts).

---

## iMessage (Legacy)
> Source: https://docs.openclaw.ai/channels/imessage

**Deprecated — use BlueBubbles for new setups.** Legacy external CLI via `imsg rpc` (JSON-RPC on stdio).

### Setup
```json
{
  "channels": { "imessage": {
    "enabled": true,
    "cliPath": "/usr/local/bin/imsg",
    "dbPath": "/Users/user/Library/Messages/chat.db"
  }}
}
```

### Requirements (macOS)
- Messages signed in on Mac
- Full Disk Access for OpenClaw/`imsg` process
- Automation permission for Messages.app

---

## Common DM Policies (All Channels)
| Policy | Behavior |
|--------|----------|
| `"pairing"` (default) | Unknown senders get one-time code |
| `"allowlist"` | Only senders in `allowFrom` |
| `"open"` | Allow all (requires `allowFrom: ["*"]`) |
| `"disabled"` | Ignore all DMs |

## Common Group Policies
| Policy | Behavior |
|--------|----------|
| `"allowlist"` (default) | Only configured groups |
| `"open"` | Any group |
| `"disabled"` | Ignore groups |

Groups usually require `requireMention: true` by default. Override per-group or use `/activation always` (session-level only).
