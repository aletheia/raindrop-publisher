# Run on a Schedule in GitHub Actions

## ID
`US-017`

## Priority
Should have

## Epic
`EPIC-5: CLI, Configuration & Workflow Automation`

## Depends on
`US-015`, `US-003`

## Story
**As a** DevOps user,  
**I want** a documented GitHub Actions workflow that runs the publisher on a schedule,  
**so that** I can publish without keeping a server online.

---

## Acceptance Criteria

1. **Example workflow**
   - Given the repository docs, when a user opens the example workflow, then `.github/workflows/raindrop-publish.example.yml` (or a path linked from the README) exists.
   - Given that workflow file, when it is read, then it includes a `schedule` cron trigger and a `workflow_dispatch` trigger.
   - Given that workflow file, when it is read, then the Raindrop token is referenced as a secret (for example `${{ secrets.RAINDROP_TOKEN }}`) and is not hard-coded.

2. **State across runs**
   - Given the example workflow, when it is read, then it shows one supported way to keep incremental state: committing the state file back to the repo, or saving and restoring it as an Actions cache/artifact.
   - Given a scheduled run uses incremental mode and the state file is restored, when `sync` runs, then only items newer than the restored watermark are published (`US-003`).

3. **Headless behavior**
   - Given the process has no TTY, when `sync` runs, then it does not prompt for input and writes logs to stdout/stderr only.
   - Given the run succeeds, when the process exits, then the exit code is `0`.
   - Given the run fails, when the process exits, then the exit code is non-zero so the workflow step fails.

4. **Secrets in CI logs**
   - Given GitHub Actions captures stdout/stderr, when the job runs, then the token and webhook secrets do not appear in the log (`US-001`, `US-014`).

## Out of scope
- Publishing a first-party GitHub Action to the Marketplace
- Support for GitLab CI, CircleCI, or Jenkins beyond “any runner that can execute the CLI”
