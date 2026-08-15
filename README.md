# raindrop-publisher

`raindrop-publisher` is an automated publishing and syndication utility to extract, curate, transform, and publish bookmarks, collections, highlights, and annotations from [Raindrop.io](https://raindrop.io) to static site generators, markdown knowledge vaults (Obsidian), feeds (RSS/Atom/JSON), CMS platforms, and webhooks.

## Documentation & Specifications

- **[User Stories Index (`spec/stories`)](spec/stories/README.md)**: Individual modular user stories adhering to the standard story format (`As a... I want to... So that...` with explicit Acceptance Criteria).
- **[Complete Specification Document](USER_STORIES.md)**: Comprehensive product requirements, persona analysis, epic breakdowns, MoSCoW prioritization, and sample configuration blueprint.

## Key Features Planned

- **Raindrop.io Integration**: Secure API token authentication, collection extraction, tag/highlight retrieval, rate limit handling, and incremental sync tracking.
- **Rules & Transformation Engine**: Granular filtering by tags/collections/dates, URL cleaning, sorting, grouping, and metadata enrichment.
- **Flexible Template Engine**: Markdown, MDX, HTML, RSS 2.0, Atom 1.0, and JSON Feed rendering with custom template support.
- **Multi-target Exporters**: Local filesystem (Obsidian/Hugo/Astro/11ty), Git commit/push automation, CMS API publishing (Ghost), and webhooks.
- **Developer-first CLI & Automation**: Structured YAML configuration, dry-run preview modes, CI/CD and GitHub Actions ready.
