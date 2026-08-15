# User Story: Markdown and Frontmatter Templating

## ID
`US-009`

## Epic
`EPIC-3: Template Engine & Formatting`

## Story
**As a** static site generator or Obsidian user,  
**I want to** format bookmarks into Markdown files using customizable templates with YAML frontmatter,  
**So that** I can seamlessly publish posts to Hugo, Astro, Jekyll, 11ty, or an Obsidian vault.

---

## Acceptance Criteria

1. **Template Engine Support**:
   - The system must provide a flexible templating engine (e.g. Jinja2 / Liquid / Nunjucks / Handlebars).
   - The template context must include: `title`, `url`, `excerpt`, `note`, `tags`, `cover`, `highlights`, `created`, `domain`, `collection`, `type`, and formatted date variables.

2. **Custom Templates & Built-ins**:
   - The system must provide built-in default templates for digest files and individual bookmark files.
   - The system must allow users to specify custom template files via `template: "path/to/template.md.j2"`.

3. **Template Helper Filters**:
   - The system must expose helper filters such as `date_format`, `slugify`, `truncate`, `join`, and `default`.

4. **Modes**:
   - The system must support `mode: "digest"` (compiling multiple bookmarks into a single post file).
   - The system must support `mode: "individual"` (creating one separate markdown file per bookmark).
