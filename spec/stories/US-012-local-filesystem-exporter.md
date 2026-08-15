# User Story: Local Filesystem Exporter

## ID
`US-012`

## Epic
`EPIC-4: Publishing Targets & Exporters`

## Story
**As an** author or digital gardener,  
**I want to** write rendered files to configurable local filesystem paths with custom filename patterns,  
**So that** generated posts and notes are placed in the correct directories for my site or vault.

---

## Acceptance Criteria

1. **Dynamic Path Templating**:
   - The system must support dynamic filename and directory patterns using variables (e.g., `./posts/{{ date | date_format('%Y-%m-%d') }}-{{ slug }}.md` or `./vault/Raindrop/{{ collection }}/{{ title | slugify }}.md`).
   - The system must automatically create parent directories if they do not exist.

2. **Conflict Resolution Strategy**:
   - The system must support configurable conflict strategies when an output file already exists:
     - `overwrite`: Overwrite existing file.
     - `skip`: Keep existing file without modification.
     - `fail`: Stop execution and raise an error.

3. **Atomic File Writes**:
   - The system must write outputs to temporary files before atomically moving them to their target location.
