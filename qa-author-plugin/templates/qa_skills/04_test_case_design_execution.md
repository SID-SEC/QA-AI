# Skill 04 — Manual Test Case Creation, Double-Verification & Execution

## Purpose
Write comprehensive manual test cases, audit them twice against source material, execute them, and produce a bug/execution summary.

## Procedure
1. **Write test cases** covering Positive, Negative, Boundary, Edge, Integration, and Regression.
   Columns: `Test ID` | `Scenario & Category` | `Preconditions & Exact Test Data` | `Step-by-Step Actions` | `Expected Result` | `Source (PR File / Spec / Subtask)`
2. **Mandatory Double-Verification Audit** (before presenting or testing): re-check every case against the PR diff, all nested subtasks, and Spec/Product docs. Ensure no untested code path, explicit test data per case, unambiguous expected results. Fix weak cases immediately.
3. **Execute**: present verified cases to the user; run step-by-step with them (or permitted browser/API checks). Log `PASS` / `FAIL` / `BLOCKED`, actual result, and failure details (steps, evidence).
4. Produce a **QA Execution & Bug Summary** ready to post to ClickUp and Slack (totals, failures with repro, blocked items with reasons, build version tested).

## Rules
- Never test against a build not cleared by the Stage 2 gate.
- Every test case must trace to a source.
- Do not post to ClickUp/Slack without user approval.

## Appended Feedback Loop & Learned Rules
<!-- Append-only. Never overwrite or delete historical rules unless instructed. -->
<!-- Format:
### [YYYY-MM-DD] - Ticket: <TICKET_ID>
- **Context / Gap:** ...
- **Learned Rule:** ...
-->
