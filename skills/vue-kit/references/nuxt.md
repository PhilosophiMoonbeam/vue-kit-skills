# Nuxt

First-class host guide for **Nuxt 4.7.1 + Vue 3.5.47** with the default Nitro 2 server, for new applications and ordinary extension work. The current local catalogue is source-reviewed against this tuple; the [recorded strict check, build and SSR/API results](#route-rules-privacy-and-deployment) are for older tuples. Nuxt owns bootstrap, file routing, SSR, payload transfer and the server engine; do not create a second Vue app, Router, Pinia instance or SPA hydration pipeline. Use [migration](migration.md#nuxt-3-to-4-migration) for an actual Nuxt 3 upgrade, and add [selected Nuxt integrations](nuxt-integrations.md) only for the features you need.

For an existing or explicitly selected OpenVue application, use [the official OpenVue Nuxt-module profile](openvue-setup.md#official-nuxt-module-complete-separate-application) after this host guide, then select only the needed [OpenVue capability owner](openvue.md#read-only-the-owner-needed). It is a separate UI profile, not a reason to install a second bootstrap or combine UI plugins.

## Start and generated types

Use **Bun 1.4.5** for package management, tooling and the Nitro server in this new-project profile. For the rolling starter, run `bunx --bun create-nuxt@latest catalog-app --packageManager=bun --no-install`, then align the generated manifest and scripts with the exact profile below before installing. The scaffold CLI and starter evolve independently of the pinned framework. Keep one authoritative `bun.lock`; preserve an incumbent application's selected package manager and lockfile instead of converting it during unrelated work. [Official installation](https://nuxt.com/docs/4.x/getting-started/installation), [Nuxt 4.7.1 manifest](https://registry.npmjs.org/nuxt/4.7.1), [Vue 3.5.47 manifest](https://registry.npmjs.org/vue/3.5.47).

Alternatively, create an empty directory with the complete files in this guide. Complete root `package.json` for that local catalogue:

```json
{
  "name": "nuxt-local-catalogue",
  "private": true,
  "type": "module",
  "packageManager": "bun@1.4.5",
  "engines": { "bun": "1.4.5" },
  "scripts": {
    "dev": "bun --bun nuxt dev",
    "postinstall": "bun --bun nuxt prepare",
    "typecheck": "bun --bun nuxt prepare && bun --bun vue-tsc --build --noEmit",
    "build": "bun --bun nuxt build",
    "preview": "bun --bun nuxt preview"
  },
  "dependencies": {
    "nuxt": "4.7.1",
    "vue": "3.5.47"
  },
  "devDependencies": {
    "@types/bun": "1.4.5",
    "rolldown": "1.3.4",
    "typescript": "6.0.3",
    "vue-tsc": "3.3.14"
  }
}
```

Run `bun install` in that new directory. Check the resolved graph in `bun.lock`: `@nuxt/vite-builder@4.7.1` declares `vite ^8.4.0` and `@vitejs/plugin-vue ^6.0.11`; this profile selects Vite **8.4.1** and plugin-vue **6.1.1**. Rolldown **1.3.4** is the highest published release in the overlap of Nuxt's required `^1.1.5` peer and Vite 8.4.1's `~1.3.4` dependency. `@nuxt/nitro-server@4.7.1` declares `nitropack ^2.14.0`; check that it resolves to **2.14.0**. Retain the reviewed lock and replay it with `bun install --frozen-lockfile`; ranges alone are not exact pins. Do not import the standalone SPA's Vite or Router setup or add `nitro` to this manifest. [Nuxt Vite builder](https://registry.npmjs.org/@nuxt/vite-builder/4.7.1), [Vite](https://registry.npmjs.org/vite/8.4.1), [plugin-vue](https://registry.npmjs.org/@vitejs/plugin-vue/6.1.1), [Rolldown](https://registry.npmjs.org/rolldown/1.3.4), [Nuxt Nitro 2 builder](https://registry.npmjs.org/@nuxt/nitro-server/4.7.1), [nitropack](https://registry.npmjs.org/nitropack/2.14.0).

The scripts force Bun even when a CLI's shebang names Node. `bun run postinstall` regenerates types after configuration/module changes when needed; `bun run dev` serves the application. Run `bun run typecheck` (prepare, then explicitly run the checker under Bun against all project references) and `bun run build` before deployment: the development server is not a typecheck. `@types/bun` is the direct development type dependency; the resolved graph supplies the Node compatibility declarations used by Nuxt's generated `node` context. Neither those declarations nor this launch path require system Node. If running Nuxt under **Node** instead, its upstream engine is `^22.22.3 || ^24.15.0 || >=26.0.0`; use your host's Node commands and matching deployment preset, not the Bun scripts and Bun server entry below. Do not commit `.nuxt/`, `.output/` or secrets. Complete root `tsconfig.json`:

```json
{
  "files": [],
  "references": [
    { "path": "./.nuxt/tsconfig.app.json" },
    { "path": "./.nuxt/tsconfig.server.json" },
    { "path": "./.nuxt/tsconfig.shared.json" },
    { "path": "./.nuxt/tsconfig.node.json" }
  ]
}
```

Preparation creates the app (Vue/browser), server (request runtime), shared (both) and node (configuration/build) TypeScript contexts, including auto-import and route declarations. The generated `node` context does not select the JavaScript runtime. Do not replace these contexts with the bundled Vite SPA tsconfig, manually edit generated files, or import browser composables into server/shared code. Extend generated options via `typescript.tsConfig` or the matching `appTsConfig`, `serverTsConfig`, `sharedTsConfig`, `nodeTsConfig` in Nuxt config. [Generated project references](https://nuxt.com/docs/4.x/directory-structure/tsconfig), [exact 4.7.1 configuration declarations](https://unpkg.com/@nuxt/schema@4.7.1/dist/index.d.mts).

## What changed in Nuxt 4.7

- [Nuxt 4.7.0](https://github.com/nuxt/nuxt/releases/tag/v4.7.0) requires Vue `^3.5.46`, moves to Nuxt CLI 4.1 and replaces bundled Nuxt DevTools with an onboarding module. DevTools is not needed for this recipe. Template diagnostics now flag unmatched static `<NuxtLink>` targets; use `external` for links to server routes, public files or other sites. Prefer explicit fetch use over assuming `globalThis.$fetch` is always installed on the client.
- Recheck route rules under the deployed base path, including extracted payload and catch-all routes. Nuxt 4.7.0 fixes payload rule inheritance, catch-all matching and a dev-only runtime-config exposure; purge any previously shared user-specific payloads at the CDN/edge. [Nuxt 4.7.1](https://github.com/nuxt/nuxt/releases/tag/v4.7.1) restores the entry module preload, fixes async-data addon promise handling on WebKit, and retains the Nitro v2 SWR default in the **v3 compatibility layer**. Set a concrete `devServer.allowedHosts` allowlist for dev tunnels and only opt into `X-Forwarded-Proto` trust behind a proxy that overwrites it.
- [Nitro 2.14.0](https://github.com/nitrojs/nitro-v2/releases/tag/v2.14.0) reports linking pages for failed prerenders, respects nested `cache: false` rules and does not apply route-rule `Cache-Control` headers to thrown errors. [Vue 3.5.47](https://github.com/vuejs/core/blob/v3.5.47/CHANGELOG.md#3547-2026-12-03) fixes SFC type re-export resolution and several SSR, hydration and Suspense cases. Neither release note is a retest of this catalogue.

### Nitro v3 is a separate experiment

Nuxt 4.7 supports an **experimental** Nitro v3 opt-in: in a separate branch, add the `nitro` package (the [4.7.1 v3 builder's optional peer](https://registry.npmjs.org/@nuxt/nitro-v3-server/4.7.1) is `^3.0.261103-rc`). An app declaration selects v3 even if the app also declares `nitropack`; if it declares neither, a workspace root declaring just one can select the major. No `server.builder` or Nuxt 5 compatibility flag is needed. For the stable catalogue, keep it in a v2 workspace or standalone, and do not declare `nitro`; to leave the experiment, remove that declaration and check the workspace, lock and generated output.

On Nuxt 4 defaults, `nitroLegacy` keeps legacy h3 v1/Nitro 2 imports, auto-imports and selected hooks working on v3; disable it in the experiment to find remaining legacy consumers. The layer does **not** restore v2 route matching or header precedence: a v3 `*` can span segments, multiple wildcard patterns can fail the build, and rule headers can override handler headers. Recheck modules, explicit server dependencies, generated server types, runtime config and the deployment preset. Do not mix v3-only service examples or `nitro/h3` imports into the stable Nitro 2 recipe. [Testing Nitro v3](https://nuxt.com/docs/4.x/getting-started/upgrade#testing-nitro-v3), [4.7.1 selection source](https://unpkg.com/@nuxt/schema@4.7.1/dist/index.mjs).

## Directories, layers and aliases

Nuxt 4 defaults to `app/` (`app.vue`, `pages/`, `layouts/`, `middleware/`, `plugins/`, `components/`, `composables/`, `utils/`, `assets/`). Keep `nuxt.config.ts`, `server/`, `public/`, `shared/`, `modules/` and `layers/` at the project root. Public assets are served unchanged; never put secrets there. `shared/types/` and `shared/utils/` must remain usable by both runtimes.

`~`/`@` resolve to `srcDir` (normally `app/`); `~~`/`@@` resolve to the root; `#shared` addresses shared code. Use `nuxt.config.ts` aliases rather than overwriting generated TypeScript paths. Respect an incumbent `srcDir`, `serverDir` and layer structure rather than blindly moving directories. Layers compose reusable Nuxt configuration/source through `extends` or automatically registered `layers/`; the application overrides extended layers, and earlier `extends` entries have higher priority. Resolve a layer's own filesystem paths relative to that layer (for example with `fileURLToPath(new URL('./assets/theme.css', import.meta.url))`), not the consuming application's `~`. Audit conflicting components, routes and modules. [Directory migration](https://nuxt.com/docs/4.x/getting-started/upgrade#new-directory-structure), [layers](https://nuxt.com/docs/4.x/guide/going-further/layers), [aliases](https://nuxt.com/docs/4.x/api/nuxt-config#alias).

## Pages, layouts and middleware

`app/pages/index.vue` is `/`; `catalog/[id].vue` is `/catalog/:id`; `[...slug].vue` is a catch-all. Nested pages render children through `<NuxtPage />`. The root composes `<NuxtLayout><NuxtPage /></NuxtLayout>`; a layout renders its slot. Keep a single element root in pages/layouts when using transitions. `definePageMeta({ layout: 'default', middleware: 'catalog-redirect' })` belongs in a page, not its layout. Use `<NuxtLink>` and Nuxt's `useRoute`/`navigateTo`, not a separately installed router or the raw vue-router `useRoute` with different update timing. [Pages](https://nuxt.com/docs/4.x/directory-structure/app/pages), [layouts](https://nuxt.com/docs/4.x/directory-structure/app/layouts).

Complete optional `app/middleware/catalog-redirect.ts` (not required by the catalogue fixture). Attach its name only to pages that actually need this redirect:

```ts
export default defineNuxtRouteMiddleware((to) => {
  if (to.path === '/catalog') return navigateTo('/catalog/1', { replace: true })
})
```

Named middleware runs when selected; `.global.ts` runs globally. Return/await redirects or return `abortNavigation()`; do not continue a guarded operation after redirecting. Use `to`/`from` inside middleware rather than `useRoute`. Middleware can run on the server and again during client hydration/navigation; avoid non-idempotent effects. Vue route middleware is navigation policy, **not API authorization**. `server/middleware/` runs in the HTTP request pipeline and is a different contract. [Route middleware](https://nuxt.com/docs/4.x/directory-structure/app/middleware).

## Request context and state

Call Nuxt composables in component setup, Nuxt plugins, route middleware or a composable invoked synchronously from those contexts. Do not call `useNuxtApp`, `useRuntimeConfig` or `useState` at module scope or from an arbitrary delayed callback. Supported transformed contexts preserve context across their `await`; an arbitrary async utility does not acquire that guarantee. Capture the needed instance/value before leaving the context; `nuxtApp.runWithContext` is an explicit escape hatch, not global request storage. Plugins create request-owned services inside `defineNuxtPlugin` and return `{ provide: { service } }`; browser-only libraries belong in `.client.ts` plugins. [Auto-import context](https://nuxt.com/docs/4.x/guide/concepts/auto-imports), [Nuxt app](https://nuxt.com/docs/4.x/api/composables/use-nuxt-app).

`useState('catalog-view', () => 'list')` is payload-backed, request-isolated shared app state. Keep its contents serializable and public: never store secrets, functions, class instances or a session proof. Module-level mutable refs leak across SSR requests. Component-only state remains a local ref; fetched server state remains in its data owner. Use [the official Pinia Nuxt integration](nuxt-integrations.md) when domain state/actions warrant Pinia; do not mirror the same remote record in both owners. `callOnce` can own deliberate once-per-app initialization/store actions, not a hidden mutation inside an async-data read. [State](https://nuxt.com/docs/4.x/api/composables/use-state), [callOnce](https://nuxt.com/docs/4.x/api/utils/call-once).

## Data, payload and cancellation

- Use Nuxt `useFetch` for URL reads, `useAsyncData` for a custom async read, and `$fetch` for an event-triggered mutation. A bare `$fetch` in universal setup can fetch once on the server and again during hydration; the data composables transfer results through Nuxt's payload.
- Make URLs/keys reactive and encode every dependency that changes the result. An interpolated setup-time string is a snapshot. Same-key callers share `data`, `error` and status; their handler, `deep`, `default`, `transform`, `pick`, `getCachedData`, `middleware` and serialization contracts must agree. Keys identify data, not authorization.
- Handle `idle`, `pending`, `error`, `success` and absent data explicitly. `lazy: true` permits nonblocking client navigation, not instantly resolved data; `server: false` defers initial data until client hydration, even if setup awaits the composable. `immediate: false` skips the initial read, not all watcher-triggered reads; for manual-only `useFetch`, also set `watch: false` and call `execute()`.
- Nuxt 4 data is shallow by default: replace snapshots, or deliberately select `deep: true` when nested mutation is required. Do not expect changing `data.value.item.title` to notify shallow consumers.
- `dedupe: 'cancel'` cancels the earlier overlapping execution; `'defer'` reuses pending work. Neither is durable HTTP caching or an authorization boundary. Forward `useAsyncData`'s supplied `signal` to the actual transport; cancellation cannot undo an already committed server mutation.
- The returned `clear()` signals cancellation for that owner's current read, clears data/error and returns to idle/default state. `clearNuxtData(key)` clears matching payload/state and pending bookkeeping but **does not signal cancellation** in 4.7.1. For identity teardown, call each owner's `clear()` or abort its owned transport controller **before** namespace invalidation. A predicate passed to `clearNuxtData` enumerates payload keys, not every running request. Reset identity-bound caches/state before enabling the next identity.
- In 4.7.1, the default cache lookup uses the payload during hydration and extracted static data only for the `initial` cause otherwise. A reactive key change can use `initial`; a watched-dependency refresh (`watch`), manual `refresh()`/`execute()` or `refreshNuxtData()` does not reuse the default static cache. `refreshNuxtData(key)` targets active subscribers; a custom `getCachedData` must deliberately honor the cause and invalidation policy. Payload reuse does not prove fresh backend data.
- In production SSR, async data masks an untrusted handler rejection as a generic 500 in `error`; a status-bearing `$fetch` HTTP error can keep its visible details. Keep API bodies and errors safe to send and use explicit Nuxt `createError` for deliberately public errors. Test document errors separately from a page's inline fetch failure.
- A handler must return a defined usable result and remain free of store mutations/other side effects. A custom wrapper should return the data composable rather than awaiting it internally.

[useFetch](https://nuxt.com/docs/4.x/api/composables/use-fetch), [useAsyncData](https://nuxt.com/docs/4.x/api/composables/use-async-data), [4.7.1 async-data source](https://github.com/nuxt/nuxt/blob/v4.7.1/packages/nuxt/src/app/composables/asyncData.ts), [fetch source](https://github.com/nuxt/nuxt/blob/v4.7.1/packages/nuxt/src/app/composables/fetch.ts), [error trust check](https://github.com/nuxt/nuxt/blob/v4.7.1/packages/nuxt/src/app/error.ts).

Contextual **alternative** setup fragment for `app/pages/catalog/[id].vue`, replacing that page's `useFetch` declaration below, with its existing `id` computed and `CatalogItem` type. It is not a second simultaneous owner. Capture `useRequestFetch()` synchronously so the custom read forwards the current SSR request context to the local route:

```ts
const requestFetch = useRequestFetch()
const { data, status, error, refresh } = await useAsyncData(
  () => `catalog:${id.value}`,
  (_nuxtApp, { signal }) => requestFetch<CatalogItem>(
    `/api/catalog/${encodeURIComponent(id.value)}`,
    { signal },
  ),
  { deep: false, dedupe: 'cancel' },
)
```

Relative `useFetch` automatically uses request-aware fetching during SSR; bare server `$fetch` does not forward browser cookies automatically. Forward only necessary headers to trusted destinations, never wholesale cookies/authorization to a user-supplied origin. Response `Set-Cookie` from an internal request is not automatically propagated to the browser response. [Request fetch](https://nuxt.com/docs/4.x/api/composables/use-request-fetch).

## Local catalogue example

This is a complete, deterministic, read-only local application, not a backend/authentication mock or a persistence claim. Assemble these files with the package/tsconfig above; no external service, credential or UI library is required. Open `/`, then `/catalog/1`; `/catalog/2` has another known record, `/api/catalog/3` returns 404, and `/api/catalog/invalid` returns 400. The API validates independently of page navigation. All Vue/Nuxt helpers in SFCs are generated auto-imports; server helpers are explicitly imported.

Complete `nuxt.config.ts`:

```ts
import { defineNuxtConfig } from 'nuxt/config'

export default defineNuxtConfig({
  typescript: { strict: true },
  runtimeConfig: {
    catalogSecret: '',
    public: { catalogTitle: 'Local catalogue' },
  },
  nitro: { preset: 'bun' },
  routeRules: {
    '/catalog/**': { headers: { 'cache-control': 'private, no-store' } },
    '/api/catalog/**': { headers: { 'cache-control': 'private, no-store' } },
  },
})
```

Complete `shared/types/catalog.ts`:

```ts
export interface CatalogItem {
  id: string
  title: string
}
```

Complete `server/api/catalog/[id].get.ts`:

```ts
import { createError, defineEventHandler, getRouterParam } from 'nuxt/server'
import type { CatalogItem } from '#shared/types/catalog'

const titles: Readonly<Record<string, string>> = {
  '1': 'Component contracts',
  '2': 'Effect ownership',
}

export default defineEventHandler((event): CatalogItem => {
  const id = getRouterParam(event, 'id', { decode: true })
  if (!id || !/^[1-9]\d*$/.test(id)) {
    throw createError({ status: 400, statusText: 'Invalid catalogue ID' })
  }
  const title = Object.hasOwn(titles, id) ? titles[id] : undefined
  if (!title) {
    throw createError({ status: 404, statusText: 'Catalogue item not found' })
  }
  return { id, title }
})
```

Complete `app/app.vue`:

```vue
<template>
  <NuxtLayout><NuxtPage /></NuxtLayout>
</template>
```

Complete `app/layouts/default.vue`:

```vue
<template>
  <div>
    <header><NuxtLink to="/">Local catalogue</NuxtLink></header>
    <main id="main-content"><slot /></main>
  </div>
</template>
```

Complete `app/pages/index.vue`:

```vue
<script setup lang="ts">
const config = useRuntimeConfig()
useSeoMeta({ title: () => config.public.catalogTitle })
</script>

<template>
  <section>
    <h1>{{ config.public.catalogTitle }}</h1>
    <ul>
      <li><NuxtLink to="/catalog/1">Component contracts</NuxtLink></li>
      <li><NuxtLink to="/catalog/2">Effect ownership</NuxtLink></li>
    </ul>
  </section>
</template>
```

Complete `app/pages/catalog/[id].vue`:

```vue
<script setup lang="ts">
import type { CatalogItem } from '#shared/types/catalog'

definePageMeta({ layout: 'default' })
const route = useRoute()
const id = computed(() => String(route.params.id))
const { data, status, error, refresh } = await useFetch<CatalogItem>(
  () => `/api/catalog/${encodeURIComponent(id.value)}`,
  { deep: false, dedupe: 'cancel' },
)
useSeoMeta({ title: () => data.value?.title ?? 'Catalogue' })
</script>

<template>
  <section :aria-busy="status === 'pending'">
    <h1>Catalogue item</h1>
    <p v-if="status === 'pending'" role="status">Loading catalogue item</p>
    <p v-else-if="error" role="alert">Unable to load this item.</p>
    <article v-else-if="data"><h2>{{ data.title }}</h2></article>
    <p v-else>No item loaded.</p>
    <button type="button" :disabled="status === 'pending'" @click="refresh()">
      Refresh
    </button>
    <nav aria-label="Catalogue items">
      <NuxtLink to="/catalog/1">Item 1</NuxtLink>
      <NuxtLink to="/catalog/2">Item 2</NuxtLink>
    </nav>
  </section>
</template>
```

The page deliberately displays an inline fetch error; it does not turn every API error into a document-level 404. For a product that requires a missing item to produce an HTTP page error, explicitly throw the appropriate Nuxt page `createError` after the read and use an application `error.vue` policy. Do not treat a hidden error or an empty fallback record as success.

## Server boundaries and private configuration

With **Nuxt 4.7.1 and Nitro 2**, import `defineHandler` (introduced in Nuxt 4.7) or its existing alias `defineEventHandler` (used above), and all matching helpers, explicitly from `nuxt/server` in the same handler. Its event is a request/response facade (`event.req`, `event.res`), not h3 v1's `event.node`. The default server auto-imports on this profile are still h3 v1; mixing contracts can produce `NUXT_E8012`. `createError` takes `status`/`statusText`, router params are encoded unless `{ decode: true }`, response headers use `event.res.headers`, and a redirect must `return sendRedirect(...)`. Server `useRuntimeConfig()` takes no event argument. Keep an h3-specific handler and all its helpers on the h3 contract; session cookies from the two contracts are not interchangeable. [Migration table](https://nuxt.com/docs/4.x/getting-started/upgrade#moving-to-nuxtserver), [4.7.1 server declarations](https://unpkg.com/nuxt@4.7.1/dist/server/index.d.ts).

The catalogue's ID check is real runtime validation, not a type assertion. For query/body inputs use `getValidatedQuery`/`readValidatedBody` with a runtime validation function or Standard Schema; repeated query keys may be arrays, an empty body can be undefined, and `readBody<T>` does not validate `T`. Enforce real session, authorization and resource ownership on every protected handler; page middleware cannot secure it. Bound body sizes/rates at the deployment boundary appropriate to the application. Return appropriate 400/401/403/404/500 errors without secrets, stack traces or arbitrary untrusted status text. [4.7.1 server validation declarations](https://unpkg.com/nuxt@4.7.1/dist/server/validate.d.ts).

`runtimeConfig.catalogSecret` is server-only; `runtimeConfig.public.catalogTitle` is intentionally delivered to clients. Override with `NUXT_CATALOG_SECRET` and `NUXT_PUBLIC_CATALOG_TITLE` at runtime. The demonstration declares the secret boundary but does not invent a credential requirement or use that value as pretend authorization. Server code can explicitly import `useRuntimeConfig` from `nuxt/server`; never return the entire config, serialize it into `useState`/payload, or put secrets in `app.config`, public assets or client plugins. Build-time environment reads are not a substitute for matching runtime override names; production does not automatically load a development `.env` file. [Runtime configuration](https://nuxt.com/docs/4.x/guide/going-further/runtime-config).

Nuxt 4.7 accepts runtime-config schemas separately from request body/query validation. Use a synchronous schema that exposes **Standard JSON Schema** output; Nuxt compiles that representation rather than bundling the schema library or running arbitrary refinements at request time. In this Nitro 2 profile, plain config values still use Nitro's usual env parsing. Explicit schemas in `nuxt.config` coerce and validate env overrides at startup; missing required or invalid values there fail startup, while module-only schema issues warn under Nuxt 4 defaults. During prerender, a missing required value is allowed until read; invalid supplied values still fail. Check both present and absent environment values in the deployment runtime, and treat resolved config as read-only, not as per-request state. The catalogue uses plain defaults and needs no schema library or secret to start. [Schema compilation](https://github.com/nuxt/nuxt/blob/v4.7.1/packages/kit/src/internal/runtime-config.ts), [Nitro 2 validation wiring](https://github.com/nuxt/nuxt/blob/v4.7.1/packages/nitro-server/src/runtime-config.ts), [startup and prerender checks](https://github.com/nuxt/nuxt/blob/v4.7.1/packages/nuxt/src/runtime/server/runtime-config/index.ts).

## SSR, hydration and head

Universal setup runs on both server and client. Keep initial markup deterministic: no unseeded randomness, viewport reads, locale-dependent clock output or browser storage reads during SSR. Use payload-backed state/data for shared initial values and `onMounted` for browser-only effects; dispose listeners/timers. Correct invalid HTML rather than suppressing mismatch warnings. [Hydration guidance](https://nuxt.com/docs/4.x/guide/best-practices/hydration), [SSR debugging](debugging-ssr.md).

`useSeoMeta`/`useHead` accept reactive getters so titles track parameter-only navigation. Use `useHeadSafe` for untrusted head values; do not concatenate user HTML into scripts or expose private configuration. The catalogue supplies its title from a validated local record. [SEO/head](https://nuxt.com/docs/4.x/getting-started/seo-meta).

`<ClientOnly>` removes its default subtree from SSR; provide a meaningful fallback and reserve layout space. CSS used only inside that tree may not appear in the initial server CSS. A `.client.vue` component or client-only plugin also does not make its server HTML hydrate later: there is no such HTML. Lazy import and lazy hydration are different. Nuxt's SFC template lazy-hydration support uses a generated `Lazy` component and one explicit strategy; direct `#components` imports or spread hydration props do not have the same compiler contract. Prop changes can force hydration. [ClientOnly](https://nuxt.com/docs/4.x/api/components/client-only), [lazy hydration](https://nuxt.com/docs/4.x/directory-structure/app/components#delayed-or-lazy-hydration).

Complete optional `app/components/CatalogNote.vue` (not needed by the main fixture):

```vue
<template>
  <aside aria-label="Catalogue note">These two records are bundled local data.</aside>
</template>
```

Contextual template fragment inside a page's existing template, requiring that component. It delays hydration of existing SSR HTML, not server rendering or data authorization:

```vue
<LazyCatalogNote hydrate-on-visible />
```

Do not invent `definePageMeta({ hydration: ... })`; choose a supported strategy only when delaying interactivity is useful and accessible.

## Route rules, privacy and deployment

Default SSR runs per request; prerender runs at build time; `swr` caches responses with background revalidation; `isr` depends on the deployment platform. `ssr: false` changes rendering, **not access control**. The catalogue applies private/no-store route-rule headers to normal catalogue responses and enables no response-cache rule. This is not a blanket guarantee for every response: framework error handling or the deployment platform can replace those headers. Inspect final success **and error** responses in the deployed runtime before adding request-specific data; errors must not expose private configuration or identity-bound details, and their actual cache policy must meet the application's privacy requirements. The public demonstration's generic 400/404 errors contain no authentication or private data. If a route must become cacheable, prove its output is public across identities first. Never prerender or share-cache personalized HTML, API JSON, auth/session responses or their extracted payloads; review both the page and its API route, CDN rules and cache keys. A cache key containing an ID does not grant permission. [Rendering and route rules](https://nuxt.com/docs/4.x/guide/concepts/rendering).

Nitro 2.14.0's runtime response cache only handles `GET`/`HEAD` without a range request and skips storing responses with `Set-Cookie` or `Cache-Control: private`/`no-store`/`no-cache`. This does not establish a provider's `isr`/CDN behavior, backend authorization or correct identity partitioning. Wildcard proxy/redirect targets must stay in the rule's scope. [Nitro 2.14.0 response cache](https://github.com/nitrojs/nitro-v2/blob/v2.14.0/src/runtime/internal/cache.ts).

The complete config selects Nitro 2's `bun` preset. Build with `bun run build` and deploy the generated `.output` server plus public assets; on the Bun host, run `NODE_ENV=production bun .output/server/index.mjs`, supplying runtime secrets there. This entry uses `Bun.serve`; set `NITRO_HOST`/`HOST` or `NITRO_PORT`/`PORT` at launch as needed. `bun run preview` uses Nitro's preset preview command for local checks, not production process management. A separate provider deployment must use that provider's actual preset and runtime limits (for example, `node-server` for a Node host). Filesystem/native APIs and durable in-memory state are not portable guarantees. [Nuxt deployment](https://nuxt.com/docs/4.x/getting-started/deployment), [Nitro 2 Bun preset](https://v2.nitro.build/deploy/runtimes/bun), [2.14.0 runtime entry](https://github.com/nitrojs/nitro-v2/blob/v2.14.0/src/presets/bun/runtime/bun.ts).

**Recorded catalogue check (Nuxt 4.6.4, not the current tuple):** On a Bun-only `PATH`, the then-current example installed, generated its project references, passed the full strict `vue-tsc` check (TypeScript 6.0.3, `vue-tsc` 3.3.14), and built on Nuxt 4.6.4, Vue 3.5.46, Nitro 2.13.6 and Vite 8.3.8. The actual Nitro Bun output served the SSR item heading at `/catalog/1` and returned API 200/400/404 for the valid, invalid and missing IDs. This [recorded check](../assets/verification.json) does not cover browser hydration or navigation, optional modules, provider parity or the current Nuxt 4.7.1 tuple.

**Earlier catalogue probe:** Nuxt **4.6.2**, Vue **3.5.44** and Bun **1.4.5**, without `node`, `npm` or `npx`, completed preparation and a production build, then served the SSR item title and API 200/400/404 from the Bun entrypoint. The earlier checker exit did not establish SFC coverage; this is a separate historical SSR/API observation.

Static generation (`bunx --bun --no-install nuxt generate`) does not ship a running server: the catalogue's client navigation/refresh still needs its API. Do not deploy only `.output/public` and claim this application works end to end. A genuinely static version must redesign the data delivery or deploy a real API separately. Validate generated types, build, direct SSR/API requests, parameter navigation, refresh/error handling and hydration in the chosen runtime; a successful bundle alone proves none of request isolation, provider authentication or browser behavior.
