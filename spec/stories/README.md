# User stories

Each file in this folder is one story. The format is the same everywhere:

- **Title**
- **ID, priority, epic, depends on**
- **Story** — `As a … I want to … so that …`
- **Acceptance criteria** — testable Given / When / Then statements
- **Out of scope** — explicit boundaries so the story stays small

`spec/stories` is the source of truth. `USER_STORIES.md` keeps the product vision, personas, epic map, and sample config.

---

## How to read priority

| Priority | Meaning |
|---|---|
| Must have | Required for an MVP that can fetch, filter, render, and write files |
| Should have | Expected soon after MVP; the tool is usable without it |
| Could have | Nice to have; do not block MVP |

---

## Stories by epic

### Epic 1: Raindrop.io integration and data extraction

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-001](US-001-authenticate-with-raindrop-api.md) | Authenticate with Raindrop.io API | Must have | — |
| [US-002](US-002-fetch-bookmarks-from-collections.md) | Fetch bookmarks from configured collections | Must have | US-001 |
| [US-003](US-003-incremental-sync.md) | Sync only bookmarks changed since the last successful run | Must have | US-002 |
| [US-004](US-004-fetch-highlights-and-tags.md) | Include highlights, notes, and tags with each bookmark | Should have | US-002 |
| [US-005](US-005-rate-limiting-and-backoff.md) | Back off when Raindrop rate-limits requests | Should have | US-001 |

### Epic 2: Content filtering, sorting, and transformation

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-006](US-006-filter-bookmarks-by-rules.md) | Filter bookmarks before publishing | Must have | US-002 |
| [US-007](US-007-sort-and-group-bookmarks.md) | Sort and group bookmarks for a digest | Must have | US-006 |
| [US-008](US-008-metadata-enrichment-and-url-cleaning.md) | Clean tracking parameters and fill missing link metadata | Should have | US-002 |

### Epic 3: Template engine and formatting

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-009](US-009-markdown-frontmatter-templating.md) | Render bookmarks as Markdown with YAML frontmatter | Must have | US-007, US-016 |
| [US-010](US-010-rss-atom-json-feed-generation.md) | Generate RSS, Atom, and JSON feeds | Should have | US-007, US-012 |
| [US-011](US-011-html-email-digest-formatting.md) | Render an HTML email digest | Could have | US-009 |

### Epic 4: Publishing targets and exporters

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-012](US-012-local-filesystem-exporter.md) | Write published files to the local filesystem | Must have | US-009 |
| [US-013](US-013-git-auto-commit-push.md) | Commit and push published files to Git | Should have | US-012 |
| [US-014](US-014-webhook-publishing.md) | Publish new items to an HTTP webhook | Should have | US-007 |
| [US-020](US-020-ghost-cms-publishing.md) | Create a Ghost draft or post from a digest | Should have | US-009 |

### Epic 5: CLI, configuration, and workflow automation

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-015](US-015-command-line-interface.md) | Run the publisher from a command-line interface | Must have | US-016 |
| [US-016](US-016-structured-configuration.md) | Configure the publisher with a YAML or JSON file | Must have | — |
| [US-017](US-017-github-actions-automation.md) | Run on a schedule in GitHub Actions | Should have | US-015, US-003 |

### Epic 6: Reliability, error handling, and diagnostics

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-018](US-018-structured-logging-and-metrics.md) | Log progress and print a run summary | Must have | US-015 |
| [US-019](US-019-atomic-writes-and-state-integrity.md) | Write output and state files atomically | Must have | US-003, US-012 |

---

## Suggested implementation order

1. US-016, US-015, US-001, US-018
2. US-002, US-006, US-007, US-009, US-012
3. US-003, US-019
4. US-008, US-004, US-005
5. US-010, US-013, US-014, US-017, US-020
6. US-011
