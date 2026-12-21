# Fixing a Bug in an Existing Resource

Context for fixing one reported bug in an ACK resource that already exists. The plan follows `roles/schemas/bug-plan-output.md`; the rules it was planned under (when to STOP, how to choose the fix, what the reproduction test must do) are in `roles/bug-planner.md`.

**Scope discipline:** fix the reported bug in RESOURCE, plus any defect the plan lists in the code block the fix changes. Do NOT fix the sibling resources the plan lists, and do NOT refactor code the fix does not need.

## Reproduce first

Add the plan's reproduction test and run it before changing anything else:

```bash
cd CONTROLLER_DIR && go test ./pkg/resource/<resource>/ -run '<TestName>' -v
```

It must fail for the reason the plan gives. If it passes, the plan's root cause is wrong: stop and say so instead of making the fix.

## Apply the fix

Apply the plan's Fix table. Regenerate after every `generator.yaml` or hook template change (`make build-controller` from CODEGEN_DIR), then run the reproduction test again; it must pass. Then run `make test`.

## Tests

Make only the e2e change the plan calls for, in the resource's existing test, with no comments, extra steps, or extra waits. Include the reproduction test's output from before and after the fix in the implementation summary.

## Getting it right — checklist

- [ ] **Root cause verified**: each `file:line` the plan cites says what the plan claims
- [ ] **Outcome is right**: a FIX plan meets none of the STOP conditions in Step 4 of `roles/bug-planner.md`, and a STOP is supported by the code
- [ ] **Reproduction test fails before the fix** and passes after it, and calls the real code
- [ ] **Scoped to the bug**: only RESOURCE changed, plus regenerated files; defects in the changed block are fixed too
- [ ] **Comments**: any new one is a single line on behavior the code can't show, and none is left stale
- [ ] **`make test` passes**
- [ ] **E2E coverage** exercises the previously broken path, and nothing it doesn't need
