---
sources: []
verified: 2026-12-16
status: candidate
worth: Route strings built inline drift from the router config. A plain segment join breaks on ids containing `/`, `?` or `#` (reproduced with React Router 7.18.4 `matchRoutes`), router patterns can't go through an encoding builder, and `startsWith` return-to checks accept sibling paths.
---

# One route map for links, `navigate` and the router

**Problem.** In a React Router SPA, every `<Link to>`, `navigate()` call and
router `path` ends up as its own template literal (`` `/items/${id}/photos` ``).
After a few screens, the same path is spelled in many files, some of them encode
the id and some don't, and renaming a route means grepping string fragments.

**Shape** (opinion; in use in one front-end repo, planned for a second):

```
shared/config/routes/
  route-path.ts       buildRoutePath(segments, search?) + RouteId type
  section.routes.ts   first URL segments: { items: 'items', profile: 'profile', … }
  items.routes.ts     ITEMS_ROUTES: builders + `patterns` for the router
  profile.routes.ts
  app.routes.ts       APP_ROUTES = { home, items, profile, … } as const
  index.ts            re-exported from shared/config
```

```ts
// route-path.ts
export type RouteId = string | number;

export function buildRoutePath(
  segments: (RouteId | null | undefined)[],
  search?: Record<string, unknown>,
): string {
  const path = segments
    .filter((s): s is RouteId => s !== null && s !== undefined && s !== '')
    .map((s) => encodeURIComponent(String(s)))
    .join('/');
  const params = new URLSearchParams();
  for (const [key, value] of Object.entries(search ?? {})) {
    if (value !== null && value !== undefined && value !== '') params.set(key, String(value));
  }
  const query = params.toString();
  return `/${path}${query ? `?${query}` : ''}`;
}

// items.routes.ts
export const ITEMS_ROUTES = {
  root: (tag?: string) => buildRoutePath([SECTION_ROUTE.items], { tag }),
  item: (id: RouteId) => buildRoutePath([SECTION_ROUTE.items, id]),
  photo: (id: RouteId, photoId: RouteId) =>
    buildRoutePath([SECTION_ROUTE.items, id, 'photos', photoId]),
  /** Router patterns, relative to the area root. Never built with buildRoutePath. */
  patterns: { item: ':itemId', photo: ':itemId/photos/:photoId' },
} as const;
```

The router reads the same map: `path: APP_ROUTES.items.root()` for the area,
`path: APP_ROUTES.items.patterns.item` for children. Links and `navigate` call
the builders. Under Feature-Sliced Design the map sits in `shared/config`, so
entities, features, widgets and pages can all import it. Per-entity route files
(`entities/item/model/item.routes.ts`) can't be used by the router's other areas
and end up duplicated (opinion).

## Traps

1. **Encode every path segment.** A builder that only joins segments works until
   an id contains `/`, `?`, `#` or a space. With React Router 7.18.4,
   `matchRoutes` against `/items/:itemId` gives **no match** for the raw
   `/items/a/b`, and matches `/items/a%2Fb` with `params.itemId === 'a/b'`,
   decoded for you. `x?y#z` and `p 1` behave the same way once encoded
   (verified: `node` probe with `matchRoutes`, 2026-12-16). Ids from an API are
   opaque strings, so encode them even if today's ids are UUIDs.
   `URLSearchParams` already encodes query values; only path segments need
   `encodeURIComponent`.
2. **Router patterns never go through the builder.** `encodeURIComponent(':itemId')`
   is `%3AitemId`, and a route whose path is `/items/%3AitemId` doesn't match
   `/items/m1` (verified: `matchPath`, React Router 7.18.4). Keep the patterns as
   plain constants next to the builders (`patterns` above). Don't make the builder
   "skip segments starting with `:`": that breaks for a real id that starts with a
   colon (opinion).
3. **`startsWith` is not a route check.** `'/itemsx'.startsWith('/items')` is
   `true` (verified: `node`). For "is this pathname inside the area" (active tab,
   allowed `returnTo` targets), use `pathname === root || pathname.startsWith(`${root}/`)`,
   with `root` taken from the map. A `returnTo` read from `location.state` also
   needs a leading `/`, no leading `//` and no `\` (opinion: `location.state` is
   written only by same-origin code, so this is defence in depth, not an
   open-redirect fix, and doesn't need full `URL` parsing).
4. **Docs alone don't hold the rule.** "Build paths only with the route map" was
   written in the repo's agent docs with no lint rule behind it, and router
   patterns with params were still written as template literals in the router
   files (verified: read in code, 2026-12-16). Two cheap guards (opinion):
   - a test per area that runs `matchRoutes(appRoutes, APP_ROUTES.x.y(id))` and
     checks the matched route and params. That catches a builder and a router
     pattern drifting apart (the first repo does this);
   - a grep in `check` for quoted in-app paths outside `shared/config/routes/`,
     e.g. `rg -n "['\`]/(items|profile)\b" src --glob '!src/shared/config/routes/**'`.
5. **Build config can't import app code cheaply.** `vite.config.ts` (lists of
   public paths for a sitemap or prerender) runs before path aliases resolve.
   Keep those paths literal and leave a comment pointing at the route map
   (opinion).

## Applying it to an existing app

1. Inventory the literals: `rg -n "(to|navigate\(|path:|Navigate to)=?\s*\{?\s*['\`]/" src`.
2. Add `route-path.ts`, the section names and one map per area; switch the
   router config first, then links and `navigate`, one area per commit.
3. Re-run the inventory. Only the route map, redirect aliases for old URLs and
   build config should be left.
4. Walk every route once, including one with a query (`?tag=…`), one deep link
   and the OAuth callback paths, whose redirect URIs come from env and must still
   match.
