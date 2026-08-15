# Render Bookmarks as Markdown with YAML Frontmatter

## ID
`US-009`

## Priority
Must have

## Epic
`EPIC-3: Template Engine & Formatting`

## Depends on
`US-007`, `US-016`

## Story
**As a** static-site or Obsidian user,  
**I want to** render bookmarks through a Markdown template with YAML frontmatter,  
**so that** I can drop the files into Hugo, Astro, Jekyll, 11ty, or a vault without hand-editing.

---

## Acceptance Criteria

1. **Engine**
   - Given templates are rendered, when the app starts, then it uses one documented engine with `{{ }}` / `{{# }}` syntax (Handlebars or equivalent) and that engine is named in the README.
   - Given a custom `template` path is set, when render starts, then that file is used.
   - Given `template` is omitted, when render starts, then the built-in digest template is used for `mode: digest` and the built-in item template is used for `mode: individual`.
   - Given the template file is missing, when render starts, then the process exits with a non-zero code and prints the resolved path.
   - Given the template has a syntax error, when render starts, then the process exits with a non-zero code and the message includes the file path and line number when the engine provides one.

2. **Modes**
   - Given `mode: digest`, when render runs, then one document is produced and the context includes `items` (sorted list), `generated_at` (UTC ISO-8601), and `groups` when grouping is enabled.
   - Given `mode: individual`, when render runs, then one document is produced per item and the context includes `item` plus `generated_at`.
   - Given `mode` is omitted, when config is validated, then it defaults to `digest`.
   - Given `mode` is any other value, when config is validated, then the process exits with a non-zero code.

3. **Context fields**
   - Given an item is rendered, when the template context is built, then these fields are present: `id`, `title`, `url`, `excerpt`, `note`, `tags`, `cover`, `highlights`, `created`, `lastUpdate`, `domain`, `collection` (`id` and `title`), and `type`.
   - Given helpers are used, when a template calls them, then `date_format`, `slugify`, `truncate`, `join`, and `default` are available and documented.

4. **Frontmatter**
   - Given the built-in templates run, when a file is written, then it starts with a YAML frontmatter block delimited by `---` and that YAML parses with a standard YAML parser.
   - Given a tag or title contains a colon or quote, when frontmatter is emitted, then the value is quoted or escaped so the YAML remains valid.

## Out of scope
- Compiling MDX or React
- Multiple template engines in one run
- A visual template editor
