# Cache Components

Decisions for when [`cacheComponents: true`](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents) is set in `next.config.ts`. This file is about *which reads to cache, which directive to use, and how to invalidate* — for the mechanics of each directive, follow the doc links.

## When this reference applies

Use this reference when an app already has `cacheComponents: true`, the user wants this architecture while enabling it, or you are reviewing/refactoring an app that targets Cache Components.

If the project has not adopted Cache Components yet and the user asks to enable, migrate, or work through adoption blockers, use the `next-cache-components-adoption` skill first. It owns the route-by-route migration loop, opt-out strategy, and build/dev overlay workflow. Then return here for steady-state query/action/component architecture.

If `cacheComponents` is not enabled and the task is ordinary feature work, follow the core references without adding cache directives. Do not recommend skipping Cache Components based on app category alone; adoption is a migration/project decision, not a per-feature shortcut.

Adopting these in an existing app: follow [Migrating to Cache Components](https://nextjs.org/docs/app/guides/migrating-to-cache-components) and [Adopting Partial Prefetching](https://nextjs.org/docs/app/guides/adopting-partial-prefetching) — they cover the incremental path (per-route `prefetch = 'partial'`, fixing dynamic-usage build errors) rather than a big-bang switch.

## The model

Cache Components and Partial Prefetching are one model. `create-next-app` enables both by default, and the [Caching guide](https://nextjs.org/docs/app/getting-started/caching) asks every app to set `partialPrefetching` explicitly: leaving it unset logs a warning, and `false` is only for an app still migrating. The next major release turns both on everywhere and removes the options.

```ts
// next.config.ts
const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true, // default <Link> prefetches each route's App Shell
};
```

The per-route `export const prefetch = 'partial'` is the incremental path for an existing app, not a target state (see `references/instant-navigation.md`).

- **Static shell** — synchronous content, `'use cache'` output, and Suspense fallbacks prerender at build time.
- **Dynamic holes** — async work without `'use cache'` streams in behind `<Suspense>` at request time.
- **Build constraint** — any async work without `'use cache'` must sit inside `<Suspense>`, or the build fails (wrap it, or add `'use cache'`).

`cacheComponents` implies Partial Prerendering — it replaced `experimental.ppr` / `dynamicIO` / `useCache`, so don't set those. See [caching](https://nextjs.org/docs/app/getting-started/caching).

With `cacheComponents: true`, the skill practice is **cache reusable reads**. Do not leave a database/API read dynamic just because Suspense makes the build pass. If a read has a stable key and a mutation can name what changed, give it a cache directive, tags, and a lifetime.

Dynamic reads are the exception: use them for values that must be recomputed for every request or cannot be invalidated coherently. When you leave a read dynamic, note the reason in the surrounding code/review and invalidate its mutations with `refresh()` because there is no tag to update.

## Decide what to cache

| Data | Directive | Notes |
| ---- | --------- | ----- |
| Cacheable across users (public listings, computed pages) | [`'use cache'`](https://nextjs.org/docs/app/api-reference/directives/use-cache) | Add [`cacheTag`](https://nextjs.org/docs/app/api-reference/functions/cacheTag) (a global + a scoped tag) and a [`cacheLife`](https://nextjs.org/docs/app/api-reference/functions/cacheLife) profile (see below). |
| Shared result that needs durable storage across server instances | [`'use cache: remote'`](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote) | Use when the hit rate and upstream cost justify a shared cache-handler lookup, including rate-limited services. |
| Genuinely dynamic per request | none | Must be justified. Read inside `<Suspense>`; mutations use `refresh()` because no tag exists. |

When a flow needs the same data twice — once to *decide* and once to *render* — prefer one cached read so both callers share an identity when that entry is available. Add a lighter "exists" query only when it is measurably cheaper or has a different freshness requirement.

Cache the **query** when its result should be reused independently of UI. Cache the **component** when the rendered output is the reusable unit and its props are stable. Usually cache one layer; add a second cache scope only when it has a distinct key, lifetime, or measured rendering benefit. For SWR or TanStack Query hydration, follow `references/single-page-applications.md` and its official guide links rather than defining a separate policy here.

For personalized output, choose the directive by what the read depends on and where the result may be stored:

- **Shared `'use cache'`** for data that does not depend on the request, including per-tenant or per-user data the server may store and reuse. Keep request API reads in a thin uncached feature wrapper and pass only trusted, normalized identity values into the cached query or component.
- **`'use cache: private'`** for a read that uses the caller's request (cookies, a session token, a database query that row-level security filters by the caller) or whose result must not sit in a server store, on a route that should navigate instantly. Choose its `stale` from the rules in [Private caches](#private-caches).

Follow the version-matched [Authentication with Cache Components guide](https://nextjs.org/docs/app/guides/authentication-with-cache-components) for the directive's current semantics.

## Private caches

[`'use cache: private'`](https://nextjs.org/docs/app/api-reference/directives/use-cache-private) behaves differently from a shared entry in ways that shape an authenticated app:

- In a production build a private entry is reused inside one request and kept in the browser's router cache for its `stale` time. It is never stored on the server between requests, so a hard load, a reload, `router.refresh()` and every action response run it again. `next dev` keeps private entries in memory and serves them stale, so judge request counts and timing on `next build` and `next start`.
- Only `stale` matters. `revalidate` and `expire` have no server entry to act on, and every built-in profile, `'max'` included, has a `stale` of 5 minutes. Define a custom profile when a private entry should stay in the browser longer.
- `stale` decides which render stage can hold the entry: under 30 seconds it is left out of prefetches, from 30 seconds it can be prefetched per link, and from 5 minutes it can join the route's [App Shell](https://nextjs.org/docs/app/glossary#app-shell) (see the [`'use cache: private'` reference](https://nextjs.org/docs/app/api-reference/directives/use-cache-private)). The route's client stale time is the shortest of its entries, so one short-lived entry shortens the whole route. A private function that exists only for request-scoped deduplication can set `cacheLife({ stale: Infinity })` so it does not lower that value.
- Set the lifetime once, in the scope that owns the entry. A helper that takes a `life` argument and also calls `cacheLife` inside the same scope keeps the shorter of the two, because [`cacheLife`](https://nextjs.org/docs/app/api-reference/functions/cacheLife) takes the shortest `stale`, `revalidate` and `expire` across the calls that run, each value separately and regardless of order.
- Do not nest private caches. Each scope starts with its own isolated [`React.cache`](https://nextjs.org/docs/app/api-reference/directives/use-cache#reactcache-isolation), so a session read deduplicated with `React.cache()` outside runs again inside every private scope that needs it. Read the session in one private entry and pass what it returns, or read the page's data in one private entry that does both. The session promise may be created once at the top of a layout and passed down through context, as long as every consumer reads it behind `<Suspense>`.
- A `redirect()` for a missing or ended session may run inside the session read, as the [Authentication with Cache Components guide](https://nextjs.org/docs/app/guides/authentication-with-cache-components) shows: it throws, so only a resolved user is cached. Make resource and permission decisions outside the scope instead. A shared read such as a record lookup or a page payload returns an empty or denied result, and the uncached caller calls `notFound()` or `forbidden()`. That keeps the entry reusable by every caller and the decision next to the page that owns it.
- A result that a sign-in or token refresh would change (an expired or failed session) gets `stale` of 0, so a prefetched shell does not keep a signed-out view.

## Data clients inside a cache scope

A database or auth client built for a browser session does work that a cache scope must not do:

- Create a server client inside `'use cache'` without session persistence or automatic token refresh (in Supabase: `persistSession: false` and `autoRefreshToken: false`, or an `accessToken` callback). Otherwise each client starts a refresh timer on the server.
- Read claims with a call that never refreshes the token during render. A Server Component cannot write the new cookie, so a refresh there is lost or spends a single-use refresh token. Refresh the session in the proxy and read the stored claims in render.
- Return a result object from a cached loader instead of throwing a typed error. An error thrown inside a cache scope reaches the caller as a reconstructed error: custom classes and fields such as `code` and `status` are lost, and in production the name and message become generic (see [Thrown errors](https://nextjs.org/docs/app/api-reference/directives/use-cache#thrown-errors)). A returned value such as `{ ok: false, code: 'NOT_FOUND' }` survives.
- Pass [`cacheSignal()`](https://react.dev/reference/react/cacheSignal) to clients that accept an `AbortSignal`, so a render that is abandoned cancels its queries.

## Keep what crosses to the client small

With Partial Prefetching the runtime prefetch is inlined in the document, so every prop passed to a Client Component is serialized twice: once in the page payload and once in the embedded prefetch stream. Pass the fields the client renders, not the whole record or session. Scope per-user data such as a permission snapshot to the tenant in the URL, so it does not grow with the user's memberships. When a prop is large, capture a document and confirm it appears no more often than expected.

## Keep a synchronous value out of the shell

An uncached async query already suspends during prerendering. For a *synchronous* value that should be fresh on every request, such as `new Date()` or a synchronous SQLite read, await [`io()`](https://nextjs.org/docs/app/api-reference/functions/io) first and place the caller inside `<Suspense>`. This also applies after `cookies()` or `headers()`, since those can resolve during a runtime prefetch.

Prefer `io()` over [`connection()`](https://nextjs.org/docs/app/api-reference/functions/connection): outside a cache scope, both stop build-time and prefetch prerenders. Inside a cache scope, `io()` resolves immediately and `connection()` throws. Reach for `connection()` only when rendering must wait for a real user request.

Session code is the case that is easy to miss. Auth libraries compare the token's expiry with `Date.now()` inside the library, often after reading `cookies()` (Supabase's `getClaims()` does). With Partial Prefetching a runtime prefetch resolves the cookies and then reaches the clock read, which fails the prerender even inside `<Suspense>`, so an earlier `cookies()` call does not make it safe (see [Synchronous IO after request data](https://nextjs.org/docs/app/api-reference/functions/io#synchronous-io-after-request-data)). Await `io()` in the uncached caller before the session read, not inside the private cache, where `io()` resolves immediately. Do not use `connection()` here: it would keep the whole subtree out of every prefetch.

### A live async layer needs its own boundary

For an async read that must be fresh on every request (stock, presence, a live count), leave it uncached and give it its own `<Suspense>` boundary. The official [Caching guide](https://nextjs.org/docs/app/getting-started/caching#streaming-uncached-data) covers how its fallback joins the shell while the read streams at request time. Use `io()` or `connection()` only for the synchronous request-time cases described in their API references.

### Choose the lifetime by who can change the data

When every write to a read goes through the app's actions and each one calls `updateTag()` for it, the lifetime is only a fallback for changes made outside the app, so use `cacheLife('max')`. Pick a shorter profile only for data that changes somewhere no action can tag: an upstream API, another service writing to the same database, a value that ages on its own. Match it to how stale that data may get.

This applies to shared entries. A private entry has no server lifetime, and `'max'` gives it the same 5 minute `stale` as every other built-in profile; see [Private caches](#private-caches).

## Decide how to invalidate

- [`updateTag(tag)`](https://nextjs.org/docs/app/api-reference/functions/updateTag) — in **server actions**, when the user should see the result immediately (read-your-own-writes). Requires the query to carry a matching `cacheTag`.
- [`revalidateTag(tag, 'max')`](https://nextjs.org/docs/app/api-reference/functions/revalidateTag) — when stale-while-revalidate is appropriate, including route handlers for webhooks or cron. The single-arg `revalidateTag(tag)` form is deprecated.
- [`refresh()`](https://nextjs.org/docs/app/api-reference/functions/refresh) — re-render the current route for the current user. Use it for deliberately dynamic reads with no tag; don't use it instead of `updateTag()` for cached reads.

Tag, cache, invalidate: the `cacheTag` in the query and the `updateTag` in the action use the same string and live in the same feature folder.

A Route Handler that receives a webhook or a cron call cannot use `updateTag()`. Use `revalidateTag(tag, { expire: 0 })` when the next request must not see the old data, and `'max'` when serving it once more while it refreshes is acceptable.

### Who sees the change

Each invalidation reaches a different audience:

- **The acting tab.** An action that calls `updateTag()` or `refresh()` already sends the re-rendered page in its response. Do not call `router.refresh()` on the client afterwards; it fetches the page a second time. Keep a client refresh only where no tag covers the changed data, and list those call sites so they stay deliberate.
- **The acting tab's other routes.** From a Server Action, [the call decides what happens to the client cache](https://nextjs.org/docs/app/api-reference/functions/cacheLife#client-cache-behavior). `updateTag()`, `revalidatePath()` and `revalidateTag()` with a profile that resolves to `expire: 0` clear prefetched routes and the pages kept for back and forward navigation. `refresh()` clears only the back and forward pages and keeps other prefetches. `revalidateTag(tag, 'max')` leaves the client cache unchanged. When the change shows up on other routes the user may open next, call `updateTag()` so that tab does not navigate into a stale prefetch.
- **Other open sessions.** Tags and `refresh()` never reach another browser. Other users, and the same user in another tab, keep their prefetched App Shell and private entries until `stale` runs out. When their view must follow a change made elsewhere (a role change, a teammate's edit), send a signal over a realtime channel or a poll and call `router.refresh()` there: throttled, skipped while the tab is hidden or a field has focus, and skipping the tab's own writes.
- **Changes from outside the app.** A database trigger or another service calling a webhook expires shared server entries, but not private entries in browsers or pages already open. Database-driven invalidation needs both legs: the webhook for shared entries and a realtime signal for open tabs. `after()` is best-effort and is not retried, so a leg that must not be lost runs as a durable job (see [Background Jobs](https://nextjs.org/docs/app/guides/background-jobs)).

### Choose remote caching from observed hit rate

The default shared store for `'use cache'` is per-instance memory and may be ephemeral on serverless. [`'use cache: remote'`](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote) moves entries to a durable cache handler shared across instances, with infrastructure cost and network latency. Use it for shared reads whose upstream cost and expected hit rate justify that trade-off; keep high-cardinality or per-user keys out of the remote cache unless measurement supports them. The [Caching guide](https://nextjs.org/docs/app/getting-started/caching#where-cached-content-is-stored) describes each store.

### Tag by write frequency, not by screen

When one view merges a slow, rarely changing read (a computed offer, a catalog) with a cheap, chatty one (reservations, presence, counters), give each its own cache function and tag. A write to the chatty layer then invalidates only that layer. If both share one tag, every small write recomputes the expensive read and the mutation feels as slow as the page. Measure the mutation from click to settled UI; a time that matches a cached read's cost means the tag is too broad.

## Coordinate hydrated client data

When cached server data seeds SWR, TanStack Query, or another browser cache, follow `references/single-page-applications.md`. Server and client freshness policies are independent; hydration adds library-specific constraints.

## Build failure map

When `next build` fails under Cache Components, map the error back to an architecture rule instead of patching locally:

- Async work without `'use cache'` and without an ancestor `<Suspense>` → cache the reusable read, or wrap a justified dynamic read in a page-owned `<Suspense>`.
- Request data inside `'use cache'` → for cross-request reuse, resolve it in an uncached feature wrapper and pass trusted, normalized values into the cache scope; otherwise follow the version-matched private-cache guidance or keep the read dynamic with a documented reason.
- `await params` / `await searchParams` at the top of a page → keep the page synchronous and move the read into `params.then()` / `searchParams.then()`.
- Sync request-time values (`new Date()`, `Math.random()`, sync storage reads) captured in the shell → cache stable values, or use [`io()`](https://nextjs.org/docs/app/api-reference/functions/io) for per-request values.

For adoption-wide blocker triage, use `next-cache-components-adoption`. For API-specific recipes, follow the [Migrating to Cache Components guide](https://nextjs.org/docs/app/guides/migrating-to-cache-components).

## Without Cache Components

- Don't use `'use cache'` / `cacheTag` / `cacheLife` — they require the flag.
- Use React `cache()` only for proven same-request dedup needs; plain `server-only` async queries are the default.
- Invalidate with `refresh()` from server actions.
- Pages still use `params.then()` in this architecture. Without Cache Components there is no build-time static shell to preserve, but keeping pages synchronous still lets chrome paint before route-specific data resolves and keeps the app consistent.
