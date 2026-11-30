# Skill 03 — GitHub PR, Spec Docs, Product Guides & Test Data Alignment

## Purpose
Analyze the verified PR and align it three ways: ClickUp ticket + subtasks vs. Spec/Product docs vs. actual PR code. Define test data standards.

## Procedure
1. Open the verified GitHub PR (use `gh`): description, linked refs, changed files, full diff, **all review comments**.
2. Read the attached **Spec Document** and any user-provided Scope Docs, User Guides, Product Docs.
3. **3-Way Alignment Check** — map every functional requirement, UI/API behavior, validation rule, and edge case across:
   - ClickUp ticket + subtasks
   - Spec / Product docs
   - PR code
4. Identify: undocumented dev changes, missing spec details, contradictions between code and spec.
5. Define **Dev-Side Clarity & Test Data Standards**: exact test data, user roles/permissions, feature flags, environment state, backend preconditions.
6. **Orchestrator Checkpoint:** present gaps/ambiguities and ask the user for missing inputs (test accounts, seed data, flags, expected-behavior clarification).

## Rules
- Do not proceed to Stage 4 with unresolved blocking ambiguities; get the user's answer first.
- Cite file/line or doc section for every gap found.
- Ask for credentials/URLs/flags explicitly; never invent them.

## Appended Feedback Loop & Learned Rules
<!-- Append-only. Never overwrite or delete historical rules unless instructed. -->
<!-- Format:
### [YYYY-MM-DD] - Ticket: <TICKET_ID>
- **Context / Gap:** ...
- **Learned Rule:** ...
-->
