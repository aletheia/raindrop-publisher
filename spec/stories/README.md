# User Stories Index — `spec/stories`

This directory contains individual user stories for `raindrop-publisher`, formatted following standard Agile user story structure:
- **Title & ID**
- **Epic**
- **User Story Statement** (`As a... I want to... So that...`)
- **Acceptance Criteria**

---

## Stories by Epic

### Epic 1: Raindrop.io Integration & Data Extraction
- [`US-001`](US-001-authenticate-with-raindrop-api.md) — **Authenticate with Raindrop.io API**
- [`US-002`](US-002-fetch-bookmarks-from-collections.md) — **Fetch Bookmarks from Specific Collections**
- [`US-003`](US-003-incremental-sync.md) — **Incremental Synchronization**
- [`US-004`](US-004-fetch-highlights-and-tags.md) — **Fetch Highlights, Annotations, and Tags**
- [`US-005`](US-005-rate-limiting-and-backoff.md) — **Respect Raindrop API Rate Limits**

### Epic 2: Content Filtering, Sorting & Transformation
- [`US-006`](US-006-filter-bookmarks-by-rules.md) — **Filter Bookmarks by Rules**
- [`US-007`](US-007-sort-and-group-bookmarks.md) — **Sort and Group Bookmarks**
- [`US-008`](US-008-metadata-enrichment-and-url-cleaning.md) — **Metadata Enrichment and URL Cleaning**

### Epic 3: Template Engine & Formatting
- [`US-009`](US-009-markdown-frontmatter-templating.md) — **Markdown and Frontmatter Templating**
- [`US-010`](US-010-rss-atom-json-feed-generation.md) — **RSS, Atom, and JSON Feed Output**
- [`US-011`](US-011-html-email-digest-formatting.md) — **HTML and Email Digest Formatting**

### Epic 4: Publishing Targets & Exporters
- [`US-012`](US-012-local-filesystem-exporter.md) — **Local Filesystem Exporter**
- [`US-013`](US-013-git-auto-commit-push.md) — **Git Repository Auto-Commit & Push**
- [`US-014`](US-014-cms-and-webhook-publishing.md) — **CMS & Platform Webhook Publishing**

### Epic 5: CLI, Configuration & Workflow Automation
- [`US-015`](US-015-command-line-interface.md) — **Command Line Interface (CLI)**
- [`US-016`](US-016-structured-configuration.md) — **Structured Configuration File**
- [`US-017`](US-017-github-actions-automation.md) — **GitHub Actions and CI/CD Automation**

### Epic 6: Reliability, Error Handling & Diagnostics
- [`US-018`](US-018-structured-logging-and-metrics.md) — **Structured Logging and Metrics Audit Trail**
- [`US-019`](US-019-atomic-writes-and-state-integrity.md) — **Atomic Writes and State Corruption Prevention**
