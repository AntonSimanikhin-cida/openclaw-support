# OpenClaw Support Agent

An AI-powered support agent for [OpenClaw](https://docs.openclaw.ai/) — the self-hosted AI agent runtime. This repo contains a compressed documentation reference and agent instructions that work with **Claude Code**, **Cursor**, or **OpenClaw itself**.

## What's Inside

- **7 compressed reference files** covering the full OpenClaw surface (architecture, gateway, channels, CLI, tools, security, providers)
- **Agent instructions** that teach the AI how to help you with OpenClaw
- **Self-updating docs** — the agent can check for documentation changes and update its own reference
- **Platform configs** for Claude Code, Cursor, and OpenClaw

## Quick Setup

Pick the platform you want to use. If your OpenClaw gateway is broken and you need help fixing it, use **Claude Code** or **Cursor** — they work independently of OpenClaw.

---

### Claude Code

**Requirements:** [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed on your machine.

**Steps:**

1. Open your terminal

2. Run this command to download the support agent (creates a new folder in your home directory):
   ```bash
   git clone https://github.com/AntonSimanikhin-cida/openclaw-support.git ~/openclaw-support
   ```

3. Move into that folder:
   ```bash
   cd ~/openclaw-support
   ```

4. (Optional) Edit `USER.md` with your setup details — this helps the agent give tailored advice:
   ```bash
   nano USER.md
   ```

5. Start Claude Code:
   ```bash
   claude
   ```

6. Ask anything about OpenClaw. For example:
   - "How do I set up Telegram?"
   - "My gateway won't start, I see EADDRINUSE"
   - "Help me configure Tailscale serve mode"

**To update the docs:** Ask the agent: "Update the OpenClaw documentation reference"

---

### Cursor

**Requirements:** [Cursor](https://cursor.sh/) installed on your machine.

**Steps:**

1. Open your terminal

2. Run this command to download the support agent:
   ```bash
   git clone https://github.com/AntonSimanikhin-cida/openclaw-support.git ~/openclaw-support
   ```

3. Open Cursor

4. Go to **File → Open Folder** and select the `openclaw-support` folder in your home directory

5. (Optional) Edit `USER.md` with your setup details

6. Open the Cursor chat (Cmd+L on Mac, Ctrl+L on Windows/Linux) and ask anything about OpenClaw

**To update the docs:** Ask the agent in Cursor chat: "Update the OpenClaw documentation reference"

---

### OpenClaw Agent

**Requirements:** OpenClaw installed and gateway running.

> **Note:** If your OpenClaw gateway is not working properly, use Claude Code or Cursor instead. Running a support agent inside a broken OpenClaw will give inconsistent results.

**Steps:**

1. Open your terminal

2. Run this command to download the support agent into OpenClaw's workspace area:
   ```bash
   git clone https://github.com/AntonSimanikhin-cida/openclaw-support.git ~/.openclaw/workspace-support
   ```

3. Register it as a new agent:
   ```bash
   openclaw agents add support --workspace ~/.openclaw/workspace-support
   ```

4. Connect it to your preferred channel (example: Telegram):
   ```bash
   openclaw agents bind --agent support --bind telegram
   ```

   For Discord:
   ```bash
   openclaw agents bind --agent support --bind discord
   ```

   For WhatsApp:
   ```bash
   openclaw agents bind --agent support --bind whatsapp
   ```

5. Restart the gateway so it picks up the new agent:
   ```bash
   openclaw gateway restart
   ```

6. Send a message to the support agent on your chosen channel. It will answer questions about OpenClaw.

**To update the docs:** Send the agent: "Run the update-docs skill" or use the `/skill update-docs` command.

**Automatic updates:** The agent checks one documentation section per heartbeat cycle (configured in `HEARTBEAT.md`). To enable heartbeat, add to your OpenClaw config:
```json
{
  "agents": {
    "defaults": {
      "heartbeat": { "every": "168h", "target": "last" }
    }
  }
}
```

---

## Customization

### Personalize the agent
Edit `USER.md` with your setup details (OS, OpenClaw version, channels, provider). This helps the agent give more relevant answers.

### Change the personality
Edit `SOUL.md` to adjust the agent's tone and boundaries.

### Add your own knowledge
Add markdown files to `docs/` and reference them in `AGENTS.md`. The agent will use them alongside the built-in reference.

---

## Updating This Repo

To get the latest agent instructions and documentation updates from the maintainer:

```bash
cd ~/openclaw-support          # or ~/.openclaw/workspace-support for OpenClaw
git pull
```

---

## File Structure

```
openclaw-support/
├── README.md                  ← You are here
├── AGENTS.md                  ← Agent operating instructions
├── SOUL.md                    ← Agent personality and boundaries
├── USER.md                    ← Your setup details (customize this)
├── TOOLS.md                   ← Tool usage guidance
├── HEARTBEAT.md               ← Auto-update rotation (OpenClaw only)
├── .claude/
│   └── CLAUDE.md              ← Claude Code auto-loaded context
├── .cursor/
│   └── rules.md               ← Cursor auto-loaded rules
├── skills/
│   └── update-docs/
│       └── skill.md           ← Documentation update skill
├── docs/
│   ├── 00-index.md            ← Master index and quick lookup
│   ├── 01-architecture.md     ← Features, agents, workspace, memory
│   ├── 02-gateway.md          ← Config, remote access, Tailscale, security
│   ├── 03-channels.md         ← Telegram, WhatsApp, Discord, Slack, etc.
│   ├── 04-cli.md              ← CLI command reference
│   ├── 05-tools-automation.md ← Browser, exec, plugins, cron, hooks
│   ├── 06-security-install.md ← Install, Docker, security, env vars
│   └── 07-providers-models.md ← Anthropic, OpenAI, Google, Ollama, etc.
└── .gitignore
```

## Documentation Coverage

The reference covers 52 out of 57 pages from docs.openclaw.ai (~91%). See `docs/00-index.md` for details on coverage and source URLs.

## License

MIT
