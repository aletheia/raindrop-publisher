# User Story: Command Line Interface (CLI)

## ID
`US-015`

## Epic
`EPIC-5: CLI, Configuration & Workflow Automation`

## Story
**As a** developer or terminal user,  
**I want** a clear and comprehensive set of CLI subcommands and flags,  
**So that** I can initialize projects, run sync jobs, preview changes, and validate configurations directly from the terminal.

---

## Acceptance Criteria

1. **Subcommands**:
   - `raindrop-publisher init`: Generates a starter configuration file and sample template.
   - `raindrop-publisher sync`: Executes the full fetch-transform-publish pipeline.
   - `raindrop-publisher preview` / `--dry-run`: Fetches data, renders templates, and outputs the result to stdout or preview directory without modifying state or remote targets.
   - `raindrop-publisher validate`: Validates configuration syntax, tests template compilation, and checks API credentials.

2. **Global Flags**:
   - `--config <path>`: Specifies path to configuration file (default: `./raindrop-publisher.yaml`).
   - `--verbose` / `--quiet`: Adjusts output verbosity level.
   - `--version`: Displays version information.
   - `--help`: Displays comprehensive CLI usage and documentation.
