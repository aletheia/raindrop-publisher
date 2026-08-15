# raindrop-publisher

`raindrop-publisher` is an automated publishing and syndication utility to extract, curate, transform, and publish bookmarks, collections, highlights, and annotations from [Raindrop.io](https://raindrop.io) to static site generators, markdown knowledge vaults (Obsidian), feeds (RSS/Atom/JSON), CMS platforms, and webhooks.

## Documentation

- **[User stories](spec/stories/README.md)** — one file per story: title, `As a … I want to … so that …`, and testable acceptance criteria. This is the source of truth.
- **[Product specification](USER_STORIES.md)** — vision, personas, epics, priority, and a sample config.

## Key Features Planned

- **Raindrop.io Integration**: Secure API token authentication, collection extraction, tag/highlight retrieval, rate limit handling, and incremental sync tracking.
- **Rules & Transformation Engine**: Granular filtering by tags/collections/dates, URL cleaning, sorting, grouping, and metadata enrichment.
- **Flexible Template Engine**: Markdown, MDX, HTML, RSS 2.0, Atom 1.0, and JSON Feed rendering with custom template support.
- **Multi-target Exporters**: Local filesystem (Obsidian/Hugo/Astro/11ty), Git commit/push automation, CMS API publishing (Ghost), and webhooks.
- **Developer-first CLI & Automation**: Structured YAML configuration, dry-run preview modes, CI/CD and GitHub Actions ready.
