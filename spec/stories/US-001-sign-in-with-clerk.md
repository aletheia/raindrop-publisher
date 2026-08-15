# Sign in with Clerk

## ID
`US-001`

## Priority
Must have

## Epic
`EPIC-1: Corporate management`

## Depends on
None

## Story
**As a** finance user,  
**I want to** sign in with Clerk,  
**so that** only people in my organization can see our budgets and documents.

---

## Acceptance Criteria

1. **Sign-in**
   - Given I am signed out, when I open any app route except the public sign-in pages, then I am sent to Clerk sign-in.
   - Given I complete Clerk sign-in, when the session is valid, then I reach `/` and the app loads my membership.

2. **No session**
   - Given I have no Clerk session, when I call a server action or API route that reads finance data, then the request is rejected and no rows are returned.

3. **Tenant**
   - Given I belong to one organization, when I sign in, then every query is scoped to that organization.
   - Given I belong to no organization, when I sign in, then I am sent to `/onboarding`.

## Out of scope
- Social login choices beyond what Clerk is configured for
- Multi-org switcher (Phase 1: one organization per user)
