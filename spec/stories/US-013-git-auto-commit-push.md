# User Story: Git Repository Auto-Commit & Push

## ID
`US-013`

## Epic
`EPIC-4: Publishing Targets & Exporters`

## Story
**As a** CI/CD automator,  
**I want** raindrop-publisher to automatically stage, commit, and push generated files to a Git repository,  
**So that** my static blog or repository-backed CMS is updated automatically without manual intervention.

---

## Acceptance Criteria

1. **Git Integration**:
   - The system must support configuring Git author name, author email, commit message template, and target branch.
   - The system must authenticate via SSH keys or HTTPS access tokens.

2. **Diff Detection & Clean Commits**:
   - The system must only commit when new files are created or existing files are modified.
   - If no changes were produced, the system must complete gracefully without creating an empty commit.

3. **Push & Branch Handling**:
   - The system must push commits to the designated remote repository and branch.
