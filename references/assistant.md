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
- The runtime loads through [`next/dynamic`](https://nextjs.org/docs/app/guides/lazy-loading) with `ssr: false`, from a Client Component, with a fallback the same size as the panel.
- The trigger renders disabled inside its own `<Suspense>` until access resolves.
- The panel width is a persisted UI preference restored before paint (`references/app-shell.md`). A plain drag handle is enough; on small screens the panel is a sheet.

## Keep the panel mounted across navigations

Navigating away mid-answer must not lose the stream or the draft.

- The panel lives in the layout above `children`. No `template.tsx` and no pathname-derived `key` above it, since either remounts it on every navigation.
- When closed, keep it mounted in `<Activity mode="hidden">` rather than unmounting it.
- A hidden `<Activity>` cleans up effects, so the stream, the messages and the draft live in a store outside effects (the chat object of the AI library, or an external store), not in effect-owned state.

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
- The client sends only the latest message. The server loads the authoritative history, so a reload or a second tab resumes the same thread.
- If response compression buffers the stream, tokens arrive in bursts. Send `Content-Encoding: none` on the stream response, or turn off compression for that route at the proxy, and check that chunks arrive incrementally.
- Heavy renderers (math, diagrams, syntax highlighting) load as separate chunks behind an error boundary, so one bad block does not break the thread.

## Tool writes and the page behind the panel

A tool call that writes data can call `revalidateTag()` for server entries, but the page open behind the panel keeps its client data, because the write did not come from that page's action. Have the tool result name the domains it changed, and on the client mark those domains dirty in the same route-to-domain map used for other people's changes (`references/live-updates.md`). The current route then refreshes once if it shows them.

## Testing

Model-backed chat tests are slow and flaky. Script the stream instead and assert each state; see `references/testing.md`.
