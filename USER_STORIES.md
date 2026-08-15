# Product specification — raindrop-publisher

Individual stories live in [`spec/stories`](spec/stories/README.md). That folder is the source of truth for wording, acceptance criteria, dependencies, and scope. This file is the product overview.

## 1. Vision

`raindrop-publisher` fetches bookmarks, highlights, and tags from [Raindrop.io](https://raindrop.io), filters and formats them, and publishes the result to local files, feeds, Git, webhooks, or Ghost.

## 2. Personas

| Persona | Role | Goal |
|---|---|---|
| Alex | Content curator / blogger | Publish a weekly link digest to Hugo, Astro, 11ty, or Ghost |
| Taylor | Knowledge worker | Sync bookmarks and highlights into a Markdown / Obsidian vault |
| Sam | Developer / DevOps | Run the job from a CLI or GitHub Actions with a config file |
| Jordan | Community manager | Announce new links to Slack, Discord, or another webhook |

## 3. Epics

| Epic | Title | What it covers |
|---|---|---|
| EPIC-1 | Raindrop.io integration | Auth, collection fetch, pagination, incremental sync, highlights, rate limits |
| EPIC-2 | Filter and transform | Tags, types, importance, sort, group, URL cleaning |
| EPIC-3 | Templates and formats | Markdown + frontmatter, RSS / Atom / JSON Feed, HTML digest |
| EPIC-4 | Publishers | Filesystem, Git, webhooks, Ghost |
| EPIC-5 | CLI and automation | Commands, YAML/JSON config, GitHub Actions |
| EPIC-6 | Reliability | Logs, summaries, atomic writes, state integrity |

## 4. Priority (MoSCoW)

### Must have (MVP)

A first useful release can authenticate, pull one or more collections, filter, render Markdown, write files, and remember the last successful sync.

- [US-001](spec/stories/US-001-authenticate-with-raindrop-api.md) Authenticate
- [US-002](spec/stories/US-002-fetch-bookmarks-from-collections.md) Fetch collections
- [US-003](spec/stories/US-003-incremental-sync.md) Incremental sync
- [US-006](spec/stories/US-006-filter-bookmarks-by-rules.md) Filter
- [US-007](spec/stories/US-007-sort-and-group-bookmarks.md) Sort and group
- [US-009](spec/stories/US-009-markdown-frontmatter-templating.md) Markdown templates
- [US-012](spec/stories/US-012-local-filesystem-exporter.md) Filesystem output
- [US-015](spec/stories/US-015-command-line-interface.md) CLI
- [US-016](spec/stories/US-016-structured-configuration.md) Config file
- [US-018](spec/stories/US-018-structured-logging-and-metrics.md) Logging
- [US-019](spec/stories/US-019-atomic-writes-and-state-integrity.md) Atomic writes

### Should have

- [US-004](spec/stories/US-004-fetch-highlights-and-tags.md) Highlights and tags
- [US-005](spec/stories/US-005-rate-limiting-and-backoff.md) Rate limits
- [US-008](spec/stories/US-008-metadata-enrichment-and-url-cleaning.md) URL cleaning
- [US-010](spec/stories/US-010-rss-atom-json-feed-generation.md) Feeds
- [US-013](spec/stories/US-013-git-auto-commit-push.md) Git commit/push
- [US-014](spec/stories/US-014-webhook-publishing.md) Webhooks
- [US-017](spec/stories/US-017-github-actions-automation.md) GitHub Actions
- [US-020](spec/stories/US-020-ghost-cms-publishing.md) Ghost

### Could have

- [US-011](spec/stories/US-011-html-email-digest-formatting.md) HTML email digest
- Social posts (Mastodon, Bluesky) — no story yet
- Writing a `#published` tag back to Raindrop — no story yet

## 5. Sample config

```yaml
version: "1"

auth:
  token: "${RAINDROP_TOKEN}"

source:
  collections:
    - name: "Articles"
      id: 123456
      include_children: false
  sync:
    mode: incremental # incremental | full
    state_file: ".raindrop-publisher-state.json"

filters:
  include_tags: ["publish", "newsletter"]
  exclude_tags: ["private", "draft"]
  important_only: false
  types: ["link", "article"]
  query: ""

transform:
  clean_urls: true
  sort_by: created_desc
  group_by: tag
  limit: 50

outputs:
  - type: markdown
    mode: digest # digest | individual
    template: "./templates/weekly-digest.md.hbs"
    destination: "./content/posts/digest-{{ date }}.md"
    on_conflict: overwrite

  - type: feed
    format: rss # rss | atom | json
    destination: "./dist/feed.xml"
    feed_metadata:
      title: "My curated links"
      description: "Weekly bookmarks from Raindrop.io"
      link: "https://example.com"

  - type: webhook
    url: "${DISCORD_WEBHOOK_URL}"
    mode: item
```
