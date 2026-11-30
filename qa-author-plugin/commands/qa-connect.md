---
description: Connect YOUR OWN ClickUp, Slack and GitHub accounts to QA-Author (per-user, run once)
---

Connect the current user's own accounts. Credentials are **per user and never stored in repo/project files**. Work through ClickUp, Slack, GitHub one at a time; for each, first check if it is already working (step 1), and skip if so.

## Rules for handling credentials
- **Prefer OAuth link-up** (no token ever pasted). Only fall back to a personal API token if OAuth is unavailable or the user prefers it.
- **Do not ask the user to paste a token into this chat** (it would land in the session transcript). Instead tell them to set it as a *user-level environment variable in their own terminal* (outside this chat), then restart Claude Code so it is picked up:
  - Windows PowerShell: `[Environment]::SetEnvironmentVariable('CLICKUP_API_TOKEN','<token>','User')`
  - macOS/Linux: add `export CLICKUP_API_TOKEN=<token>` to `~/.zshrc` or `~/.bashrc`
- If the user pastes a token anyway, never echo it back, never write it to any file, and advise them to rotate it afterwards.
- Never print env var values; only check whether they are set (e.g. `if ($env:CLICKUP_API_TOKEN) {...}`).
- Read-only checks only; never post or modify anything during connect.

## 1. ClickUp
- Check: is a ClickUp MCP connected (`/mcp`), or is `CLICKUP_API_TOKEN` set?
- Option A (recommended): tell the user to run `/mcp`, select **clickup**, and complete the browser sign-in link.
- Option B: personal API token from ClickUp -> avatar -> Settings -> **Apps** -> API Token (starts `pk_`). User sets `CLICKUP_API_TOKEN` as above. Calls then use `curl -H "Authorization: $CLICKUP_API_TOKEN" https://api.clickup.com/api/v2/...`
- Verify with a read-only call (`GET /api/v2/user`) and report only the account name.

## 2. Slack
- Check: Slack MCP connected, or `SLACK_USER_TOKEN` set?
- Option A (recommended): `/mcp` -> **slack** -> sign in. Ensure the user is a member of the build channel.
- Option B: user token (`xoxp-...`) from a Slack app with scopes `channels:history`, `channels:read`, `groups:history`, `groups:read`, `search:read`. User sets `SLACK_USER_TOKEN`. Calls use `Authorization: Bearer $SLACK_USER_TOKEN` against `https://slack.com/api/`.
- Verify with `auth.test` and by reading 1 message from the build channel in `./config/team_config.md`; report only workspace/channel names.

## 3. GitHub
- Check: `gh auth status`.
- If not logged in: tell the user to run `gh auth login` themselves (type `! gh auth login` in the prompt). Never ask for a PAT in chat.
- Verify: `gh repo view <repo from team_config>` and `gh pr list --limit 1`.

## Finish
Print a status table: service | method (OAuth / token env var) | verified (yes/no) | what's missing. Save only non-secret facts (which method each service uses) to `./config/team_config.md`. If anything is unverified, say exactly what the user must do next. When all three pass, tell them to run `/qa <ticket>`.
