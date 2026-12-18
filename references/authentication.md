# Authentication

Decisions for apps with sign-in: where the session is read, where access is decided, what the client receives, where the tenant lives, and how sign-in, sign-out and session changes reach open tabs. The mechanics come from the version-matched [Authentication guide](https://nextjs.org/docs/app/guides/authentication) and [Authentication with Cache Components guide](https://nextjs.org/docs/app/guides/authentication-with-cache-components). `references/proxy.md` owns what the proxy may do, and `references/cache-components.md` owns cache lifetimes and private-cache rules.

## Read the session once

Give the app one session read, such as `getCurrentUser()`, and let every shell slot, access check and feature call it. Shape it like this:

- It is a `'use cache: private'` function, so the result joins the per-session [App Shell](https://nextjs.org/docs/app/glossary#app-shell) that prefetching keeps in the browser. Keep the default five-minute `stale`, and never set it below 30 seconds, or the scope drops out of prefetching.
- It returns identity, memberships and the authorization version, nothing that changes with ordinary activity. Badge counts and other chatty values get their own private entry behind their own boundaries, so a new message never expires the session entry.
- A layout or page never adds a second profile or membership query next to it.
- The layout stays synchronous. A Server Component that needs the user awaits the read inside `<Suspense>`. For Client Components, the layout may start the promise at its top and pass it through a provider without awaiting it; consumers unwrap it with `use()` behind a `<Suspense>` boundary, as the guide's [share the user step](https://nextjs.org/docs/app/guides/authentication-with-cache-components#step-3-share-the-user-across-components) shows.
- An ended session calls `redirect()` to the sign-in page, which throws and is not cached. A result that a refresh or sign-in would change (an expired or failed session) gets a zero `stale` through `cacheLife`, so a prefetched shell does not keep showing a signed-out view after the user signs in.
- Session code that compares token expiry with `Date.now()` reads the clock. Await [`io()`](https://nextjs.org/docs/app/api-reference/functions/io#synchronous-io-after-request-data) before it, even when the island already awaited `cookies()` or `headers()`: with Partial Prefetching those resolve during the runtime prefetch, and the clock read that follows fails the prerender. Auth libraries read the clock inside calls such as Supabase's `getClaims()`, where it is easy to miss.
- The read never refreshes the token. A claims read during render can refresh a token that is close to expiry, and a Server Component cannot write the new cookie, so the refreshed token is lost. Refresh in the proxy (`references/proxy.md`) and use a read that only verifies.

## Decide access where the data is read

Layouts do not re-render on client navigation and do not stop nested segments from rendering, as the guide's [layouts and auth checks](https://nextjs.org/docs/app/guides/authentication#layouts-and-auth-checks) section explains. So a layout never awaits an access check before `children`; that would also hold every child route behind the check.

- The island that renders protected data decides access beside its data read, from the cached session and the read's own result. Start both together. Waiting for an access check and then starting the read pays two round trips in a row.
- When the read comes back empty, end the island with one helper that sends a signed-out caller to sign-in, a member without the permission to `forbidden()`, and a missing record or foreign tenant to `notFound()`. Do not resolve access a second time.
- A page with no data island of its own renders a gate component inside `<Suspense fallback={null}>`. It returns nothing on success and redirects or interrupts otherwise.
- Under Cache Components, check the privately cached session and call `forbidden()` or `unauthorized()` yourself rather than calling an auth helper that throws from an uncached read, so the page stays prefetchable. Both need [`experimental.authInterrupts`](https://nextjs.org/docs/app/api-reference/config/next-config-js/authInterrupts); while that flag is experimental, keep a `notFound()` fallback for apps that do not enable it.
- The proxy may redirect callers it can already tell will fail, but pages, Server Actions, Route Handlers and the database still decide. Membership checks stay out of the proxy (see `references/proxy.md`).

## Reads and writes need different freshness

Authorization changes when an admin edits a role, and every check would otherwise look the current version up on each request. Split the check by intent:

- A read may trust a cached authorization version for a few seconds, so renders do not pay a lookup on every request. State the bound in code next to the cache.
- A write always reads the version live, so a revoked role fails the next mutation. Never cache the write check.
- A request that looks like a read but writes or starts work (an export that queues a job, an OAuth start) uses write intent.
- Seed permissions from the version stored in the database, not from the version claim in the token. The claim is the version at sign-in and goes stale after a role change. PermDock, for example, keeps the claim only for comparison.

## Send the client a permission snapshot, not the policy

A provider that imports the permission registry and evaluator ships that code to almost every route (about 35 KB gzipped in one large app), while the client only needs to know which keys are granted.

- Build a serializable snapshot for the tenant in the URL, not for every membership; a snapshot of all memberships grows with the user and is serialized again in the inlined prefetch.
- Pass it as a promise into a provider whose hooks suspend with `use()`, inside the shell's Suspense boundary.
- Client code imports permission keys as plain strings, never the policy definitions.
- A client check only hides controls. Server Actions check again, and row-level security or the data layer enforces reads.

## Send the client only the session fields it uses

Anything passed to a Client Component lands in the RSC payload and the HTML, and Partial Prefetching repeats it in the inlined prefetch. Strip the session on the server to what the client reads (the user id, a few flags) before rendering, and give anything the UI displays (a name, an avatar) its own read. The [Data Transfer Objects](https://nextjs.org/docs/app/guides/authentication#using-data-transfer-objects-dto) rule stays primary.

As a second layer, enable [`experimental.taint`](https://nextjs.org/docs/app/api-reference/config/next-config-js/taint) and mark values where they are created: access and refresh tokens with `experimental_taintUniqueValue`, session and server-context objects with `experimental_taintObjectReference`. React then throws if one reaches a Client Component. Taint is a backstop, not the boundary.

## The tenant lives in a URL segment

In a multi-tenant app, put the organization in a URL segment below the root layout, such as `app/(app)/[orgSlug]/`. URL data is prefetchable; a tenant in a cookie is invisible to prefetching, and a tenant in a header is a `headers()` read that makes the shell request-time.

Do not make the tenant a root param. A second root layout forces a full document load when switching between shells, and `generateStaticParams` cannot list every tenant. Root params suit values with a small fixed set, such as the locale.

Key tenant data in one of two ways:

1. Pass the normalized slug into the `'use cache: private'` payload read. This is the simplest shape.
2. Resolve the slug to an id in a shared `'use cache'` lookup that reads no session, and key private caches, tags and permission checks on the id. A rename then updates the slug and the tenant's tags.

In both, an unknown slug never enters the private cache: the page calls `notFound()` outside the cache scope. When the existence of a tenant is private, a non-member gets `notFound()` too, not `forbidden()`.

Values derived from the host (a brand, a white-label theme) belong in a hidden root segment that the proxy inserts with a rewrite. Server Actions and Route Handlers have no root params, so a helper that reads one falls back to the host header, calling `unstable_rethrow(error)` in its catch before the fallback so prerender signals still propagate.

## Flags that change a static shell

A flag read with `headers()` or `cookies()`, or evaluated per request, makes the shell dynamic. Caching it per host leaves stale shells, and one flag change invalidates the whole shell. Choose by what the flag depends on:

- **Host only.** Precompute the combination in the proxy, encode it in a hidden route segment under the host segment, and let the root layout prerender each combination. Cap the number of such flags, because each one doubles the prerendered shells. The proxy reads flag definitions from an in-memory snapshot refreshed in the background, so only a cold start waits.
- **The signed-in user.** Evaluate inside `<Suspense>`, like any other session read.
- **The tenant.** Evaluate from the tenant in the URL, not from the request.

With Cache Components, `generateStaticParams` cannot return an empty list, so when the flag secret is missing (a local build), return one default code. A cookie the proxy sets in the same request is seen by precompute only from the next request, because precompute reads the original request's cookies. The [Flags SDK precompute guide](https://flags-sdk.dev/frameworks/next/precompute) covers the mechanics.

## Auth pages

Sign-in, registration, password reset and magic-link pages share one route group with one layout, and each page prerenders:

- The decorative column streams behind a static fallback, and the form sits behind a form-shaped skeleton.
- The proxy sends signed-in users away from these pages; the pages add no redirect checks of their own, which would make them request-time.
- A `returnTo` value is kept and sanitized to a same-origin path before anything redirects to it.
- Forms use `noValidate` and show inline field errors from the action state.

## Sign-in

After the sign-in action succeeds, the router cache and every prefetched shell still belong to the anonymous session.

- Enter the app with a document navigation, `window.location.replace(target)`, not `router.push()`.
- Keep the button pending and the form disabled until the page unloads, so a second click cannot submit again while the document loads.
- Resolve the landing page on the server and go there in one navigation: the user's preferred tenant, not sign-in, then root, then tenant.

## Sign-out

Sign-out has three places to clear, in this order:

1. The action signs out and invalidates the user's private cache tags.
2. The client removes user-scoped browser storage (drafts, list state, panel state) by key prefix.
3. A document navigation goes to the sign-in page. A plain form POST to a Route Handler that clears the cookie and answers `303` works too.

The document navigation matters: after a client-side sign-out, visited routes stay mounted in hidden `<Activity>` trees, and `<Activity>` keeps local state such as drafts across a user change, so the previous user's gated UI and typed text can stay in the DOM. A full reload clears all of it, as the [state and authentication](https://nextjs.org/docs/app/guides/preserving-ui-state#state-and-authentication) section of the preserving UI state guide says. Sign-out is the last item of the user menu, in the destructive style.

## Who wrote the cookie decides the invalidation

- **A Server Action wrote it.** Setting or deleting a cookie in an action clears the acting browser's client cache, so `updateTag()` or `refresh()` in the action is enough.
- **The browser auth client changed the session** (a client-side sign-in, or a token refresh after switching tenant). Call a Server Action that runs `refresh()`, then `router.refresh()` on the client after `router.push()`. Prefetched private shells stay in the router until the client refreshes.
- **The server changed the session and the browser does not know.** A browser auth client never sees a cookie change made by the server, and nothing tells the router either. Cover it with the session-sync island below.

## Keep open tabs in step with the session

A role change, a sign-out in another tab or a revoked session should reach open tabs without a reload. Mount one client island in the root layout, inside `<Suspense fallback={null}>`, that subscribes to the auth client's state:

- Auth events are coarse. A sign-in event can fire every time a tab is shown again, and a token-refresh event does not say whether the claims changed. On each event, compare a fingerprint of the claims that leaves out `exp`, `iat`, `nbf` and `jti`, and refresh server caches only when the fingerprint changes. Keep one refresh in flight.
- On sign-out inside a protected route, navigate to sign-in with a reason and a document navigation, so the page can say why and no hidden route keeps the old user's state.
- When the user can change without a reload (a tenant switch that changes identity, an impersonation start or end), key user-scoped forms and drafts by the user id, so React creates them again for the new identity.
- When the database holds a newer authorization version than the token, force one token refresh, so the next request carries the new claims.

Avoid refreshing in the browser and in the proxy at the same margin before expiry. After a tab wakes, the browser's refresh then races the router's prefetches through the proxy (36 requests in 3.3 seconds in one app); see `references/proxy.md` for prefetch requests and single-use refresh tokens.
