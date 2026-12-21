# Workflow: Fix Bug

Fix one reported bug in an existing resource of an ACK service controller. Orchestrates a Planner → Implementer → Reviewer loop with iterative refinement.

This is the bug-fix counterpart to `workflows/add-field.md`. It uses a dedicated **bug planner** (`roles/bug-planner.md` / `ack-bug-planner`) and the generic `ack-implementer` and `ack-reviewer`, told in each prompt to read `references/bug-fix.md`. Unlike add-field, it can end after planning: when the plan's outcome is STOP, or when the plan is not approved.

## Trigger

Invoked when asked to fix a bug in an existing resource. Requires:
- **SERVICE**: AWS service name (e.g., `s3`, `eks`)
- **RESOURCE**: The resource the bug is in (e.g., `Bucket`, `Addon`)
- **ISSUE_FILE**: A file holding the bug report (title, body, and comments)
- **CONTROLLER_DIR**: Path to the service controller repository, at the latest `main`
- **CODEGEN_DIR**: Path to the code-generator repository

## Workflow

### Phase 1: Planning

Delegate to the **Bug Planner** role (`roles/bug-planner.md`):

> Execute the Bug Planner role for SERVICE={SERVICE} RESOURCE={RESOURCE}.
> The bug report is in ISSUE_FILE={ISSUE_FILE}.
> CONTROLLER_DIR={CONTROLLER_DIR} CODEGEN_DIR={CODEGEN_DIR}.
> Produce the plan following roles/schemas/bug-plan-output.md.

Store the returned plan document.

### Phase 1.5: Plan Review

Delegate to the **Reviewer** (`ack-reviewer`) with `Review type: plan-review`:

> Review the plan document for SERVICE={SERVICE} RESOURCE={RESOURCE}.
> This is a bug fix: read and apply `references/bug-fix.md` alongside the Reviewer SOP.
> CONTROLLER_DIR={CONTROLLER_DIR} CODEGEN_DIR={CODEGEN_DIR}.
> Review type: plan-review.

IF reviewer decision == REVISE:
  Pass reviewer feedback back to the Planner for a revised plan (maximum 1 re-plan attempt), then review again.

IF the final plan's outcome is STOP, or the final reviewer decision is not APPROVE:
  Stop. Report the plan and its review to the user. Do not implement.

ELSE:
  Proceed to Phase 2.

### Phase 2: Implementation Loop

Maximum **4 total iterations** (1 initial implementation + up to 3 review cycles).

```
iteration = 0

LOOP:
  iteration += 1

  IF iteration == 1:
    Delegate to the Implementer (ack-implementer):
      Instruction: this is a bug fix; read and follow `references/bug-fix.md` alongside the Implementer SOP
      Input: plan document
      Context: SERVICE, RESOURCE, CONTROLLER_DIR, CODEGEN_DIR

  ELSE:
    Delegate to the Implementer (ack-implementer):
      Instruction: this is a bug fix; read and follow `references/bug-fix.md` alongside the Implementer SOP
      Input: reviewer feedback + original plan (for reference)
      Context: SERVICE, RESOURCE, CONTROLLER_DIR, CODEGEN_DIR

  Store the Implementer's summary.

  Delegate to the Reviewer (ack-reviewer), Review type: implementation-review:
    Instruction: this is a bug fix; read and apply `references/bug-fix.md` alongside the Reviewer SOP
    Input: plan document + implementation summary
    Context: CONTROLLER_DIR, iteration count

  IF reviewer decision == APPROVE:
    BREAK → proceed to Phase 3

  ELSE IF iteration >= 4:
    BREAK → report unresolved issues to user

  ELSE:
    Store reviewer feedback → continue LOOP
```

### Phase 3: E2E Testing

After the reviewer approves (or max iterations reached with a compilable result), run the e2e tests. For a bug fix the test exercises the previously broken path, usually by extending the resource's existing e2e test.

1. Ensure `test_config.yaml` exists in the test-infra directory (`CONTROLLER_DIR/../test-infra/`). If not, copy from `test_config.example.yaml` and configure:
   - `aws.assumed_role_arn` — the developer's test role
   - `tests.methods` — filter to the resource's test (e.g., `- test_<resource>`)
   - `debug.enabled: true`
   - `debug.dump_controller_logs: true`

2. Set `ARTIFACTS` environment variable and run tests **in the background** (they take 10–30+ minutes):
   ```bash
   export ARTIFACTS=/tmp/ack-test-logs
   cd CONTROLLER_DIR/../test-infra && make kind-test SERVICE=<service>
   ```
   Do not poll or sleep — wait for the completion notification.

3. When tests complete:
   - If **PASS**: proceed to Phase 4
   - If **SKIPPED**: Treat skipped tests as failures if they were added/modified by the Implementer in this workflow. Spawn `ack-implementer` (with the bug-fix instruction) explaining that skipped tests are not acceptable — tests must use the bootstrap system or create resources in fixtures, following the patterns of existing tests in the controller.
   - If **FAIL**: read the test output and controller logs (`$ARTIFACTS/`), then spawn `ack-implementer` (with the bug-fix instruction) with the failure details to fix the issue, and re-run tests. Maximum 2 fix attempts before escalating to the user.

See `skills/ack-dev/references/running-e2e-tests.md` for full test-infra configuration details.

### Phase 4: Completion

Report to the user:

1. **Result**: plan outcome, Reviewer decision, e2e test status
2. **Root cause**: one or two sentences with the key `file:line`
3. **Reproduction test**: name, and its output before and after the fix
4. **Files created/modified**: grouped by category (config, hooks, tests, generated)
5. **Sibling resources**: from the plan's Implementation Notes
6. **Next steps**:
   - Squash commits
   - Open PR with a commit message of `fix: <what changed>`, a 1-2 sentence body giving the root cause, and a `Fixes <org>/<repo>#<issue>` line, each line at most 72 columns. Push it from a feature branch, never your fork's default branch, which closes the issue on push. Write the description per [pr-description.md](../skills/ack-dev/references/pr-description.md) — bug fixes warrant a patch semver bump

## Claude Code Execution

When running in Claude Code, each "delegate" maps to spawning the corresponding subagent. Only the planner is bug-specific; the implementer and reviewer are the generic agents, told in their prompt that this is a bug fix so they read `bug-fix.md`:

- **Bug Planner** → spawn `ack-bug-planner` subagent with the bug plan task
- **Reviewer (plan review)** → spawn `ack-reviewer` subagent with plan + `Review type: plan-review` + the bug-fix instruction
- **Implementer** → spawn `ack-implementer` subagent with plan or feedback + the bug-fix instruction
- **Reviewer (implementation review)** → spawn `ack-reviewer` subagent with plan + summary + `Review type: implementation-review` + the bug-fix instruction

The main session holds the loop state and passes structured documents between subagents.

## Single-Context Execution (Kiro / Other Tools)

When running in a tool without subagent support:

1. Read `roles/bug-planner.md`, execute the bug-planning methodology, produce the plan per `roles/schemas/bug-plan-output.md`
2. Read `roles/reviewer.md` + `references/bug-fix.md` (Plan Review), execute against the plan
3. If REVISE: re-read `roles/bug-planner.md` and revise the plan (max 1 re-plan)
4. If the outcome is STOP or the plan is not approved: report and stop
5. Read `roles/implementer.md` + `references/bug-fix.md`, execute with the plan as input
6. Read `roles/reviewer.md` + `references/bug-fix.md` (Implementation Review), review your own implementation output
7. If REVISE: re-read `roles/implementer.md` + `references/bug-fix.md` and address the feedback
8. Repeat until APPROVE or max iterations

The role SOPs enforce boundaries through instruction ("do not write code", "do not modify files") even without process isolation.
