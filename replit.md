# AI Developer & Resume Assistant

## Overview

Full-stack web application with three AI-powered developer tools: Code Reviewer, Resume Analyzer, and Bug Fix Assistant.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (artifacts/ai-dev-assistant)
- **API framework**: Express 5 (artifacts/api-server)
- **AI provider**: OpenAI via Replit AI Integrations (no user API key needed)
- **Validation**: Zod (`zod/v4`), generated from OpenAPI spec
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── ai-dev-assistant/   # React + Vite frontend (preview path: /)
│   └── api-server/         # Express API server (preview path: /api)
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   ├── db/                 # Drizzle ORM schema + DB connection
│   ├── integrations-openai-ai-server/  # OpenAI server-side client
│   └── integrations-openai-ai-react/   # OpenAI React hooks
├── scripts/                # Utility scripts
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## API Endpoints

- `POST /api/review-code` — AI code reviewer (returns summary, issues, suggestions, score)
- `POST /api/analyze-resume` — AI resume analyzer (returns score, strengths, improvements, keywords)
- `POST /api/fix-bug` — AI bug fixer (returns explanation, fixed code, changes)
- `GET /api/healthz` — Health check

## AI Integration

Uses Replit AI Integrations for OpenAI access. Environment variables set automatically:
- `AI_INTEGRATIONS_OPENAI_BASE_URL`
- `AI_INTEGRATIONS_OPENAI_API_KEY`

Model used: `gpt-5.2` for all three tools.

## TypeScript & Composite Projects

- `lib/*` packages are composite and emit declarations via `tsc --build`
- `artifacts/*` are leaf workspace packages checked with `tsc --noEmit`
- Run `pnpm run typecheck` for full check

## Root Scripts

- `pnpm run build` — runs `typecheck` then recursively builds all packages
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly`
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API types from OpenAPI spec
