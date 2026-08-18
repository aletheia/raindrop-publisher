# Comitium

**Comitium** is Radixia’s product for agentic corporate governance: **corporate management**, **budgets** (one legal entity per version), **mastrini/fatture ingest**, and a **two-agent Strands graph** over **OpenRouter**.

Agents prepare the file. People decide. Approved baselines stay immutable.

Inspired by [OpenAI’s AI-native finance function essay](https://openai.com/index/building-an-ai-native-finance-function/).

## User stories

- **[Stories](spec/stories/README.md)** — one file per story (`As a … I want to … so that …` and Given/When/Then criteria). Source of truth for Phase 1 behavior.
- **[Product overview](USER_STORIES.md)** — vision, roles, epics, priority.

Design and implementation plan live on branch `cursor/ai-native-finance-plan-f931`:

- `docs/superpowers/specs/2026-08-15-ai-native-finance-design.md`
- `docs/superpowers/plans/2026-08-15-ai-native-finance-mvp.md`

## Locked decisions

- Auth: Clerk
- Budgets: one legal entity per version
- Import: CSV and PDF mastrini; fatture via upload or email from registered senders
- Agents: Amazon Strands TypeScript `@strands-agents/sdk@^1.13.0` — extractor (`openai/gpt-5.6-luna`, reasoning high) then planner Grok 4.6 (`x-ai/grok-4.6`)
- Gateway: OpenRouter
- Host: **Vercel** · App: **Next.js 16.3.x** · Runtime: **Node 24.x LTS** · DB: **Neon** · Email: **Resend** · Files: Vercel Blob

## Status

Planning. Application code is not scaffolded on this branch.
