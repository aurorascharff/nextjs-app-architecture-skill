# Instant navigation

Decisions for apps with `cacheComponents` and `partialPrefetching`: which links resolve their data before the click, which reads move to a later render stage, and how to check what a navigation actually shows. Mechanics live in the linked docs; `references/pages-suspense.md` owns where the boundaries go, and `references/cache-components.md` owns what gets cached.

## Optimizing prefetching for high-value routes

With `cacheComponents` + [`partialPrefetching`](https://nextjs.org/docs/app/api-reference/config/next-config-js/partialPrefetching) enabled, a visible `<Link>` prefetches the destination's shared [App Shell](https://nextjs.org/docs/app/glossary#app-shell) — enough to commit navigation instantly, with link-specific content streaming after. The default (`'auto'`) already does this; don't write `prefetch = 'auto'`.

Use `<Link prefetch={true}>` on high-value links to also resolve the destination's per-link data (`params`, `searchParams`, the full URL) at prefetch time. Each such link can wake the server for a prerender, so reserve it for routes users predictably visit next. See [Optimizing prefetching](https://nextjs.org/docs/app/guides/optimizing-prefetching).

That cost is a choice, not a given. When a list's rows should all prefetch, make the per-link payload small first: gate the heavy part of the destination (message bodies, full records) behind `navigation()` and keep the prefetched part to what the first paint needs (a header, a summary). Then `prefetch={true}` on every row in view is affordable. Use hover prefetch for long-tail links that are costly or rarely followed.

Can't enable `partialPrefetching` app-wide yet? Opt in per route with `export const prefetch = 'partial'` on the destination, then drop the per-route exports once the global flag is on — see [Adopting Partial Prefetching](https://nextjs.org/docs/app/guides/adopting-partial-prefetching) for the incremental path and [prefetch config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/prefetch) for the options. To check that navigation actually feels instant, see [Validating instant navigation](#validating-instant-navigation).

### Three render stages, two gates

The [Optimizing prefetching guide](https://nextjs.org/docs/app/guides/optimizing-prefetching) distinguishes the shared App Shell, an optional per-link prefetch, and the navigation. Next.js 16.4 introduced two stable functions from `next/cache` that defer a subtree during runtime rendering. Static prerenders can still include its content.

| Gate | Kept out of | Rendered by |
| --- | --- | --- |
| [`await prefetch()`](https://nextjs.org/docs/app/api-reference/functions/prefetch) | the App Shell | a per-link prefetch, or the navigation |
| [`await navigation()`](https://nextjs.org/docs/app/api-reference/functions/navigation) | the App Shell and per-link prefetches | the navigation stage |

Use `prefetch()` for URL-specific content that a per-link prefetch should include. Use `navigation()` for expensive content that a normal per-link prefetch should skip. On Next.js 16.5+, a likely next link can explicitly request the navigation stage before the click with [`prefetch="navigation"`](https://nextjs.org/docs/app/api-reference/functions/navigation#prefetching-deferred-content-for-a-likely-navigation).

Neither may be awaited inside a cache scope. Await the gate in the async server component, right before it calls its query, and leave the query a plain function:

```tsx
import { navigation } from 'next/cache';

export async function Comments({ postId }: { postId: string }) {
  await navigation();
  const comments = await getComments(postId); // plain query, or 'use cache' called below the gate
  ...
}
```

Don't add a second query whose only job is to hold the gate (`getComments` calling `getCommentsCached`). The gate is a render-stage decision, so it belongs where the render happens; the query stays reusable from other stages and other callers. A `'use cache'` query called below the gate keeps its lifetime and still serves the next visitor, and a query that needs session or cookie values still uses the extract-and-pass wrapper from `references/cache-components.md` for those, just without the gate in it.

### Keep a whole section static with `ensureStatic`

The gates defer one subtree. When a whole section must stay static up to a stage, so that a later change can't add request-time server work to it, export [`ensureStatic`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/ensureStatic) from the layout that owns the section instead of gating each subtree (Next.js 16.4+):

| Value | Must be static | Like |
| --- | --- | --- |
| `'shell'` | the App Shell a default `<Link>` loads | `await prefetch()` on every request-specific subtree |
| `'prefetch'` | the App Shell and per-link prefetches | `await navigation()` on every request-specific subtree |
| `'navigation'` | the complete route | no request-time server rendering at all |

Set it where the requirement is real: a store whose shell must not render the personalized cart for links that are never clicked, or a catalog or docs section that must serve only static output. Don't add it to every route by default. A child segment can only make the level stricter. `'navigation'` is checked in `next dev` and `next build`, and a dynamic route under it needs `generateStaticParams()`. See [Keeping pages static](https://nextjs.org/docs/app/guides/keeping-pages-static) for each level.

### Keep a live layer out of the prefetch without blocking it

A per-link prerender advances through static or cached work and stops at uncached reads, showing the nearest `<Suspense>` fallback. Keep a live read (presence, live availability) in its own sibling boundary so it does not reduce the useful cached content available before the click. Use `navigation()` when reusable work should wait past the per-link stage; ordinary uncached async work already stops the prerender. See [Wait for the navigation](https://nextjs.org/docs/app/guides/optimizing-prefetching#wait-for-the-navigation).

If the live value is handed to a Client Component as a promise, resolve it with `use()` inside a small `<Suspense>` whose fallback preserves the same layout. Persistent navigation chrome belongs in a layout that survives the navigation.

## Budget viewport prefetches

A prefetch downloads the destination's JavaScript and CSS as well as its payload, so every link in the viewport costs client code before any click. On one dashboard a handful of cards fetched close to 1 MB gzipped of other routes' JavaScript, competing with hydration, and a 40-link sidebar prefetched every route on every load. Give each link one of three tiers:

| Tier | Use for |
| --- | --- |
| Default viewport prefetch | Ordinary links, and a small tested set of likely next routes (the 5 to 8 most used menu entries). |
| Intent prefetch (pointer rest, focus, touch start) | Links inside page content, unbounded list rows and the rest of a long menu. |
| `prefetch={true}` | A bounded set with a known count, such as sibling tabs. |

Build intent prefetch once, as one small link component that follows the [hover-triggered prefetch pattern](https://nextjs.org/docs/app/guides/prefetching#hover-triggered-prefetch), and reuse it for every long-tail link. Before intent, such a link passes `prefetch={false}` when even the destination's App Shell is too costly to fetch for every visible link (a long menu of distinct routes), and leaves the default when only the per-link content is; on intent it switches to `prefetch={true}`. A short delay on pointer rest (around 100 ms) keeps a pointer sweeping across rows from prefetching each one. A component that prefetches from code instead of a `<Link>` calls `router.prefetch(href, { kind: 'full' })` for the same step; a plain `router.prefetch(href)` loads only the App Shell. For a row the user is about to open whose destination defers content with `navigation()`, upgrade the intent step to `'navigation'` (`prefetch={active ? 'navigation' : true}`, or `kind: 'navigation'`). When that deferred content reads request data, each upgraded prefetch is a server render for one user and one link, so keep it to the row under the pointer. See [Optimizing prefetching](https://nextjs.org/docs/app/guides/optimizing-prefetching).

Keep the viewport tier as a list in code and have a test count it (see `references/testing.md`), so a new eager link changes the list in review instead of growing the budget silently.

## Validating instant navigation

With `cacheComponents` on, Next.js [validates every Page and Default segment in development by default](https://nextjs.org/docs/app/guides/instant-navigation#validate-instant-navigation). You don't add `export const instant` or `experimental.instantInsights` to switch that on — read what it reports and fix it with the rules above: cache the read, or narrow the boundary.

Reach for [`export const instant = false`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant#disabling-instant) only as an escape hatch — to exempt a blocking ancestor layout while still asserting the pages beneath it, or to opt a route out of static-shell validation. It can't be used in a Client Component.

`instant` and `ensureStatic` check different things: `instant` checks that a navigation can show something at once while request-specific content streams in later; `ensureStatic` checks that a stage avoids request-time work. `instant = false` does not relax `ensureStatic = 'navigation'`.

To see what actually lands in the initial UI, use the [Navigation Inspector](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant#inspecting-loading-states). To keep it from regressing, lock it in with an end-to-end test (→ `references/testing.md`).

## Hidden routes stay mounted

Next.js keeps recently visited segments mounted inside a hidden [`<Activity>`](https://nextjs.org/docs/app/guides/preserving-ui-state) so their state and scroll survive back and forward navigation. An uncontrolled input in a shared shell can therefore keep a DOM value that no longer matches the URL; sync it from the URL in a layout effect on mount. For what this means when locating elements in tests, see `references/testing.md`.
