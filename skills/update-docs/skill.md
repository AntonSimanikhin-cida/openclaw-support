# Skill: Update OpenClaw Documentation

Update the local OpenClaw documentation reference by checking each source URL for changes.

## Instructions

For each documentation file in `docs/`, do the following:

1. Read the current local file
2. Note the source URLs listed in section headers (lines starting with `> Source:`)
3. Fetch each source URL using web_fetch
4. Compare the fetched content against the local compressed reference
5. If there are meaningful changes (new config keys, new CLI commands, changed behavior, new features, removed features), update the local file
6. Skip cosmetic changes (rewording, formatting) — only update for substance
7. Preserve the compressed format: tables, config snippets, key facts. Don't bloat the files.

## Files to Check

| Local File | Primary Source URL |
|-----------|-------------------|
| `docs/01-architecture.md` | https://docs.openclaw.ai/concepts/features |
| `docs/02-gateway.md` | https://docs.openclaw.ai/gateway/configuration |
| `docs/03-channels.md` | https://docs.openclaw.ai/channels/chat-channels |
| `docs/04-cli.md` | https://docs.openclaw.ai/reference/cli |
| `docs/05-tools-automation.md` | https://docs.openclaw.ai/tools/tools-and-plugins |
| `docs/06-security-install.md` | https://docs.openclaw.ai/install |
| `docs/07-providers-models.md` | https://docs.openclaw.ai/models/provider-directory |

## After Updating

- Update `docs/00-index.md` → Notes section with the current date
- Create or append to `docs/CHANGELOG.md` with a summary of what changed
- Report to the user what was updated and what stayed the same
