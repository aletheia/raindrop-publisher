# Configure the Publisher with a YAML or JSON File

## ID
`US-016`

## Priority
Must have

## Epic
`EPIC-5: CLI, Configuration & Workflow Automation`

## Depends on
None

## Story
**As a** publisher,  
**I want** one config file for sources, filters, templates, and outputs,  
**so that** I can version the workflow and keep secrets out of the file.

---

## Acceptance Criteria

1. **Discovery**
   - Given `--config` is passed, when the app starts, then only that path is loaded.
   - Given `--config` is omitted, when the app starts, then it loads the first file that exists in the current working directory in this order: `raindrop-publisher.yaml`, `raindrop-publisher.yml`, `raindrop-publisher.json`.
   - Given none of those files exist and `--config` was not passed, when `sync`, `preview`, or `validate` runs, then the process exits with a non-zero code and names the paths it looked for.

2. **Environment variables**
   - Given a value contains `${NAME}`, when the file is loaded, then it is replaced with the value of environment variable `NAME`.
   - Given `${NAME}` is referenced and `NAME` is unset or empty, when the file is loaded, then the process exits with a non-zero code and names `NAME`.
   - Given a value must contain a literal `${`, when the file is loaded, then `$${` is treated as an escaped `${`.

3. **Paths and schema**
   - Given a relative path appears in the config (`template`, `destination`, `state_file`), when it is resolved, then it is resolved against the directory that contains the config file.
   - Given a required field is missing or a field has the wrong type, when the file is loaded, then the process exits with a non-zero code and the message includes the field path (for example `outputs[0].destination`).
   - Given an unknown top-level or nested key is present, when the file is loaded, then the process exits with a non-zero code and names the unknown key (strict schema).
   - Given the file is YAML, when it is loaded, then comments are allowed.

4. **Minimum valid file**
   - Given a config contains `auth` (or relies on `RAINDROP_TOKEN`), at least one `source.collections` entry, and at least one `outputs` entry, when `validate` runs, then schema validation passes.

## Out of scope
- Remote config (HTTP, etcd)
- Encrypting the file at rest
