# Proxy

Decisions for [`proxy.ts`](https://nextjs.org/docs/app/api-reference/file-conventions/proxy). The proxy runs before every matched document request, RSC request and prefetch, so its cost is paid many times per navigation. The file convention reference covers matchers, rewrites and cookies; `references/authentication.md` covers what pages and actions decide after it.

## Keep the work synchronous and in memory

The proxy may do:

- Host lookups in a frozen map, path rewrites as string edits, and cookie-only checks.
- Values from an in-memory snapshot that refreshes in the background, such as flag definitions, where only a cold start waits on the network. A refresh started with `waitUntil` is [best-effort](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#waituntil-and-nextfetchevent): it is not retried and stops at the time limit, which is fine for a cache but not for work that must finish.
- One exception: refreshing the session (below).

It makes no database or network call per request. A membership check, a profile read or a permission lookup belongs in the page or action that needs it.

Do not set a request header for data a page then reads with `headers()`. That read is a request-time hole that keeps the route out of the static shell and out of Partial Prefetching. Put the value in the URL instead: a hidden segment the proxy inserts with a rewrite, which the page reads as a param.

## Name the matcher

Write an explicit [matcher](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#matcher) and keep static files out of it: `_next/static`, `_next/image`, icons, `robots.txt`, `sitemap.xml`, the web app manifest (`.webmanifest`), and static `.html` files such as an offline fallback document. A missed file costs more than a wasted call: the manifest request refreshes the session, and an offline fallback document redirects to sign-in.

## Time each step

Add a `Server-Timing` entry per step to the proxy response (for example `proxy-i18n`, `proxy-session`, `proxy-flags`), measured with `performance.now()`. Browser DevTools then shows where proxy time goes on every request. Render and data time cannot go in this header, because a streamed page sends its headers before that work runs; measure those separately.

## Refresh the session here, and only here

A Server Component cannot write cookies, so a token refreshed during render is lost. Refresh in the proxy, where the response can set the new cookie, and keep render-time session reads verify-only.

Refresh tokens are often single-use. If the proxy refreshes on a prefetch, a prefetch racing the click can rotate the token, and the navigation then arrives with a spent one and signs the user out at random. Pick one of two safe shapes:

1. **Skip the refresh on prefetches.** Prefetch requests only get rewrites; the refresh, the unauthenticated redirect and admin prefix checks run on the real navigation. A session read must then give an expired or failed result a zero `stale`, so the prefetched shell does not keep a signed-out view.
2. **Refresh on every request** when the auth provider tolerates concurrent refreshes, through a reuse interval or a lock.

Next.js strips its own router headers, such as `next-router-prefetch`, from `request.headers` inside the proxy. Detect prefetches with the matcher's `has` and `missing` conditions, as the proxy reference's [negative matching example](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#negative-matching) does, or with headers the browser sets, such as `Sec-Purpose: prefetch`.

Keep the token small. Large claims split the session over several cookies, and cookies near the header size limit break redirects.

## Guards redirect on GET and HEAD only

Server Actions POST to the current page URL. A guest-only guard that sends signed-in users away from the sign-in page would also redirect the sign-in action's own POST, so sign-in breaks. Run redirect guards on `GET` and `HEAD` only.

## The proxy is a hint

A proxy redirect is an optimization. It fires only when the cookie or verified claims prove the request will fail, such as a missing session on a protected path. Pages, Server Actions, Route Handlers and the database still enforce access, because a request can skip the proxy through a matcher gap or a direct action call. The Authentication guide's [optimistic checks](https://nextjs.org/docs/app/guides/authentication#optimistic-checks-with-proxy-optional) section says the same.
