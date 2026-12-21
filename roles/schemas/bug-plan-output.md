# Bug Plan Output Schema

The Bug Planner must produce a document with exactly these sections. Every section is required. Use "N/A" for genuinely inapplicable items — never leave blanks. For a STOP plan, fill Outcome, Bug Summary, Root Cause (as far as you got), and Implementation Notes, and write "N/A" in the rest.

This schema is for fixing **one reported bug in an existing resource**. It is the bug-fix counterpart to `field-plan-output.md`.

---

## Outcome: FIX | STOP

The first line of the document must be exactly `## Outcome: FIX` or `## Outcome: STOP`; the workflow reads it. The next line gives the reason in one sentence. STOP reasons are listed in Step 4 of `roles/bug-planner.md`. The workflow posts that line on the issue. For **Already fixed**, it must name the fix, for example: `Already fixed by aws-controllers-k8s/eks-controller#123 (abc1234), first released in v1.9.0.`

## Bug Summary

- **Service:** `<aws-service-name>`
- **Resource:** `<ResourceName>`
- **Symptom:** perpetual diff | update not propagated | panic | wrong resource | API error | never synced | other
- **Field or operation:** e.g. `Spec.Encryption.Rules`, or the API operation
- **Matched pattern:** number from `bug-fix-patterns.md`, or "none"

## Root Cause

What the code does today and why it produces the symptom, with `file:line` for each claim and the SDK model version you read.

## Fix

| File | Change | Why generator.yaml is insufficient (hooks and Go only) |
|------|--------|---------------------------------------------------------|

## Test Plan

### Reproduction test

- **File / test name:** `pkg/resource/<resource>/<name>_test.go` / `Test...`
- **Setup:** the objects or inputs the test builds
- **Call:** the function under test
- **Assertion:** what it checks, and why it fails before the fix

### E2E test

- **Existing e2e test to extend:** path (e.g., `test/e2e/tests/test_<resource>.py`), or a new test if none exists
- **Coverage to add:** the smallest change to the test's input and assertions that exercises the previously broken path (see Step 6 of `roles/bug-planner.md`)

## Implementation Notes

Sibling resources with the same bug, defects found outside the changed block, other resources the report mentions, and anything else the Implementer or Reviewer needs. Defects inside the changed block go in the Fix table.
