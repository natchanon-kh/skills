---
name: opencode-delegate
description: Gather user requirements, delegate the implementation task to OpenCode CLI, and verify the result by running tests, build, and lint. Use when the user wants to assign coding work to OpenCode CLI and have the agent review/verify it (e.g., สั่ง opencode ทำ, ให้ opencode ช่วยแก้, delegate to opencode).
---

# OpenCode CLI Delegation & Verification

## Workflow

### 1. Gather Requirements
Before running OpenCode CLI, clarify with the user (if not already specified):
- **Goal & Scope**: What needs to be built, fixed, or refactored.
- **Target Files / Area**: Which files or modules are involved.
- **Acceptance Criteria**: Expected behavior and any constraints.

### 2. Pre-flight Check
Verify that `opencode` is available in the current environment (e.g., `Get-Command opencode -ErrorAction SilentlyContinue`). If it is missing, inform the user and stop.

### 3. Delegate to OpenCode CLI
Run OpenCode CLI in non-interactive mode with a clear, self-contained prompt that includes the requirements, target files, and constraints:
```powershell
opencode run "<detailed prompt>"
```
- Wait for the command to complete and capture its output.

### 4. Review & Verify
After OpenCode CLI finishes, act as the reviewer:
1. **Run Test / Build / Lint**: Execute the project's test suite, build, and linter (e.g., `npm test`, `npm run build`, `npm run lint`, or the workspace-appropriate commands) to verify the changes actually pass.
2. **Report to the User**:
   - Summarize what OpenCode CLI changed.
   - Share the exact Test / Build / Lint results (pass/fail and any errors).
   - If checks fail, highlight the failures and ask if the user wants to send a follow-up fix to OpenCode CLI or fix them directly.
