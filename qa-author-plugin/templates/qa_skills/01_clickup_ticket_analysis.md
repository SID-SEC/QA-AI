# Skill 01 — ClickUp Ticket, Nested Subtasks & Dev Context Extraction

## Purpose
Fetch the assigned ClickUp ticket and extract everything needed to test it: objective, acceptance criteria, all nested subtasks, developer comments, linked spec docs, and GitHub PR references.

## Procedure
1. Fetch the ticket via the ClickUp API (by task ID / URL provided by the user).
2. Read the full description, checklists, custom fields, attachments, and linked docs.
3. Traverse **all subtasks recursively** (every nesting level). Record each subtask's status, assignee, description, and comments.
4. Read **all comments** (ticket + subtasks), including threaded replies. Developer comments often hold requirement changes, caveats, and PR links.
5. Extract and structure:
   - Objective (feature/bug), acceptance criteria, expected behavior
   - **All GitHub PR numbers/links** (description, subtasks, comments)
   - Dev context: technical caveats, edge cases, clarifications
   - Spec docs attached or linked in ClickUp
6. **Orchestrator Checkpoint:** present a concise brief (ticket, subtask tree, dev notes, PR list) to the user. Never dump raw API output.

## Rules
- Never skip a subtask level; note any subtask that is unresolved or has conflicting info.
- Flag requirement contradictions between description and comments immediately.
- If ClickUp access fails or the ticket is ambiguous, ask the user — do not guess.

## Appended Feedback Loop & Learned Rules
<!-- Append-only. Never overwrite or delete historical rules unless instructed. -->
<!-- Format:
### [YYYY-MM-DD] - Ticket: <TICKET_ID>
- **Context / Gap:** ...
- **Learned Rule:** ...
-->
