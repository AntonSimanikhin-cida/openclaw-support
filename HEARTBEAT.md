# Heartbeat

On each heartbeat, check one documentation section for updates. Rotate through the list below. When you find a section that may be outdated, update the corresponding file in docs/.

## Rotation Order
1. `docs/01-architecture.md` — check https://docs.openclaw.ai/concepts/features and linked pages
2. `docs/02-gateway.md` — check https://docs.openclaw.ai/gateway/configuration and linked pages
3. `docs/03-channels.md` — check https://docs.openclaw.ai/channels/chat-channels and linked pages
4. `docs/04-cli.md` — check https://docs.openclaw.ai/reference/cli and linked pages
5. `docs/05-tools-automation.md` — check https://docs.openclaw.ai/tools/tools-and-plugins and linked pages
6. `docs/06-security-install.md` — check https://docs.openclaw.ai/install and linked pages
7. `docs/07-providers-models.md` — check https://docs.openclaw.ai/models/provider-directory and linked pages

## How to Check
1. Fetch the source URL for the current rotation section
2. Compare key config keys, commands, and behavior against what's in the local file
3. If there are meaningful changes (new features, changed config keys, new CLI flags), update the local file
4. Skip cosmetic or wording-only changes
5. After updating, note what changed in `docs/CHANGELOG.md` (create if missing)
6. Move to the next section on the next heartbeat

## State
Last checked section: (agent fills this in)
Last check date: (agent fills this in)
