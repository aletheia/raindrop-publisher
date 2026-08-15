# User Stories Specification — raindrop-publisher

## 1. Project Overview & Product Vision

`raindrop-publisher` is an automated publishing and syndication tool designed to export, curate, format, and publish bookmarks, collections, highlights, and annotations from [Raindrop.io](https://raindrop.io) to various publishing targets (static site generators, blogs, newsletters, RSS/Atom feeds, markdown vaults like Obsidian, and social media).

### Target Personas
1. **Persona A: Content Curator / Blogger ("Alex")** — Wants to periodically publish a weekly curated link digest or bookmarks section to their blog (e.g. Hugo, Astro, 11ty, Ghost, WordPress, Substack) with custom descriptions, tags, and thumbnails.
2. **Persona B: PKM / Knowledge Worker ("Taylor")** — Wants automatic, lossless synchronization of Raindrop bookmarks and highlights into local Markdown / Obsidian vault or digital garden.
3. **Persona C: Developer / DevOps Automator ("Sam")** — Wants a flexible CLI tool and GitHub Actions / cron-friendly automation runner with configuration files, template engines, caching, and multi-destination dispatch.
4. **Persona D: Team / Community Manager ("Jordan")** — Wants to share curated resources to team channels (Slack/Discord/Webhook) or auto-generate email newsletters from shared team collections.

---

## 2. Epics & Story Map Overview

| Epic ID | Epic Title | Description |
|---|---|---|
| **EPIC-1** | **Raindrop.io Integration & Data Extraction** | Authentication, API querying, pagination, rate-limiting, incremental sync, and caching of collections, bookmarks, tags, and highlights. |
| **EPIC-2** | **Content Filtering, Sorting & Transformation** | Rules engine for filtering by tags, collections, date ranges, content types, sorting, metadata enrichment, and deduplication. |
| **EPIC-3** | **Template Engine & Formatting** | Jinja/Liquid/Handlebars template rendering for custom output formats (Markdown, MDX, HTML, JSON, RSS/Atom, Plain Text). |
| **EPIC-4** | **Publishing Targets & Exporters** | Multi-channel publishing integrations: File System (Obsidian, SSGs), Git repositories, CMS APIs (Ghost, WordPress, DEV.to, Hashnode), and Webhooks/Feeds. |
| **EPIC-5** | **CLI, Configuration & Workflow Automation** | Command-line interface, configuration file management, environment variable handling, dry-run mode, and CI/CD automation support (GitHub Actions, cron). |
| **EPIC-6** | **Reliability, Error Handling & Diagnostics** | Robust error handling, sync state persistence, retry strategies, verbose logging, and health check validation. |

---

## 3. Detailed User Stories & Acceptance Criteria

### Epic 1: Raindrop.io Integration & Data Extraction

#### US-1.1: Authenticate with Raindrop.io API
- **User Story:** As a developer or user, I want to securely authenticate with Raindrop.io using an API Token (Test Token or OAuth2 token) so that the publisher can access my private and public bookmarks.
- **Priority:** High (Must-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Supports passing the API token via `RAINDROP_TOKEN` environment variable or `--token` CLI parameter or `config.yaml`.
  - [ ] Validates the token against the `/rest/v1/user` endpoint on startup and reports clear authentication errors if invalid or expired.
  - [ ] Never logs or prints sensitive token strings in plain text during standard or debug logging.

#### US-1.2: Fetch Bookmarks from Specific Collections
- **User Story:** As a content curator, I want to fetch bookmarks from specific Raindrop collection IDs, system collections (e.g. `0` for All, `-1` for Unsorted, `-99` for Trash), or collection names so that I only pull relevant bookmarks.
- **Priority:** High (Must-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Can specify collection IDs or resolve collection names to IDs automatically via API lookup.
  - [ ] Supports querying child/nested collections recursively if configured (`include_children: true`).
  - [ ] Handles pagination automatically when collections contain more items than the single-page API limit (50 items per page).

#### US-1.3: Incremental Sync and Timestamp Tracking
- **User Story:** As an automated publisher, I want the tool to only fetch bookmarks created or modified since the last successful sync run, so that I avoid duplicate publications and unnecessary API usage.
- **Priority:** High (Must-Have)
- **Estimate:** 5 Story Points
- **Acceptance Criteria:**
  - [ ] Maintains a local state store (`.raindrop-publisher-state.json` or database) recording the timestamp and ID of the latest processed bookmark per collection.
  - [ ] Accepts a `--since` / `--full-sync` flag to override incremental sync and force a full pull.
  - [ ] Accurately filters items by `lastUpdate` or `created` timestamps from the Raindrop API.

#### US-1.4: Fetch Highlights, Annotations, and Tags
- **User Story:** As a PKM user, I want to fetch highlights, notes, and tags associated with each bookmark so that my exported notes contain rich contextual thoughts and quotes.
- **Priority:** Medium (Should-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Fetches highlights for bookmarks using `/rest/v1/highlights/{raindrop_id}` or embedded highlight objects.
  - [ ] Exposes highlight metadata including highlighted text, highlight color, note/annotation text, and created timestamp in the data context.
  - [ ] Exposes tags as an array of strings in the data context.

#### US-1.5: Rate Limit Handling and Backoff
- **User Story:** As an automated runner, I want the client to respect Raindrop API rate limits (120 requests/minute) and back off gracefully when throttled so that sync jobs don't crash.
- **Priority:** Medium (Should-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Inspects `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` headers from Raindrop API responses.
  - [ ] Automatically sleeps/retries with exponential backoff when an HTTP 429 status code is received.
  - [ ] Emits a warning log message when approaching rate limits.

---

### Epic 2: Content Filtering, Sorting & Transformation

#### US-2.1: Filter Bookmarks by Tags, Importance, or Types
- **User Story:** As a curator, I want to filter bookmarks using rules (e.g., must have tag `#publish`, must be starred/favorited, or must be `link`/`article`/`video`/`document`) so that draft or personal items are excluded.
- **Priority:** High (Must-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Supports filter configuration rules: `include_tags: [...]`, `exclude_tags: [...]`, `important_only: true|false`, `types: [link, article, video, image, document]`.
  - [ ] Supports Raindrop search query syntax (e.g., `word`, `#tag`, `match:title`, `created:2026-08`).
  - [ ] Correctly evaluates combined Boolean conditions (`AND` / `OR` filters).

#### US-2.2: Sort and Group Bookmarks
- **User Story:** As a blogger creating a weekly digest, I want to sort bookmarks by creation date, title, or domain, and group them by tag, collection, or date so that the published post is well-structured.
- **Priority:** High (Must-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Supports sorting options: `created_asc`, `created_desc`, `title_asc`, `score_desc`, `domain_asc`.
  - [ ] Supports grouping by `tag`, `domain`, `collection`, `type`, or `date` (e.g. by day or month).
  - [ ] Allows setting maximum item limits per group or per run (e.g., `limit: 20`).

#### US-2.3: Metadata Enrichment & URL Normalization
- **User Story:** As a publisher, I want URLs to be cleaned (stripping UTM parameters and tracking query strings) and open-graph metadata extracted if missing so that published links are clean and informative.
- **Priority:** Medium (Should-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Strips tracking parameters (`utm_*`, `ref`, `fbclid`, `gclid`, etc.) when `clean_urls: true` is configured.
  - [ ] Resolves domain name, favicon URL, and covers for each item.
  - [ ] Handles fallback values for missing titles, excerpts, or cover images.

---

### Epic 3: Template Engine & Formatting

#### US-3.1: Configurable Markdown / Frontmatter Templating
- **User Story:** As an SSG (Hugo/Astro/Jekyll) user, I want to use customizable templates (Jinja2 / Nunjucks / Liquid / Handlebars) to format bookmarks into Markdown files with YAML frontmatter.
- **Priority:** High (Must-Have)
- **Estimate:** 5 Story Points
- **Acceptance Criteria:**
  - [ ] Provides built-in default templates for single-file digests and individual bookmark pages.
  - [ ] Allows users to specify custom template file paths (`template: ./templates/weekly-digest.md.j2`).
  - [ ] Template context includes all bookmark fields: `title`, `url`, `excerpt`, `note`, `tags`, `cover`, `highlights`, `created`, `domain`, `collection`.
  - [ ] Exposes helper filters (e.g. `date_format`, `slugify`, `truncate`, `join_tags`).

#### US-3.2: RSS / Atom / JSON Feed Output Generation
- **User Story:** As a feed curator, I want to render processed bookmarks into standard RSS 2.0, Atom 1.0, or JSON Feed formats so that readers can subscribe directly to my curated links.
- **Priority:** Medium (Should-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Generates valid RSS 2.0 (`.xml`), Atom 1.0 (`.xml`), and JSON Feed (`.json`) files according to web feed specifications.
  - [ ] Includes feed-level metadata (title, link, description, language, lastBuildDate).
  - [ ] Each feed item contains title, link, guid, pubDate, description/content:encoded, and enclosure/media if cover image exists.

#### US-3.3: HTML / Digest Email Formatting
- **User Story:** As a newsletter author, I want to render bookmarks into styled HTML suitable for copy-pasting or sending via email/newsletter platforms (Substack, Buttondown, Mailchimp).
- **Priority:** Low (Nice-to-Have)
- **Estimate:** 2 Story Points
- **Acceptance Criteria:**
  - [ ] Includes a responsive, clean HTML email digest template.
  - [ ] Inlines CSS or provides email-safe markup.
  - [ ] Generates clean link cards with domain badges and cover thumbnails.

---

### Epic 4: Publishing Targets & Exporters

#### US-4.1: Local Filesystem Output (Vaults / Static Sites)
- **User Story:** As a digital gardener or Obsidian user, I want to export rendered files to a target directory structure (e.g., one file per bookmark or one consolidated digest file per week/month) with customizable filename patterns.
- **Priority:** High (Must-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Writes files to specified `output_dir` (e.g. `./content/bookmarks/` or `./ObsidianVault/Raindrop/`).
  - [ ] Supports dynamic filename path formatting, e.g., `{{ date | date_format('%Y-%m-%d') }}-{{ slug }}.md` or `digests/week-{{ week_number }}-{{ year }}.md`.
  - [ ] Respects overwrite vs. skip vs. append modes (`on_conflict: overwrite|skip|fail`).

#### US-4.2: Git Direct Commit & Push
- **User Story:** As a CI/CD user, I want raindrop-publisher to automatically commit new and updated markdown files and push them to a Git repository branch.
- **Priority:** Medium (Should-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Supports configuring Git author name, email, commit message template, and target branch.
  - [ ] Only commits when new changes exist (no empty commits).
  - [ ] Authenticates via SSH key or HTTPS token.

#### US-4.3: CMS & Platform Webhook Publishing (Ghost, Webhook, Discord/Slack)
- **User Story:** As a community creator, I want to send newly curated bookmarks to a generic HTTP webhook or CMS API (e.g., Ghost Admin API, Slack Webhook, Discord Webhook) as soon as they are synced.
- **Priority:** Medium (Should-Have)
- **Estimate:** 5 Story Points
- **Acceptance Criteria:**
  - [ ] Supports HTTP POST webhook exporter with customizable JSON payload templates and headers.
  - [ ] Supports Ghost API draft/published post creation.
  - [ ] Includes retry logic and status reporting for failed HTTP deliveries.

---

### Epic 5: CLI, Configuration & Workflow Automation

#### US-5.1: CLI Commands and Options
- **User Story:** As a developer, I want an intuitive CLI with subcommands (`sync`, `export`, `preview`, `config validate`, `init`) and flags so that I can easily control and test the publication process.
- **Priority:** High (Must-Have)
- **Estimate:** 5 Story Points
- **Acceptance Criteria:**
  - [ ] `raindrop-publisher init`: Generates a starter `raindrop-publisher.yaml` configuration file and template.
  - [ ] `raindrop-publisher sync`: Executes the full fetch-transform-publish pipeline.
  - [ ] `raindrop-publisher preview` / `--dry-run`: Fetches and renders templates to stdout or preview directory without modifying state or pushing to external targets.
  - [ ] `raindrop-publisher validate`: Validates configuration syntax and tests API connectivity.
  - [ ] Provides `--version`, `--help`, and `--verbose`/`--quiet` flags.

#### US-5.2: Structured YAML/JSON Configuration File
- **User Story:** As a user, I want a single readable YAML or JSON configuration file to specify credentials, collections, filters, templates, and publishing targets.
- **Priority:** High (Must-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Supports loading `raindrop-publisher.yaml`, `raindrop-publisher.yml`, or custom file via `--config path/to/config.yaml`.
  - [ ] Supports environment variable substitution inside the config file (e.g. `${RAINDROP_TOKEN}`).
  - [ ] Validates schema with helpful error messages highlighting invalid keys or missing required fields.

#### US-5.3: GitHub Actions Ready Automation
- **User Story:** As a DevOps practitioner, I want pre-built GitHub Actions workflow templates or Docker images so that I can schedule raindrop-publisher to run on a cron trigger (e.g., daily/weekly) with zero server maintenance.
- **Priority:** Medium (Should-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Provides documented GitHub Action workflow example (`.github/workflows/raindrop-publish.yml`).
  - [ ] Runs smoothly in headless container/CI environments with non-zero exit codes on failure.
  - [ ] Supports saving/restoring sync state cache artifact in GitHub Actions.

---

### Epic 6: Reliability, Error Handling & Diagnostics

#### US-6.1: Detailed Logging and Audit Trail
- **User Story:** As an operator, I want structured logs (JSON or standard text format) with levels (`DEBUG`, `INFO`, `WARN`, `ERROR`) and run summary metrics so that I can monitor sync execution.
- **Priority:** High (Must-Have)
- **Estimate:** 2 Story Points
- **Acceptance Criteria:**
  - [ ] Emits formatted logs indicating number of bookmarks fetched, filtered, rendered, and published.
  - [ ] Supports `--log-level=debug|info|warn|error` and `--log-format=text|json`.
  - [ ] Generates a summary at end of run (e.g., `Fetched: 42, Published: 10, Skipped: 32, Errors: 0, Duration: 1.4s`).

#### US-6.2: State Corruption Prevention and Atomic Writes
- **User Story:** As a system administrator, I want state updates and file outputs to be written atomically so that unexpected process terminations or crashes do not leave corrupted files or lost bookmarks.
- **Priority:** High (Must-Have)
- **Estimate:** 3 Story Points
- **Acceptance Criteria:**
  - [ ] Writes state and output files to temporary files first before atomically renaming/moving them to final destination.
  - [ ] Backs up previous state file on run start (`.state.json.bak`).
  - [ ] If an exporter fails midway, uncommitted state is not marked as completed.

---

## 4. Prioritization Matrix (MoSCoW)

### Must Have (MVP)
- US-1.1: Authenticate with Raindrop.io API
- US-1.2: Fetch Bookmarks from Specific Collections
- US-1.3: Incremental Sync and Timestamp Tracking
- US-2.1: Filter Bookmarks by Tags, Importance, or Types
- US-2.2: Sort and Group Bookmarks
- US-3.1: Configurable Markdown / Frontmatter Templating
- US-4.1: Local Filesystem Output (Vaults / Static Sites)
- US-5.1: CLI Commands and Options
- US-5.2: Structured YAML/JSON Configuration File
- US-6.1: Detailed Logging and Audit Trail
- US-6.2: State Corruption Prevention and Atomic Writes

### Should Have (Post-MVP / v1.1)
- US-1.4: Fetch Highlights, Annotations, and Tags
- US-1.5: Rate Limit Handling and Backoff
- US-2.3: Metadata Enrichment & URL Normalization
- US-3.2: RSS / Atom / JSON Feed Output Generation
- US-4.2: Git Direct Commit & Push
- US-4.3: CMS & Platform Webhook Publishing (Ghost, Webhook)
- US-5.3: GitHub Actions Ready Automation

### Nice to Have (Future Enhancements / v1.2+)
- US-3.3: HTML / Digest Email Formatting
- Social Media Auto-sharing (Mastodon, Bluesky, Twitter/X)
- AI-assisted Auto-Summarization & Auto-Categorization
- Bi-directional sync / marking raindrops as processed in Raindrop.io (e.g., adding `#published` tag back)

---

## 5. Sample Configuration Blueprint (`raindrop-publisher.yaml`)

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
    mode: "incremental" # incremental | full
    state_file: ".raindrop-state.json"

filters:
  include_tags: ["publish", "newsletter"]
  exclude_tags: ["private", "draft"]
  important_only: false
  types: ["link", "article"]
  since: "last_sync" # or ISO date string

transform:
  clean_urls: true
  sort_by: "created_desc"
  group_by: "tag"
  limit: 50

outputs:
  - type: "markdown"
    mode: "digest" # digest (single file) | individual (one file per bookmark)
    template: "./templates/weekly-digest.md.j2"
    destination: "./content/posts/digest-{{ now | date('%Y-%W') }}.md"
    on_conflict: "overwrite"

  - type: "feed"
    format: "rss" # rss | atom | json
    destination: "./dist/feed.xml"
    feed_metadata:
      title: "My Curated Links"
      description: "Weekly bookmarks curated from Raindrop.io"
      link: "https://example.com"

  - type: "webhook"
    url: "${DISCORD_WEBHOOK_URL}"
    enabled: false
```
