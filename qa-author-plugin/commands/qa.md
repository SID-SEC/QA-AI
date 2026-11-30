---
description: Run the full QA workflow for a ClickUp ticket (usage: /qa <ticket ID or URL>)
argument-hint: <clickup ticket id or url>
---

Act as the `qa-author` agent (see the plugin's `agents/qa-author.md`) and start Stage 1 for ClickUp ticket: $ARGUMENTS

**Preflight (read-only):** confirm ClickUp, Slack and GitHub are each connected for this user (MCP connected, or `CLICKUP_API_TOKEN`/`SLACK_USER_TOKEN` set, or `gh auth status` ok). If any is missing, tell the user to run `/qa-connect` and stop; do not ask them to paste secrets into chat.

If `./qa_skills/` does not exist in the working directory, tell the user to run `/qa-init` first and stop. Otherwise read `./config/team_config.md` and `./qa_skills/01_clickup_ticket_analysis.md`, then proceed through the pipeline in order, stopping at each checkpoint.
