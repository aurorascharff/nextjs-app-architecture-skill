# End-to-end tests

What this architecture makes testable, and how to assert it. Test-runner mechanics come from the [Playwright guide](https://nextjs.org/docs/app/guides/testing/playwright) and the [experimental `instant()` helper for Cache Components](https://nextjs.org/docs/app/guides/testing/playwright#testing-instant-navigations); this page only decides what a test should claim.

## Assert the loading sequence, not the data

The invariants put static chrome outside boundaries and data-dependent bodies inside them, so the thing worth locking in is which content is available before uncached work resolves. `instant()` from `@next/playwright` pauses that work while its callback runs:

- Inside the callback, assert that the chrome and the cached or prefetched content are visible, and that deferred content is absent (`toHaveCount(0)`).
- After the callback, assert that the deferred content arrives.

For a fresh initial load, pass Playwright’s `{ baseURL }` as the third argument to `instant(page, callback, { baseURL })` and call `page.goto()` inside the callback. For a client navigation, it wraps the click and `waitForURL`; hover the link first when the app prefetches on intent, so the per-link prefetch has a chance to resolve. Match the assertion to the link. Runtime content behind `navigation()` waits past a normal per-link prefetch, but a Next.js 16.5+ link with `prefetch="navigation"` can load it before the click.

While `instant()` holds the navigation, assert on a fallback when it is part of the intended first paint. After the callback, assert on the content that replaces it.

## Build the test target with the testing API

`instant()` runs against `next start` through the testing API that [`experimental.exposeTestingApiInProductionBuild`](https://nextjs.org/docs/app/api-reference/config/next-config-js/exposeTestingApiInProductionBuild) adds. Gate the flag on an environment variable that only the test server sets, and set it for both `next build` and `next start`, as the [Playwright guide's production builds section](https://nextjs.org/docs/app/guides/testing/playwright#production-builds) shows. Never set it for a user-facing deploy. Without the API, `instant()` cannot pause request-time content and its assertions stop proving the loading sequence.

## Locate content by what the user sees

Prefer roles and names (`getByRole('heading', { name })`, `getByRole('button', { name })`) over test ids. When a test id is needed for a data-dependent body, put it on the feature component's root element, not in the page, so pages can be recomposed without touching tests.

Next.js keeps recently visited segments mounted in a hidden [`<Activity>`](https://nextjs.org/docs/app/guides/preserving-ui-state), so after a client navigation the previous route's rows, headings and buttons are still in the DOM. Use [visibility-aware selectors](https://nextjs.org/docs/app/guides/preserving-ui-state#use-visibility-aware-selectors) (`filter({ visible: true })`) for anything that exists on more than one route, or a strict-mode locator resolves to both copies. A button that appears in a list row and in a detail toolbar needs to be scoped to its container for the same reason.

## Mutations

A test that stars, archives, replies or creates data changes what later tests see. Run such suites with one worker against a seeded database, and re-seed before a run rather than trying to undo each change. Cached reads outlive the rows they came from, so a re-seed under a running dev server produces mixed data; start the server fresh, which is what a Playwright `webServer` does.

Assert a mutation through the UI it changes: the row loses its unread marker, the count in the sidebar drops, the reply becomes the newest message. Optimistic state settles into server state, so wait for the server-confirmed result (`toHaveCount`, `toHaveAttribute`) rather than the intermediate one.

## Prove instant navigation under a simulated delay

A fast local database hides a read that is not cached: it resolves before anyone sees a fallback. Make uncached work visible:

- Delay every server-side data request by an environment variable (for example 3 seconds) in the data client, set only for the test run. A cached read is unaffected; an uncached one shows its fallback for the whole delay. Do not delay requests with Playwright's `page.route()` instead: registering a handler disables the browser cache, and `next dev` then bypasses server caches and skips Instant Navigation validation, so the test passes without catching a blocking navigation ([Request interception in development](https://nextjs.org/docs/app/guides/testing/playwright#request-interception-in-development)).
- Time page loads to the commit (`waitUntil: 'commit'` in Playwright), not to the load event, which waits for the streamed document and hides an instant shell.
- Run these tests without retries. A retry can land on a warm cache and hide the regression.
- Keep a negative control: a test in which removing the cache directive from one read must make the instant assertion fail. If it still passes, the suite is not testing what it claims.

The delay complements `instant()` and does not replace it. `instant()` assumes a warm cache, releases its pause when a route has no static shell, and lets hydration continue, so it does not measure cold loads or prefetch latency ([Limitations](https://nextjs.org/docs/app/guides/testing/playwright#limitations)). The delayed run covers those.

## Guard tests

`instant()` catches regressions in the loading sequence of the routes it visits. Other parts of this architecture are cheaper to lock in with unit tests that read the source tree:

- No `app/**/page.tsx` or `layout.tsx` imports a `*-queries` module.
- No `loading.tsx` imports a `'use client'` module that holds state or handlers, which would pull it into the loading segment (see `references/components.md`).
- A list page does not repeat its `loading.tsx` skeleton in its own `<Suspense>`, outside a short list of known exceptions (see `references/pages-suspense.md`).
- `fallback={null}` appears only on an allowlist of gates whose successful output is empty, matching the [Choosing a fallback](https://nextjs.org/docs/app/guides/streaming#choosing-a-fallback) rule that an empty fallback is for regions where showing nothing is intentional.
- The viewport-prefetched links are a list in code, and a test fails when the list changes without an update to its expected entries (see `references/instant-navigation.md`).
- A server module imported by a layout or page reaches no more than a set number of client modules.
- A walk over the static imports of each persistent layout fails when the client code it reaches exceeds a budget in lines or bytes. Heavy parts load with `next/dynamic` where they render.
- The build's route table still lists every route that should prerender a shell.

Add a first-load JavaScript budget in CI next to these. Each guard should fail with the rule it protects and the file that broke it, so the fix is obvious without reading the test.

## Chat UI

Do not test chat components against a model: the run is slow, the answer changes, and hand-written fixtures miss the in-between states. Script the stream instead. Build the chat from a scripted sequence of turns (user and assistant text, reasoning, tool calls, a paused tool call, an approval-gated tool) with no model behind it, feed it to the same message parsers and components the app uses, and assert each state as it arrives. `createChat` from `@shadcn/helpers/ai-sdk` is one helper that builds an AI SDK chat this way. Where the panel and the full-page chat share their components, see `references/assistant.md`.

## Offline

Test offline behavior against `next build` and `next start`. Service workers usually skip registration under `next dev`, and the [offline support guide](https://nextjs.org/docs/app/guides/offline-support#testing) says dev mode is not a reliable reference, so an offline test there passes without checking anything.

1. Build and start the app, then sign in.
2. Check that the manifest loads and the service worker is active with the expected scope.
3. Go offline with the browser context (Playwright's `context.setOffline(true)`). Assert that the banner appears, that a prefetched link still renders its shell, and that a submitted form shows its waiting state.
4. Go back online. Assert that the pending navigation and the held action finish without a reload, and that the action ran once.
