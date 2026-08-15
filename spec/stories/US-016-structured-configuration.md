# User Story: Structured Configuration File

## ID
`US-016`

## Epic
`EPIC-5: CLI, Configuration & Workflow Automation`

## Story
**As a** user or system administrator,  
**I want to** configure all publisher settings via a single YAML/JSON configuration file with environment variable expansion,  
**So that** I can easily manage, version control, and customize my publishing workflows.

---

## Acceptance Criteria

1. **Config File Discovery**:
   - The system must automatically detect `raindrop-publisher.yaml`, `raindrop-publisher.yml`, or `raindrop-publisher.json` in the current working directory.
   - Custom config paths specified via `--config` must be loaded correctly.

2. **Environment Variable Expansion**:
   - The system must support syntax like `${RAINDROP_TOKEN}` or `${ENV_VAR_NAME}` within the configuration file for secrets and dynamic values.

3. **Schema Validation**:
   - The configuration file must be validated against a strict schema on load.
   - The system must provide human-readable error messages pointing out invalid keys, incorrect data types, or missing required fields.
