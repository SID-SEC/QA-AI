---
description: One-time setup — copy QA skill files and config templates into the current working folder
---

Set up the QA workspace in the current working directory:

1. Locate this plugin's `templates/` folder (inside `${CLAUDE_PLUGIN_ROOT}`).
2. Copy `templates/qa_skills/*.md` to `./qa_skills/`. **Skip any file that already exists** (never overwrite learned rules); tell the user which were created vs skipped.
3. Copy `templates/team_config.example.md` to `./config/team_config.md` if absent, and `templates/.mcp.json.example` to `./.mcp.json` only if the user agrees and no `.mcp.json` exists.
4. Ask the user for: Slack build channel, GitHub repo(s), QA/staging URLs, spec doc locations. Fill `config/team_config.md` (no secrets).
5. Run the `/qa-connect` flow so this user links **their own** ClickUp, Slack and GitHub accounts (OAuth link or personal token via env var; never stored in files). Suggest keeping this folder in a shared git repo so learned rules reach the whole team.
6. Finish by telling them to run `/qa <ticket ID or URL>`.
