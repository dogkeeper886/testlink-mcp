# STORY-003: Test Suite Management

## User Story

As a QA engineer,
I want to organize test cases into suites and manage suite hierarchy,
So that my test cases are structured by feature area or test type.

## Acceptance Criteria

- [x] `list_test_suites` returns first-level suites for a project
- [x] `list_test_cases_in_suite` returns all cases (deep, full details)
- [x] `create_test_suite` with optional parent for nesting
- [x] `update_test_suite` name and details

## Test Cases

| Test Case | Script | Objective | Status |
|-----------|--------|-----------|--------|
| TC-S3-001 | `cicd/tests/testcases/s3-test-suite/TC-S3-001.yml` | list_test_suites returns the top-level suites | Active |
| TC-S3-002 | `cicd/tests/testcases/s3-test-suite/TC-S3-002.yml` | list_test_cases_in_suite returns the suite's cases | Active |
| TC-S3-003 | `cicd/tests/testcases/s3-test-suite/TC-S3-003.yml` | update_test_suite edits details, refuses a name TestLink cannot store | Active |
| TC-S3-004 | `cicd/tests/testcases/s3-test-suite/TC-S3-004.yml` | create_test_suite nests a child; parent_suite_id scopes the listing | Active |

## Technical Notes

- Affected files: `src/index.ts`
- Tools: `list_test_suites`, `list_test_cases_in_suite`, `create_test_suite`, `update_test_suite`, `delete_test_suite`
- Fixtures: created at runtime by the connected flow, with no fixed ids (see `cicd/tests/README.md`)

## Traceability

- TestLink suite: TBD
- GitHub: PR #37 (integration tests)

## Status

- Created: 2026-04-09
- Status: COMPLETE
