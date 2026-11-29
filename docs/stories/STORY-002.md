# STORY-002: Test Case Management

## User Story

As a QA engineer,
I want to create, read, update, and delete test cases through my AI agent,
So that I can manage test cases in TestLink without leaving my IDE.

## Acceptance Criteria

- [x] `read_test_case` by numeric ID and external ID (PREFIX-123)
- [x] `create_test_case` with project, suite, name, author, summary, steps
- [x] `update_test_case` fields: name, summary, preconditions, steps, importance
- [x] `delete_test_case` deletes the case

## Test Cases

| Test Case | Script | Objective | Status |
|-----------|--------|-----------|--------|
| TC-S2-001 | `cicd/tests/testcases/s2-test-case/TC-S2-001.yml` | provision the project and suite fixtures | Active |
| TC-S2-002 | `cicd/tests/testcases/s2-test-case/TC-S2-002.yml` | create_test_case | Active |
| TC-S2-003 | `cicd/tests/testcases/s2-test-case/TC-S2-003.yml` | read the case back, preconditions included | Active |
| TC-S2-004 | `cicd/tests/testcases/s2-test-case/TC-S2-004.yml` | update_test_case by external id | Active |
| TC-S2-005 | `cicd/tests/testcases/s2-test-case/TC-S2-005.yml` | update_test_case by internal id | Active |

## Technical Notes

- Affected files: `src/index.ts`
- Tools: `read_test_case`, `create_test_case`, `update_test_case`, `delete_test_case`
- Fixtures: created at runtime by the connected flow, with no fixed ids (see `cicd/tests/README.md`)

## Traceability

- TestLink suite: TBD
- GitHub: PR #36 (integration tests)

## Status

- Created: 2026-04-09
- Status: COMPLETE
