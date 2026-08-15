# Raindrop Finance

AI-native corporate finance app: **corporate management**, **budgets** (one legal entity per version), **mastrini/fatture ingest**, and a **two-agent Strands graph** over **OpenRouter**.

Inspired by [OpenAI’s AI-native finance function essay](https://openai.com/index/building-an-ai-native-finance-function/).

## Locked decisions

- Auth: Clerk
- Budgets: one legal entity per version
- Import: CSV and PDF mastrini; fatture via upload or email from registered senders
- Agents: Amazon Strands TypeScript `@strands-agents/sdk@^1.13.0` — extractor (`openai/gpt-5.6-luna`, reasoning high) then planner **Grok 4.6** (`x-ai/grok-4.6`)
- Gateway: OpenRouter (evaluated against Vercel AI Gateway in the spec)
- Host: **Vercel** · App: **Next.js 16.3.x** · Runtime: **Node 24.x LTS** · DB: **Neon** (not Mongo) · Email: **Resend** · Files: Vercel Blob

## Docs

- Design: [`docs/superpowers/specs/2026-08-15-ai-native-finance-design.md`](docs/superpowers/specs/2026-08-15-ai-native-finance-design.md)
- Implementation plan: [`docs/superpowers/plans/2026-08-15-ai-native-finance-mvp.md`](docs/superpowers/plans/2026-08-15-ai-native-finance-mvp.md)

## Status

Planning (rev 6). App: **Next.js 16.3.x** on **Node 24.x LTS**. Application code is not scaffolded yet — follow the implementation plan to build.
