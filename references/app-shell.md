# App shell

Decisions for the chrome that persists across routes in a large app: the header, sidebar, breadcrumbs, badges, banners, theme, and persisted UI preferences. The shell renders on every route, so every read and every client import in it is paid on every navigation and in every prefetched App Shell. `references/pages-suspense.md` owns boundary placement inside pages; this file owns the layout that wraps them.

Related references: session reads and the permission snapshot are in `references/authentication.md`; realtime refresh and the assistant panel are in `references/live-updates.md`; prefetch budgets and skeleton weight are in `references/instant-navigation.md` and `references/components.md`.

## Chrome renders as slots, never before children

A group layout that awaits the banner, breadcrumbs, sidebar, or counts before rendering `children` makes every navigation wait for the slowest chrome read. Instead, render one persistent shell component from the group layout that takes each piece of chrome as a slot:

```tsx
// app/(app)/layout.tsx
export default function AppLayout({ children }: LayoutProps<'/'>) {
  return (
    <AppShell
      banner={
        <Suspense fallback={null}>
          <ImpersonationBanner />
        </Suspense>
      }
      breadcrumb={
        <Suspense fallback={<BreadcrumbFallback />}>
          <Breadcrumb />
        </Suspense>
      }
      sidebar={
        <Suspense fallback={<SidebarFallback />}>
          <Sidebar />
        </Suspense>
      }
    >
      {children}
    </AppShell>
  );
}
```

- Each slot is its own `<Suspense>` boundary with its own fallback, and `children` sits outside all of them, so the page streams without waiting for chrome.
- `fallback={null}` is reserved for slots that are usually empty (an impersonation banner, an access gate whose success renders nothing). Keep those in a short named list, and give every other slot a shaped fallback. The streaming guide's [Choosing a fallback](https://nextjs.org/docs/app/guides/streaming#choosing-a-fallback) draws the same line: an empty fallback only where showing nothing is intentional.
- Reads that several slots share (the current user, the access snapshot) start once and are passed to each slot as the same promise, or come from one private cache entry that every slot reads. No slot starts its own copy of the session or profile read.

## The sidebar fallback is real navigation

A fallback of grey bars cannot be clicked, and the swap to the real sidebar moves every item. Render the fallback from the static navigation config instead: the search trigger, the entries that need no permission, and the current section's back link. Only the personalized part (permission-filtered entries, counts, the organization switcher) streams.

- Keep `usePathname()` out of the fallback. With dynamic segments the pathname is unknown at prerender, so reading it there fails the build or makes the fallback request-time. Derive the active section on the server, from the route segment that renders the slot.
- The fallback and the streamed sidebar share one outer frame component, so the width, padding, and header do not change when the content arrives.

## One navigation config

The sidebar, the command palette, and the breadcrumbs each need the route list. Three lists drift: a page appears in the menu but not in search, or a label differs between them. Keep one typed module that lists every entry with its `href`, label key, icon, required permission, and navigation mode, and have all three read it.

- The server filters the entries by permission and passes plain serializable items to client leaves: no functions, `RegExp`, or components. Pass icons as keys, or as already rendered elements.
- The navigation mode (app, admin, account) derives from the pathname, not from separate state.
- Hiding an entry is not access control. The page, its actions, and the database still decide.

## Pathname-dependent chrome lives in small leaves

Active link styles, breadcrumbs, and titles depend on the pathname. Making the whole top bar or sidebar a Client Component to read it moves their markup and imports into the client bundle. Keep them Server Components and read the pathname in small leaves:

- A `NavLink` leaf reads `usePathname()` and sets `aria-current="page"` on the active link. Everything else in the sidebar stays on the server.
- The breadcrumb fallback shows labels from the route pattern, without `usePathname()`. The resolved breadcrumb, which may need record names, streams in its own island.
- One shell component sets `document.title` from the resolved breadcrumb labels. Pages whose titles matter for sharing or search keep [`generateMetadata`](https://nextjs.org/docs/app/api-reference/functions/generate-metadata).

## Badge counts are their own island

Badge counts (unread messages, open tasks, notifications) change far more often than the session and access data the shell also reads. If they share one cache entry, every new message either expires the access data or the badges show stale numbers.

- Read the counts in their own private cache entry with a short lifetime, tagged with the domains they count, separate from the current-user and access entry. A new message then expires the badges and nothing else.
- Mount the badge island in the group layout so its result arrives with the navigation payload. A small client sync component puts the counts into a chrome context; badges render nothing until the counts arrive, and cap the display (`99+`).
- Live updates come from a realtime signal that refetches the counts, not from polling or `router.refresh()` (see `references/live-updates.md`). The realtime client is often a large chunk; load the subscriber leaf lazily so it does not join the first-load bundle of every route.

## Responsive chrome is CSS

The server cannot know the viewport. Branching server HTML on the user agent or a media query makes the shell request-time or mismatches it on hydration.

- Express the mobile and desktop layouts in CSS. The mobile drawer's open state is client state.
- A `useIsMobile` hook resolves only after mount, and renders the same tree as the server until then. For a piece of chrome that exists only in the browser, [`use(browser())`](https://nextjs.org/docs/app/guides/single-page-applications#rendering-components-only-in-the-browser) inside a `<Suspense>` with a server fallback is simpler than a mount flag or `next/dynamic` with `ssr: false`.
- Close the drawer from the navigation handler (`onNavigate` on its links), not from an effect cleanup. A route left behind stays mounted in a hidden `<Activity>`, and Strict Mode can run cleanup again when it is shown, so an unconditional reset there can discard state. A native popover in the chrome closes in a `useLayoutEffect` cleanup that calls `hidePopover()`, so it is not open when the route comes back. See [Preserving UI state](https://nextjs.org/docs/app/guides/preserving-ui-state).
- Use `dvh` units and safe-area insets (`env(safe-area-inset-top)`), so a standalone PWA or a mobile browser bar does not clip the top bar or a bottom composer.

## Persisted UI preferences

Sidebar collapsed state, panel width, density, and theme need the right first paint. Reading them with `cookies()` in the shell makes the whole shell request-time and drops it from the static and prefetched shells.

- The client writes the preference (a client-only cookie or `localStorage`), and the server always renders the default.
- A small inline script inside the element it controls restores the stored value before paint, through data attributes (`data-sidebar="collapsed"`) that CSS reads. Put `suppressHydrationWarning` on that element only. Render the script through one `'use client'` helper, as in [Preventing flash before hydration](https://nextjs.org/docs/app/guides/preventing-flash-before-hydration#extracting-a-reusable-component): it avoids React's script warning and also works when a Server Component imports it.
- React state reads the stored value after mount.
- An inline script needs a Content Security Policy decision, because a nonce-based policy forces dynamic rendering. See `references/config.md`.

## Theme

The resolved theme is unknown on the server and during prerender. Treat it like any other persisted preference.

- **No flash, no server read.** The theme provider mounts from the root layout and injects an inline script that sets the theme class on `<html>` before first paint. `<html>` gets `suppressHydrationWarning`. The stored theme lives in `localStorage` or a cookie that only the inline script reads; reading it with `cookies()` in the root layout makes every segment below it request-time. Disable CSS transitions while the theme switches, so colors do not animate.
- **Theme in CSS, not in render branches.** A component that branches on `useTheme()` during render mismatches on hydration or flashes. Use `dark:` variants and CSS variables; render both image variants and switch with CSS, or use `<picture>` with `prefers-color-scheme`; let charts read colors from CSS variables. Read the theme in JavaScript only after mount, and only where the value itself is needed.
- **Browser chrome follows the theme.** Set `color-scheme` per theme so form controls and scrollbars match. Export light and dark [`themeColor`](https://nextjs.org/docs/app/api-reference/functions/generate-viewport#themecolor) entries with media queries from `viewport`, and have the theme provider update the `theme-color` meta when the chosen theme differs from the system one. In standalone PWA mode, give `<html>` the background of the top chrome for each theme.
- **Error documents carry the theme too.** [`global-error`](https://nextjs.org/docs/app/api-reference/file-conventions/error#global-error) and [`global-not-found`](https://nextjs.org/docs/app/api-reference/file-conventions/not-found#global-not-foundjs-experimental) render without the root layout, so they get no theme script, fonts, or global styles. Each renders its own `<html>` and `<body>` with the theme provider, fonts, and global styles; share that document wrapper with the root layout so the three cannot drift.

## Heavy records are routes, not dialogs

A create or edit flow for a heavy record inside a dialog loses the deep link, the skeleton, prefetching, and the back button, and pushes its open state into a global store. Make heavy flows routes. Keep dialogs for destructive confirmation and small records. When a dialog should open over a list and still have its own URL, use an [intercepting route](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes).

## UI kit boundaries

Some UI kit choices change the bundle and the static shell:

- Vendored registry code (shadcn/ui and similar) stays as published. An update is a re-add, not a merge; put app changes in a wrapper.
- The shared UI package imports no i18n runtime, no Next.js modules, and no permission code. Primitives get their labels from one provider at the root, so the package stays usable from any layer and does not pull those runtimes into every client chunk.
- A link styled as a button is a `Link` with the button class helper, rendered in a Server Component, not a client button that wraps a link.
- Which component to use belongs to the UI kit's own skill (for shadcn/ui, the shadcn skill). This skill only decides where it renders.

Design rules that a regular expression or lint rule can check (a forbidden class, a banned primitive import, a hand-built panel that duplicates a primitive) belong in a guard test or lint rule, not only in prose in a design file. Prose rules drift; a failing check does not.
