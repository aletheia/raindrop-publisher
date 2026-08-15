# Write Published Files to the Local Filesystem

## ID
`US-012`

## Priority
Must have

## Epic
`EPIC-4: Publishing Targets & Exporters`

## Depends on
`US-009`

## Story
**As a** digital gardener,  
**I want to** write rendered files to a local directory using a path pattern,  
**so that** posts land in the right folder of my site or Obsidian vault.

---

## Acceptance Criteria

1. **Destination paths**
   - Given `destination` is a path pattern, when a file is written, then placeholders from the template engine are expanded (for example `{{ date }}`, `{{ slug }}`, `{{ collection }}`).
   - Given `mode: individual`, when files are written, then each item gets its own path and `slug` is `slugify(title)` plus a suffix of the raindrop id if two items would otherwise collide.
   - Given parent directories do not exist, when a file is written, then they are created.
   - Given `destination` resolves outside the configured output root (path traversal via `..`), when the path is built, then the process exits with a non-zero code and does not write the file.

2. **Filename safety**
   - Given a title contains characters that are illegal in filenames (`/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, `|`), when `slug` is built, then those characters are removed or replaced so the write succeeds.

3. **Conflicts**
   - Given `on_conflict` is omitted, when the target file already exists, then the existing file is left unchanged (`skip`).
   - Given `on_conflict: overwrite`, when the target exists, then it is replaced.
   - Given `on_conflict: skip`, when the target exists, then it is left unchanged and the summary counts the item as skipped.
   - Given `on_conflict: fail`, when the target exists, then the process exits with a non-zero code before changing that file.
   - Given `on_conflict` is any other value, when config is validated, then the process exits with a non-zero code.

4. **Dry run**
   - Given `--dry-run` or `preview` is used, when the exporter runs, then it prints the paths it would write and does not create or change files.

## Out of scope
- Writing to remote filesystems (S3, SFTP)
- Watching the vault for live reload
- Atomic write mechanics (see `US-019`)
