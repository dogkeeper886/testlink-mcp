---
paths:
  - ".github/workflows/**/*.yml"
---

# CI Workflow Patterns

## Suite-Based Workflow Pattern

CI is organized by test suite, with one reusable job:

```
.github/workflows/
├── test-suite.yml           # Reusable test runner: one suite (or all) on the self-hosted runner
├── ci.yml                   # Runs s1-build-deploy through test-suite.yml
├── test-pipeline.yml        # s1-build-deploy, then the later suites through test-suite.yml
├── docker-publish.yml       # s1-build-deploy, then builds and pushes the Docker image
└── release.yml              # Creates the GitHub release
```

**Adding a new suite:**
1. Add it to `SUITES` in `cicd/tests/src/config.ts`
2. Add it to the `suite` dropdown in `test-suite.yml`
3. Add a job for it in `test-pipeline.yml` that calls `test-suite.yml`

## Key Design Decisions

**Dual triggers:** `test-suite.yml` supports both `workflow_dispatch` (manual, with dropdowns) and `workflow_call` (called by the other workflows). This lets you run one suite on its own or as part of a pipeline.

**Judge mode dropdown:** Each workflow offers `simple` (default — fast, deterministic, no model) or `dual` (simple + the opt-in agent judge). The workflow sets `JUDGE_MODE` from this input; the runner is simple-only unless it reads `dual`.

## Environment Variables

The agent judge is an ACP client: it spawns an agent that owns its own model and auth,
so swapping models/vendors is configuration, not code. Set these via GitHub repository
variables/secrets (`Settings > Variables/Secrets > Actions`):

| Variable | Purpose | Example |
|----------|---------|---------|
| `JUDGE_MODE` | `simple` (default) or `dual` (opt in the agent judge) | `dual` |
| `JUDGE_AGENT` | Command launching the ACP agent (unset → the bundled Claude agent). Swap models/vendors here — config, not code. | `gemini-acp` |
| `CLAUDE_CODE_OAUTH_TOKEN` | Subscription token for the default Claude agent in CI (secret). No `ANTHROPIC_API_KEY` needed. | `(secret)` |

**Keyless by default:** the bundled Claude agent authenticates via `~/.claude` locally or `CLAUDE_CODE_OAUTH_TOKEN` in CI — the runner sets no API key and the model lives in the agent. To judge with a different model, point `JUDGE_AGENT` at that vendor's ACP agent command.
