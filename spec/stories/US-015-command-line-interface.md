# Run the Publisher from a Command-Line Interface

## ID
`US-015`

## Priority
Must have

## Epic
`EPIC-5: CLI, Configuration & Workflow Automation`

## Depends on
`US-016`

## Story
**As a** developer,  
**I want** a CLI with `init`, `sync`, `preview`, and `validate`,  
**so that** I can set up, test, and run publishing from a terminal or CI script.

---

## Acceptance Criteria

1. **Subcommands**
   - Given `init` is run and no config exists, when it completes, then it writes `raindrop-publisher.yaml` and a sample digest template, then exits 0.
   - Given `init` is run and the config already exists, when `--force` is absent, then it exits with a non-zero code and does not overwrite the file.
   - Given `sync` is run with a valid config and token, when it completes successfully, then it fetches, filters, renders, and publishes, then exits 0.
   - Given `preview` is run, when it completes, then it fetches and renders the same way as `sync` but writes no publisher side effects (no files, git, webhooks, or state updates) and prints the rendered result or destination paths.
   - Given `sync --dry-run` is run, when it completes, then it behaves the same as `preview`.
   - Given `validate` is run, when the config and token are valid, then it checks schema, expands env vars, compiles templates, and calls `GET /rest/v1/user`, then exits 0 without publishing.

2. **Global flags**
   - Given `--config <path>` is passed, when any subcommand runs, then that file is loaded.
   - Given `--token`, `--since`, `--full-sync`, `--log-level`, `--log-format`, `--verbose`, or `--quiet` is passed, when `sync` or `preview` runs, then those flags override the equivalent config values.
   - Given `--verbose` is passed, when logs are written, then the level is `debug`.
   - Given `--quiet` is passed, when logs are written, then the level is `warn`.
   - Given `--help` or `--version` is passed, when the process runs, then it prints help or the version and exits 0 without requiring a token.

3. **Errors**
   - Given an unknown subcommand or flag is passed, when the process starts, then it exits with a non-zero code and prints a short usage hint.
   - Given a subcommand fails, when the process exits, then the exit code is non-zero.

## Out of scope
- An interactive TUI
- A daemon or long-running watch mode
