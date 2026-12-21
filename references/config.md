# Config baseline

The `next.config.ts` this architecture assumes, and the settings that quietly undo it. Each option's mechanics live in its [config reference](https://nextjs.org/docs/app/api-reference/config/next-config-js); this page only decides which ones to set.

## The baseline

```ts
// next.config.ts
const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  reactCompiler: true, // components skip hand-written memoization
  typedRoutes: true,
  experimental: {
    authInterrupts: true, // forbidden() and unauthorized()
  },
};
```

- [`cacheComponents`](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents) and [`partialPrefetching`](https://nextjs.org/docs/app/api-reference/config/next-config-js/partialPrefetching) are one model; see `references/cache-components.md`. Set `partialPrefetching` explicitly, since leaving it unset logs a warning.
- [`reactCompiler`](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler) is off by default. Turn it on so components stay free of `useMemo`, `useCallback` and `memo` added only for render cost.
- [`typedRoutes`](https://nextjs.org/docs/app/api-reference/config/next-config-js/typedRoutes) turns a renamed or removed route into a type error. Watch typecheck time; see "Typed hrefs and typecheck time" in `references/pages-suspense.md`.
- [`experimental.authInterrupts`](https://nextjs.org/docs/app/api-reference/config/next-config-js/authInterrupts) enables `forbidden()` and `unauthorized()`. It is still experimental in 16.5, so keep `notFound()` as the fallback where the app cannot enable it.

## Do not set what is already the default

Read the defaults of the installed version before adding a flag: the config reference in the bundled docs, and `defaultConfig` in `node_modules/next/dist/server/config-shared.js`. In 16.5.0:

- `experimental.cachedNavigations` turns on with `cacheComponents`.
- `experimental.varyParams` and `experimental.optimisticRouting` are on.
- `experimental.instantInsights` validates in development at the `'warning'` level. Set it only to change that level.
- `experimental.durableUseCacheEntries` is on (it was opt-in in 16.4). It has no docs page; its typing says it keeps `'use cache: remote'` entries across deployments, and it is ignored in development and with webpack or Rspack. The [caching guide](https://nextjs.org/docs/app/getting-started/caching) still says no entry carries over between deploys because the cache key includes the build id, so do not depend on either behavior until you have checked what your cache handler keeps after a deploy.
- `experimental.prepareNavigation` is off; see `references/instant-navigation.md`.
- [`experimental.requestInsights`](https://nextjs.org/docs/app/guides/request-insights) is an opt-in development tool. Turn it on while diagnosing a slow request rather than leaving it in the baseline.

A flag copied from an old example keeps a default from moving forward with the framework. Give every flag that differs from the default a comment with its reason or the measurement behind it, and delete flags whose reason no longer holds after an upgrade.

Route segment config is narrower under Cache Components: route handlers do not support the `dynamic`, `dynamicParams`, `revalidate`, `fetchCache` or `runtime` exports, and [`dynamicParams`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/dynamicParams) is only available without Cache Components. Remove those exports during migration instead of carrying them over.

## Build settings

- Set [`typescript.ignoreBuildErrors`](https://nextjs.org/docs/app/api-reference/config/next-config-js/typescript) only when the typecheck runs as its own CI gate. Otherwise a type error ships.
- The Turbopack build cache is on by default and writes `.next/cache`. When CI never restores that folder, set [`turbopackFileSystemCacheForBuild: false`](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache) so builds do not write a cache nobody reads; when CI can restore it, [cache it](https://nextjs.org/docs/app/guides/ci-build-caching) instead.

## Settings that make the shell dynamic or heavy

### Content Security Policy and inline scripts

A nonce-based CSP [requires dynamic rendering](https://nextjs.org/docs/app/guides/content-security-policy): a nonce is minted per request, so routes it covers lose their static shell and Partial Prefetching. Choose the policy before choosing nonces:

- **A static policy sent as a header** from `headers()` in `next.config.ts`. It keeps static shells. Today it must allow the framework's inline scripts (`'unsafe-inline'` in `script-src`), which is the price of the static shell.
- **Hashes.** Experimental [Subresource Integrity](https://nextjs.org/docs/app/guides/content-security-policy#subresource-integrity-experimental) hashes script files at build time and keeps static generation. It covers files, not inline scripts, so an app's own inline scripts (a theme or preference script that runs before paint) need their `sha256-` hashes in the policy, computed at build time from the exact script text.
- **Static files.** Move the app's own before-paint scripts to a file under `public/` loaded with a blocking `<script src>` in the root layout, so a `script-src 'self'` policy covers them without a nonce or a hash.
- **Accept dynamic rendering** only when another requirement already forces request-time rendering on those routes.

The 16.5.0 CSP guide still says a nonce requires dynamic rendering. Revisit this when the guide documents a payload that no longer needs inline scripts.

### `inlineCss`

[`experimental.inlineCss`](https://nextjs.org/docs/app/api-reference/config/next-config-js/inlineCss) removes a stylesheet request but copies the CSS into every HTML document, where it cannot be cached across pages. Measure the document size of a cold load first; it pays off only for small, atomic CSS.
