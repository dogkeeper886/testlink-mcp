# STORY-005: Build Management

## User Story

As a QA engineer,
I want to create builds under test plans and track which build a test was executed against,
So that test results are tied to specific software versions.

## Acceptance Criteria

- [x] `list_builds` returns all builds for a plan
- [x] `create_build` with name, notes, active/open flags
- [x] `close_build` prevents new executions

## Test Cases

| Test Case | Script | Objective |
|-----------|--------|-----------|
| TC-S5-001 | `cicd/tests/testcases/s5-build-mgmt/TC-S5-001.yml` | create_build + list_builds; close_build runs in the TC-S7-003 teardown |

## Technical Notes

- Affected files: `src/index.ts`
- Tools: `list_builds`, `create_build`, `close_build`
- Fixtures: created at runtime by the connected flow, with no fixed ids (see `cicd/tests/README.md`)

## Traceability

- TestLink suite: TBD

## Status

- Created: 2026-04-09
- Status: COMPLETE
