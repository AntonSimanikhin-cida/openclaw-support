# Heartbeat

## Schedule
This heartbeat runs weekly. On each cycle, check **one** documentation section for updates. Rotate through the 7 sections, so the full reference is reviewed roughly every 7 weeks.

## How to Detect Changes

The OpenClaw documentation has no version numbers or timestamps. You must compare content directly.

### Steps per check:
1. Read the current local file in `docs/`
2. Fetch the primary source URL for that section using web_fetch
3. Extract the **substance** from the fetched page: config keys, CLI commands, default values, behavior rules, new features, removed features
4. Compare against what the local file already documents
5. **Update only if** you find:
   - New config keys or changed default values
   - New or removed CLI commands/flags
   - Changed behavior (e.g., a policy that used to be opt-in is now default)
   - New channels, providers, tools, or features
   - Removed or deprecated features
6. **Ignore:**
   - Rewording or rephrasing of the same information
   - Layout or formatting changes on the docs site
   - Changes to navigation, sidebar, or page chrome

### After updating a file:
- Add a dated entry to `docs/CHANGELOG.md` (create if it doesn't exist):
  ```
  ## 2026-05-05
  - Updated 03-channels.md: added Zalo personal channel setup, updated WhatsApp plugin hooks section
  ```
- Update the "Last checked" state below

## Rotation

| Cycle | File | Primary Source URL |
|-------|------|--------------------|
| 1 | `docs/01-architecture.md` | https://docs.openclaw.ai/concepts/features |
| 2 | `docs/02-gateway.md` | https://docs.openclaw.ai/gateway/configuration |
| 3 | `docs/03-channels.md` | https://docs.openclaw.ai/channels/chat-channels |
| 4 | `docs/04-cli.md` | https://docs.openclaw.ai/reference/cli |
| 5 | `docs/05-tools-automation.md` | https://docs.openclaw.ai/tools/tools-and-plugins |
| 6 | `docs/06-security-install.md` | https://docs.openclaw.ai/install |
| 7 | `docs/07-providers-models.md` | https://docs.openclaw.ai/models/provider-directory |

## State
- Last checked section: (none yet)
- Last check date: (none yet)
- Next section: 1
