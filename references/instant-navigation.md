# Instant navigation

Decisions for apps with `cacheComponents` and `partialPrefetching`: which links resolve their data before the click, which reads move to a later render stage, and how to check what a navigation actually shows. Mechanics live in the linked docs; `references/pages-suspense.md` owns where the boundaries go, and `references/cache-components.md` owns what gets cached.

## Optimizing prefetching for high-value routes

With `cacheComponents` + [`partialPrefetching`](https://nextjs.org/docs/app/api-reference/config/next-config-js/partialPrefetching) enabled, a visible `<Link>` prefetches the destination's shared [App Shell](https://nextjs.org/docs/app/glossary#app-shell) — enough to commit navigation instantly, with link-specific content streaming after. The default (`'auto'`) already does this; don't write `prefetch = 'auto'`.

Use `<Link prefetch={true}>` on high-value links to also resolve the destination's per-link data (`params`, `searchParams`, the full URL) at prefetch time. Each such link can wake the server for a prerender, so reserve it for routes users predictably visit next. See [Optimizing prefetching](https://nextjs.org/docs/app/guides/optimizing-prefetching).

That cost is a choice, not a given. When a list's rows should all prefetch, make the per-link payload small first: gate the heavy part of the destination (message bodies, full records) behind `navigation()` and keep the prefetched part to what the first paint needs (a header, a summary). Then `prefetch={true}` on every row in view is affordable. Use hover prefetch for long-tail links that are costly or rarely followed.

A new app sets both flags in `next.config.ts` (see `references/config.md`). An existing app that adopted Cache Components before Partial Prefetching can opt in one route at a time with `export const prefetch = 'partial'` on the destination, then drop the per-route exports once the global flag is on. That is the incremental path only: see [Adopting Partial Prefetching](https://nextjs.org/docs/app/guides/adopting-partial-prefetching) and the [prefetch config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/prefetch) options. To check that navigation actually feels instant, see [Validating instant navigation](#validating-instant-navigation).

### Three render stages, two gates

The [Optimizing prefetching guide](https://nextjs.org/docs/app/guides/optimizing-prefetching) distinguishes the shared App Shell, an optional per-link prefetch, and the navigation. Two functions from `next/cache` move cacheable work to a later stage without making it request-dependent:

| Gate | Kept out of | Rendered by |
| --- | --- | --- |
| [`await prefetch()`](https://nextjs.org/docs/app/api-reference/functions/prefetch) | the App Shell | a per-link prefetch, or the navigation |
| [`await navigation()`](https://nextjs.org/docs/app/api-reference/functions/navigation) | the App Shell and per-link prefetches | the navigation, or a `prefetch="navigation"` link |

Use `prefetch()` for cacheable content that should stay out of the shared App Shell but may be resolved by `prefetch={true}`; use `navigation()` for cacheable content that should wait for the navigation unless one link asks for it early (see [Name the stage a link prefetches](#name-the-stage-a-link-prefetches)). Both are stable since Next.js 16.4. Earlier canaries named them `unstable_prefetch()` and `unstable_navigation()`; rename those imports when you meet them.

Neither may be awaited inside a cache scope. Await the gate in the async server component, right before it calls its query, and leave the query a plain function:

```tsx
export async function Comments({ postId }: { postId: string }) {
  await navigation();
  const comments = await getComments(postId); // plain query, or 'use cache' called below the gate
  ...
}
```

Don't add a second query whose only job is to hold the gate (`getComments` calling `getCommentsCached`). The gate is a render-stage decision, so it belongs where the render happens; the query stays reusable from other stages and other callers. A `'use cache'` query called below the gate keeps its lifetime and still serves the next visitor, and a query that needs session or cookie values still uses the extract-and-pass wrapper from `references/cache-components.md` for those, just without the gate in it.

### Keep a live layer out of the prefetch without blocking it

A per-link prerender advances through static or cached work and stops at uncached reads, showing the nearest `<Suspense>` fallback. Keep a live read (presence, live availability) in its own sibling boundary so it does not reduce the useful cached content available before the click. Use `navigation()` only when the work is cacheable but intentionally excluded from prefetches; ordinary uncached async work already stops the prerender. See [Wait for the navigation](https://nextjs.org/docs/app/guides/optimizing-prefetching#wait-for-the-navigation).

If the live value is handed to a Client Component as a promise, resolve it with `use()` inside a small `<Suspense>` whose fallback preserves the same layout. Persistent navigation chrome belongs in a layout that survives the navigation.

## Validating instant navigation

With `cacheComponents` on, Next.js [validates every Page and Default segment in development by default](https://nextjs.org/docs/app/guides/instant-navigation#validate-instant-navigation). You don't add `export const instant` or `experimental.instantInsights` to switch that on — read what it reports and fix it with the rules above: cache the read, or narrow the boundary.

Reach for [`export const instant = false`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant#disabling-instant) only as an escape hatch — to exempt a blocking ancestor layout while still asserting the pages beneath it, or to opt a route out of static-shell validation. It can't be used in a Client Component module: a `'use client'` page moves its component to its own file and renders it from a Server Component page that exports `instant`. `instant = false` on a layout does not switch off validation for the pages beneath it; navigations between those pages are still validated, so a child page that may block exports its own `instant = false`.

To see what actually lands in the initial UI, use the [Navigation Inspector](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant#inspecting-loading-states). To keep it from regressing, lock it in with an end-to-end test (→ `references/testing.md`).

### Require static output with `ensureStatic`

`instant` checks that a navigation updates the UI at once; cached UI can satisfy it while request-specific content streams later. [`ensureStatic`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/ensureStatic) checks something else: that a navigation stage is produced without request-time server work. A fully static route can still feel slow, for example when a Client Component loads its data in the browser, so the two answer different questions.

- A level on a layout covers every route below it, and a descendant may only ask for a stricter level. Put the weakest level that must hold everywhere on the root layout, usually `'shell'`, and tighten it where a route needs more, such as `'prefetch'` on list pages whose filters live in `searchParams` and whose prefetched results must come from static output.
- `'navigation'` belongs on fully static routes such as public marketing and docs pages. Authenticated app routes read the session at request time by design, so they stop at `'shell'` or `'prefetch'`.
- `false` marks a segment that is not meant to be statically optimized, and it fails the build when another segment sets a level. Write a comment beside it saying why.
- Do not export `instant = true` to switch on validation. With `experimental.instantInsights` at its default `'warning'` level, development already validates every Page and Default segment. Export `instant = false` only as the escape hatch above, with a comment saying why the segment may block.

## Name the stage a link prefetches

From 16.5, [`<Link prefetch>`](https://nextjs.org/docs/app/api-reference/components/link#prefetch) takes the stage names, and [`router.prefetch(href, { kind })`](https://nextjs.org/docs/app/api-reference/functions/use-router) takes the same values for prefetches started in code. `"shell"` is the default `<Link>` and `"prefetch"` is `prefetch={true}`; prefer the names in new code, since they say which stage the link loads. A plain `router.prefetch(href)` still loads only the App Shell, so pass `{ kind: 'full' }` where an intent prefetch should match `prefetch={true}`, and replace any import of the router's private prefetch kind with the public option.

Only `"navigation"` adds behavior: the prefetch also renders the content deferred with `navigation()`, so it shows as soon as the user clicks. When that content reads request data such as cookies, each such prefetch is a server render for one user and one link, so it is not a default:

- Use it on a link the user is very likely to follow next, such as the next item in a sequence.
- For a list, upgrade the row on intent instead of on render: `prefetch={active ? 'navigation' : true}`, following the [hover-triggered prefetch](https://nextjs.org/docs/app/guides/prefetching#hover-triggered-prefetch) pattern. It does not replace intent prefetch for long lists.
- Under `ensureStatic = 'navigation'` such a link loads only static output. Under `'shell'` or `'prefetch'` it loads the static output first and then renders the request-data content on the server for that user.

`experimental.prepareNavigation` (off by default, no docs page in 16.5.0) adds `router.experimental_prepare(href)`, which starts a navigation without committing it and returns a handle whose `push()` and `replace()` commit it. The intended use is prepare on pointer down, commit on click. Treat it as experimental; a hand-rolled intent prefetch is still the right tool for long lists, where preparing every row costs as much as prefetching them all.

## Hidden routes stay mounted

Next.js keeps recently visited segments mounted inside a hidden [`<Activity>`](https://nextjs.org/docs/app/guides/preserving-ui-state) so their state and scroll survive back and forward navigation. An uncontrolled input in a shared shell can therefore keep a DOM value that no longer matches the URL; sync it from the URL in a layout effect on mount. For what this means when locating elements in tests, see `references/testing.md`.
