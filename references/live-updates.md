# Live updates

Decisions for showing other people's changes while a page is open: what a realtime message carries, what the client does with it, and when the route renders again. Transport mechanics (channels, presence, authorization) come from the realtime provider's docs; `references/cache-components.md` owns how a write invalidates server tags, and `references/app-shell.md` owns where the chrome badge island lives.

`updateTag()` and `refresh()` in a Server Action reach only the browser that ran the action. Everyone else keeps their client cache and prefetched shells until something tells them the data changed. This reference is that something.

## A message is a signal, not data

Subscribe to signals, not to row changes. A client that applies raw row changes leaks columns the user may not read, depends on the provider's row filters, and breaks when the table changes shape.

- Use a private channel per user and per tenant, authorized on the server. Never a public channel keyed by a guessable id.
- The message carries the actor, the domain or source table, and at most an id. It never carries row data.
- On a signal, refetch the small read the listening component owns (a count, a list page) through its normal read path, so authorization runs again. Coalesce bursts: wait about 150 ms after the first signal and refetch once.
- After a reconnect, reconcile once. When the provider can replay the messages missed while disconnected (Supabase Realtime broadcast replay, for example), apply the replay; refetch everything only when the replay cannot cover the gap.
- Drop your own echoes. Send a mutation id with each write and ignore the signal that carries it, so an optimistic update does not apply twice or animate twice under a View Transition.

A badge or a counter never calls `router.refresh()`. It refetches its own count; a route refresh renders the whole page again and drops the client router cache.

## Refresh the route only for domains it shows

Open lists and detail pages need a route refresh when someone else changes what they show. Calling `router.refresh()` on every message renders far too often, so scope and throttle it:

1. Keep one map from routes to the data domains they show, and from source tables to domains. A route or table missing from the map never refreshes.
2. A signal marks its domain dirty.
3. When the current route shows a dirty domain, refresh, at most once per interval per tab (30 seconds works for list pages), and never while the tab is hidden or a form field has focus. Run the deferred refresh on blur or when the tab is shown again.
4. Ignore the tab's own writes while it is visible; its action response already rendered the change.
5. A dirty domain that the current route does not show waits. The next navigation to a route that shows it refreshes once it lands.
6. After a reconnect that cannot replay, mark every domain dirty.

The same map serves other writers that bypass the page, such as an assistant tool call (see `references/assistant.md`).

## Keep subscriptions alive across hidden routes

Next.js keeps recently visited routes mounted in a hidden [`<Activity>`](https://nextjs.org/docs/app/guides/preserving-ui-state), and hiding a route cleans up its effects. A subscription opened in an effect therefore leaves and rejoins its channel on every in-app navigation, and each rejoin of a private channel pays authorization and a resync.

- Hold subscriptions in a store outside the route (a module-level client, a provider in a persistent layout) and ref-count them, or delay channel removal for a short linger so hide and show do not leave and rejoin.
- Do not reset state unconditionally in an effect cleanup, such as clearing an unread marker when the user leaves. In development, Strict Mode can run cleanup again when a hidden route is shown, which discards a signal that arrived while it was hidden. Clear it from the navigation handler instead ([State updated while hidden](https://nextjs.org/docs/app/guides/preserving-ui-state#state-updated-while-hidden)).
- When a hidden tab wakes, refresh the session before rejoining; a rejoin with an expired token is refused and can look like a permanent denial.
- The realtime client is large. Load the subscriber with `next/dynamic` after the shell renders instead of importing it into every persistent layout.

## Notification center

The bell is the most common live surface and the easiest to make expensive.

- The bell shows only the unread count, read by the chrome badge island (`references/app-shell.md`) and kept current by the signal rule above.
- The list loads on the first open, not on every navigation. Preload the list's chunk on pointer enter and focus of the bell so the first open is quick.
- Read the list through a GET Route Handler or a client data library (`references/single-page-applications.md`). Server Actions are for writes and run one at a time per client, so a list read through one queues behind every other action.
- A full notifications page reuses the same row component as the dropdown.
