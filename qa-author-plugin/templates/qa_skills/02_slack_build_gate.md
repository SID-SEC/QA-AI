# Skill 02 — Slack Build Message & PR Inclusion Verification (Gatekeeper)

## Purpose
Confirm the deployed build actually contains the target PR(s) before any test case is written or run.

## Procedure
1. Take the PR number(s) from Stage 1. Ask the user for the Slack build channel (and environment) if not already known.
2. Read the latest post-build deployment messages in that channel.
3. Expand and inspect **pasted/collapsed snippets** (e.g. `[Pasted text #1 +8 lines]`), commit logs, changelog attachments, and thread replies.
4. Verify the build explicitly contains the commits/changes of each target PR (match by PR number, merge commit, or commit message/branch).
5. Record: build version, timestamp, channel, message link, matched evidence.

## STRICT GATEKEEPER RULE
- **Confirmed in build:** report the build version/timestamp to the user, then proceed to Stage 3.
- **Not in build / build failed / cannot verify:** **STOP.** Report the exact PR number, the latest Slack build message checked, and what is missing. Do not write or run tests. Wait for the user to confirm a new build, then re-verify.

## Rules
- Never assume inclusion from a PR being merged; evidence from the build message is required.
- Multiple PRs: gate each one independently and report per-PR status.
- A failed or partial build counts as NOT in build.

## Appended Feedback Loop & Learned Rules
<!-- Append-only. Never overwrite or delete historical rules unless instructed. -->
<!-- Format:
### [YYYY-MM-DD] - Ticket: <TICKET_ID>
- **Context / Gap:** ...
- **Learned Rule:** ...
-->
