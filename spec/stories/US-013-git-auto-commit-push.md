# Commit and Push Published Files to Git

## ID
`US-013`

## Priority
Should have

## Epic
`EPIC-4: Publishing Targets & Exporters`

## Depends on
`US-012`

## Story
**As a** CI user,  
**I want** new and changed output files committed and pushed to a Git branch,  
**so that** my site repository updates without a manual commit.

---

## Acceptance Criteria

1. **What is committed**
   - Given git publishing is enabled, when the run writes files, then only paths under configured output destinations are staged.
   - Given those paths have a diff against `HEAD`, when commit runs, then one commit is created using the configured author name, author email, and message template.
   - Given the message template includes `{{ published_count }}` or `{{ date }}`, when the commit is created, then those values are expanded.
   - Given there is no diff, when commit would run, then no commit is created, no push is attempted, and the process exits 0.

2. **Push**
   - Given a commit was created and `push` is `true` (the default when git output is enabled), when the run finishes, then that commit is pushed to the configured remote and branch.
   - Given `push` is `false`, when the run finishes, then the commit remains local only.
   - Given the push is rejected or the remote is unreachable, when the push fails, then the process exits with a non-zero code and sync state is not updated.

3. **Safety**
   - Given `--dry-run` or `preview` is used, when git publishing would run, then no `git add`, `commit`, or `push` is executed.
   - Given the working tree has unrelated local changes outside output destinations, when commit runs, then those files are not staged.
   - Given push runs, when the remote is updated, then the app does not use `--force` or `--force-with-lease`.

4. **Auth**
   - Given the environment already has working Git credentials (SSH agent or `https` remote with a credential helper / `GIT_ASKPASS`), when push runs, then those credentials are used.
   - Given Git is not installed or the destination is not a repository, when git publishing starts, then the process exits with a non-zero code and a message that names the missing prerequisite.

## Out of scope
- Creating a new repository
- Opening a pull request
- Signing commits
