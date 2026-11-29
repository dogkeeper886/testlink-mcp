---
paths:
  - "cicd/tests/testcases/**/*.yml"
  - "cicd/tests/src/types.ts"
  - "cicd/tests/src/loader.ts"
---

# Test Case YAML Format

## Schema

```yaml
id: TC-S[N]-[NUMBER]
testlink_id: 17                    # TestLink test case ID this maps to (this repo)
name: Human-readable test name
suite: s2-test-case                # One of SUITES in config.ts
goal: One-line objective for agent judge context
priority: 1                        # Lower = runs first
timeout: 30000                     # Milliseconds
dependencies: [TC-S2-001]          # Tests that must pass first

steps:
  - name: Step description
    command: shell command to execute
    timeout: 5000                  # Optional, overrides test timeout
    expectPatterns:                # All must match (regex)
      - "pattern"
    rejectPatterns:                # None should match (regex)
      - "error"

criteria: |
  Human-readable criteria for agent judge evaluation.
```

## Suite Guidelines

Each suite is one stage of the connected flow, in the order of `SUITES` in `config.ts`:

- `s1-build-deploy` — compile, start the server, build the Docker image
- `s2-test-case` … `s7-requirements` — one TestLink area each; `s7-requirements` ends with the teardown
- `s8-project-lifecycle` — the project tools, against a throwaway project of its own

Add custom suites by extending the `SUITES` array in `config.ts`.

## ID Format

- `TC-S{N}-XXX`, where `N` is the suite's stage number (`TC-S1-001`, `TC-S8-006`)
