---
name: patterns-frontend
description: The user's front-end patterns, in ~/patterns/frontend/ - architecture rules enforced by tooling (Feature-Sliced Design layer and public-API rules as eslint-plugin-boundaries errors, render-only components, flat-config rule merging that drops a ban), bundle size and caching (barrels and sideEffects, vendor chunks, hash cascade and import maps, mock servers kept out of production builds), form labels and accessible names (Chrome's form issues, group captions and duplicate groups, default ids), SPA route building (one route map for links, navigate and the router, encoding path segments, router patterns kept out of the builder), and API calls and mocks typed from a generated OpenAPI contract (openapi-typescript, openapi-msw, a typed layer over axios, the response-union and file-download traps). Use when setting up or reviewing FSD, ESLint architecture rules, Vite/Rolldown bundle splitting, startup JS budgets, MSW in builds, typed API clients or mocks, route paths and builders, or form accessibility in a front-end repo.
---

# Front-end patterns (~/patterns/frontend)

1. Read the "Front end" section of `~/patterns/README.md`, then only the files the
   task needs.
2. Run `node ~/patterns/scripts/check-docs.mjs --force`. No output means the cited
   docs are unchanged. Otherwise tell the user which patterns may be stale.
3. Weigh each pattern by its `status` (`proven` or `candidate`) and each claim by
   its label: **(verified)**, **(docs)**, **(opinion)**.

To add or change a pattern, follow the `patterns` skill
(`~/patterns/skills/patterns/SKILL.md`, or `/patterns add`).
