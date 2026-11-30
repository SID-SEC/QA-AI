# QA-Author (Claude Code plugin)

Give it a ClickUp ticket; it verifies the build in Slack, analyzes the GitHub PR against the spec, writes and double-verifies manual test cases, runs them with you, and learns from each session.

## Pipeline
1. **ClickUp analysis**: ticket, nested subtasks, dev comments, PR links
2. **Slack build gate**: stops if the PR isn't in the deployed build
3. **PR + spec synthesis**: 3-way alignment (ticket vs spec vs code), test data standards
4. **Test cases + execution**: double-verified, PASS/FAIL/BLOCKED, bug summary
5. **Feedback loop**: new rules appended to `qa_skills/*.md`

## Install (each tester)
Push this folder to a git repo (GitHub), then:
```
/plugin marketplace add <org>/<repo>        # or a local path to this folder
/plugin install qa-author@elliot-qa
```
Then, in the folder/repo where you do QA work:
```
/qa-init            # copies qa_skills/ + config templates, asks for channels/URLs
/qa-connect         # link YOUR ClickUp, Slack and GitHub (also run by /qa-init)
/qa <ClickUp ticket ID or URL>
```

## Layout
```
.claude-plugin/marketplace.json     marketplace (share this repo)
qa-author-plugin/
  .claude-plugin/plugin.json
  agents/qa-author.md         the orchestrator
  commands/qa.md, qa-init.md        /qa and /qa-init
  templates/                        baseline skills, config, MCP example
qa_skills/                          this repo's live skills + learned rules
```

## Sharing learned rules
Rules are written to `./qa_skills/*.md` in the tester's working folder (not the plugin, which is replaced on update). Keep that folder in a shared git repo: commit rule additions on a branch, open a PR for review, and pull before each session. Rules are append-only. To ship improved baselines to new testers, copy the vetted `qa_skills/` into `qa-author-plugin/templates/qa_skills/` and bump the version in `plugin.json`.

## Connecting your accounts (per user)
`/qa-connect` walks each tester through ClickUp, Slack and GitHub and verifies each with a read-only call.
- **Preferred:** OAuth via `/mcp` (ClickUp, Slack) and `gh auth login` (GitHub). No token is ever pasted.
- **Fallback:** a personal API token set as a user-level environment variable **in your own terminal, not in the chat**: `CLICKUP_API_TOKEN` (ClickUp Settings -> Apps -> API Token), `SLACK_USER_TOKEN` (`xoxp-`, read scopes only). Restart Claude Code afterwards.
- Tokens are never written to repo files or printed. If you pasted one into a chat, rotate it.

## Notes
- No credentials in repo files; `config/team_config.md`, `.mcp.json` are gitignored.
- Test on non-production environments only; the agent asks before posting to ClickUp/Slack.
- Verify the ClickUp/Slack MCP URLs in `templates/.mcp.json.example` against your workspace's current setup.
