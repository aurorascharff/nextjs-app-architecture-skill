# Assistant

Decisions for an AI chat in an App Router app: a side panel that follows the user across routes, a full-page chat, and how both talk to the server. Streaming, tool and message APIs come from the AI library's docs (for example the AI SDK); this file only decides where each part lives.

## One runtime, two hosts

The full-page chat and the side panel use the same chat runtime and the same message, tool and approval components. Two implementations drift apart in streaming, approvals and rendering. The panel adds only the page context described below.

The full-page chat is a persistent split layout:

- The history list is an island in the layout, so it survives switching threads.
- The thread is the layout's `children`. Its page reads the thread id with `params.then()` like any other page.
- An access gate island inside `<Suspense fallback={null}>` renders nothing when access is allowed, so a denied caller never sees the thread.

Disable the panel trigger on the full-page chat route, so one thread is never live in two places.

## A light shell in the layout, the runtime on demand

The chat runtime (the AI client, a markdown renderer, a highlighter, tool and approval cards) is large. Imported by a persistent layout, it ships on every route.

- The trigger and a sized `<aside>` are part of the static shell.
- The runtime loads through [`next/dynamic`](https://nextjs.org/docs/app/guides/lazy-loading#loading-on-interaction) from a Client Component when the user first opens the panel, with a fallback the same size as the panel. A component that renders only after an interaction is already left out of prerendering, so it does not need `ssr: false`; add that only when a module it imports reads `window` or `document` on import (see [Rendering components only in the browser](https://nextjs.org/docs/app/guides/single-page-applications#rendering-components-only-in-the-browser)).
- Share one loader function between `next/dynamic` and the trigger's pointer enter and focus handlers, so the chunk starts downloading on intent and the first open does not wait for it. [Preloading in a hidden `<Activity>`](https://nextjs.org/docs/app/guides/lazy-loading#preloading-before-interaction) downloads the runtime on every visit; use it only when most users open the panel.
- The trigger renders disabled inside its own `<Suspense>` until access resolves.
- The panel width is a persisted UI preference restored on the client before paint, never read from cookies in the shell. A plain drag handle is enough; on small screens the panel is a sheet.

## Keep the panel mounted across navigations

Navigating away mid-answer must not lose the stream or the draft.

- The panel lives in the layout above `children`. No `template.tsx` and no pathname-derived `key` above it, since either remounts it on every navigation.
- When closed, keep it mounted in `<Activity mode="hidden">` rather than unmounting it.
- A hidden `<Activity>` cleans up effects, so the stream, the messages and the draft live in a store outside effects (the chat object of the AI library, or an external store), not in effect-owned state.
- Do not reset panel state unconditionally in an effect cleanup. In development, Strict Mode can run cleanup again when a hidden tree is shown, which discards updates received while it was hidden; reset from the handler that closes the panel or changes the thread instead ([State updated while hidden](https://nextjs.org/docs/app/guides/preserving-ui-state#state-updated-while-hidden)).

## Split the host context

One context holding open state, actions and page context re-renders every consumer when the panel opens. Split it in three:

- Stable actions (open, close, send, register context). Components that only call actions read this one and never re-render on open.
- Open state.
- Page context.

Lock it in with a test that renders a probe per context, toggles the panel and asserts each probe's commit count.

## Pages publish context through a client hook

The assistant should know the open record, the list filter and the selected rows. Refetching them in the panel duplicates reads, and a layout cannot pass page data down.

- A small client leaf on the page registers context segments through a host hook, updates them when its data changes, and unregisters on unmount and route change.
- Cap segments in count and size.
- Publish only data already on the page. The panel freezes a snapshot when the user sends, so the message matches what they saw.
- The server re-checks permissions for every id the assistant acts on. Context from the page is a hint, never an authorization.

## Transport and rendering

- Stream through a [Route Handler](https://nextjs.org/docs/app/api-reference/file-conventions/route), not a Server Action. [Server Actions are dispatched one at a time per client](https://nextjs.org/docs/app/guides/server-actions#sequential-dispatch-on-the-client), so a long stream would block every other action on the page.
- A streamed response ends at the route's [`maxDuration`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/maxDuration), and a client that disconnects loses the rest. When an answer can run longer, or must survive a crash or a reload, run the agent as a [durable background job](https://nextjs.org/docs/app/guides/background-jobs) (for example with Workflow SDK) and stream its progress to the page. `after()` is best-effort and is not retried, so it is not enough for work whose loss would be a bug.
- The client sends only the latest message. The server loads the authoritative history, so a reload or a second tab resumes the same thread.
- If response compression buffers the stream, tokens arrive in bursts. Send `Content-Encoding: none` on the stream response, or turn off compression for that route at the proxy, and check that chunks arrive incrementally.
- Heavy renderers (math, diagrams, syntax highlighting) load as separate chunks behind an error boundary, so one bad block does not break the thread.

## Tool writes and the page behind the panel

A tool call in the chat Route Handler that writes data calls [`revalidateTag(tag, { expire: 0 })`](https://nextjs.org/docs/app/api-reference/functions/revalidateTag) for server entries, since `updateTag()` only works in Server Actions. A Route Handler call invalidates server data without refreshing an open page's client cache, so the page behind the panel keeps showing its old data. Have the tool result name the domains it changed, and on the client mark those domains dirty in the same route-to-domain map used for other people's changes (`references/live-updates.md`). The current route then refreshes once if it shows them.

## Testing

Model-backed chat tests are slow and flaky. Script the stream instead and assert each state; see `references/testing.md`.
