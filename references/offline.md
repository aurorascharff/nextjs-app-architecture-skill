# Offline

Decisions for apps that should survive a lost connection: which layer handles which failure, how writes stay safe when they are retried, what a service worker may store in a signed-in app, and how a new build reaches an open tab. Mechanics live in the [offline support guide](https://nextjs.org/docs/app/guides/offline-support), the [`useOffline`](https://nextjs.org/docs/app/api-reference/functions/use-offline) and [`experimental.useOffline`](https://nextjs.org/docs/app/api-reference/config/next-config-js/useOffline) references, and the [Progressive Web Apps guide](https://nextjs.org/docs/app/guides/progressive-web-apps). `useOffline` is experimental in Next.js 16.5.

## Three layers, decided separately

| Layer | What it covers | When an app needs it |
| ----- | -------------- | -------------------- |
| Connectivity: `experimental.useOffline` and `useOffline()` from `next/offline` | Short drops in a running tab. Failed navigations, prefetches and Server Actions stay pending and run again once the connection returns. Your own `fetch()` calls and client data libraries keep their own retry policy. | Every app that has Cache Components and Partial Prefetching, or `loading.tsx`, since the prefetched App Shell is what renders offline. |
| Service worker | Installation, a cold start without a network (a fallback document), and push. | Installable apps, and apps that send push. |
| Local data: a sync engine or an offline database | Reading and writing records while offline for a long time. | Only when users must work offline for long. It is a separate architecture decision, and this reference does not cover it. |

Most apps need only the first two. Do not add a service worker cache to make soft navigations work offline; the connectivity layer and the prefetched App Shell already do that.

## Make retried writes safe

With `experimental.useOffline`, a Server Action that was in flight when the connection dropped runs again when it returns. If the first request reached the server and only the response was lost, the write runs twice.

- A write that must not run twice (a create, a payment, a sent message) takes a submission key. Create the key when the user submits, not when the form renders, so a second deliberate submit gets a new key.
- The action authorizes the request as usual, then looks the key up. When the first run has finished, it returns that run's stored result. Keep stored results for a few minutes, longer than a realistic outage in a running tab.
- A replay that arrives while the first run is still going waits briefly for it, then fails with a conflict the client can show.
- A write that is safe to repeat (set a field to a value, mark something read) needs no key.

## Pause clients that do not know about connectivity

The connectivity layer only covers framework requests. While offline, an auth client keeps its refresh timer running, a realtime client keeps reconnecting, and a client data library spends its retries. Bridge them from one small client island that reads `useOffline()`:

- While offline, stop the auth auto-refresh and disconnect realtime (for example Supabase's `auth.stopAutoRefresh()` and `realtime.disconnect()`), and tell the client data library it is offline.
- When the connection returns, restart the refresh, reconnect, and reconcile once: refetch what the open view shows instead of trusting the messages missed while offline.

## Service worker cache policy for signed-in apps

Generic PWA recipes cache navigations or use stale-while-revalidate everywhere. In a signed-in app that can leave one user's pages readable by the next user of the device, and serve an old build's RSC payloads after a deploy.

- Never store navigations, RSC payloads, API responses, or any response whose `Cache-Control` includes `private` or `no-store`.
- Never replay a `POST` from the worker. The connectivity layer already holds Server Actions and retries them with the cookies of the moment it retries.
- Precache only a public, self-contained fallback document and its own assets, and serve it when a navigation fails offline. Turn on navigation preload so a network navigation does not wait for the worker to start.
- Keep navigations that other services answer on the same origin (an API, a docs site, a rewrite to another deployment) out of the fallback.
- Register the worker in production builds only.

Build files under `/_next/static` are the one thing worth caching, because a prefetched App Shell needs its client chunks offline and the HTTP cache is evicted under storage pressure:

1. Match same-origin `GET` requests under `/_next/static/`, and skip `/_next/static/service-worker/`, which Next.js serves at a stable URL that must revalidate.
2. Store a response only when it is a same-origin `200` whose `Cache-Control` includes `immutable`, so a version-skew `404` or an error page never lands in the cache.
3. Keep build files in their own cache, bounded by entry count and age (for example 512 entries and 30 days), and drop that cache when storage runs out instead of failing the request.
4. Do not clear it when a new worker activates. Open tabs on the previous build still request that build's chunks.
5. Give the cache a versioned name that changes only when the matching rule or the stored format changes, and delete unknown versions on activate.
6. Serve these URLs cache first. Stale-while-revalidate and network first only cost requests, because a hashed URL never changes.

Known gap: a chunk that no session has loaded still fails offline. Precache the chunks that cached documents name, or accept the gap. An app whose worker serves no cached document can accept it.

## Updates reach a tab through a document reload

An open tab's router keeps the previous build's shells and chunk references until the document reloads, so a new build reaches that tab only through a reload. `router.refresh()` is not enough: it keeps the old client bundle.

- When a new worker is found, show a prompt. On accept, reload the document.
- Keep `skipWaiting()` off when the worker stores anything tied to one build. On accept, message the waiting worker to skip waiting and reload on `controllerchange`, with a short timer as a fallback. A worker that stores only immutable build files and the public fallback document may activate at once, because the old tab can still load its own chunks.
- Register one worker script path per scope. Another script registered for the same scope replaces the registration, so caching and push share one worker.
- Serve the worker script with `Cache-Control: no-cache, no-store, must-revalidate`, as the PWA guide's header example does, so the browser always fetches the newest worker.
- Do not register the worker under `next dev`. Unregister one left over from a production run and clear its caches, since it serves old chunks against the dev server.

## UI and tests

Offline-aware UI (the banner, fallbacks and held submits) is in `references/ux-patterns.md`. Offline tests run against a production build; see `references/testing.md`.
