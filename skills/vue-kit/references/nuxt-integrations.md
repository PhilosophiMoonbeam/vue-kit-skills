# Selected Nuxt integrations

Read after [Nuxt](nuxt.md) when adding Vuetify, domain state, an optional query cache, or an optional TresJS scene. These are selected self-hostable library integration contracts, not blanket support for every Nuxt module or authentication-service setup. Nuxt remains the only application/router/SSR owner; do not copy the plain-Vue bootstrap from the linked SPA guides.

OpenVue's separate official-module configuration, generated styles and SSR boundaries belong to [OpenVue setup](openvue-setup.md#official-nuxt-module-complete-separate-application), reached through [OpenVue selection](openvue.md). Do not copy this manual Vuetify integration into that profile or treat either profile as blanket certification of other modules.

## Selected versions and ownership

For the manual Vuetify, Pinia and Colada examples, start from the [core catalogue](nuxt.md#local-catalogue-example): **Bun 1.4.5**, **Nuxt 4.7.1**, **Vue 3.5.47**, **Nitro 2.14.0** and generated TypeScript contexts. These rows describe source-checked choices, not a combined install or runtime result. Preserve an incumbent application's package manager, authoritative lockfile and selected owners. The bundled SPA, bounded OpenVue module and separate r186 TresJS application are not this host profile.

| Concern | Selected packages | Boundary |
| --- | --- | --- |
| Material UI | `vuetify@4.3.6` | Stable manual universal plugin below; explicit component imports, SSR enabled |
| Domain/UI state | `pinia@4.1.0`, `@pinia/nuxt@1.0.3`, `@vue/devtools-api@8.2.1` | Module creates the app/request instance and transfers its state |
| Optional server-state cache | `@pinia/colada@1.4.9`, `@pinia/colada-nuxt@1.2.1` | Official module after Pinia; one query owner per feature. `@pinia/colada-devtools@2.1.0` is a separate development-only integration, not part of this recipe |
| Optional browser 3D | `@tresjs/nuxt@5.10.0`, `@tresjs/core@5.12.0`, `three@0.186.1`; optional `@tresjs/cientos@5.13.0`, `@tresjs/post-processing@3.14.0` | [Separate Nuxt 4.6.4 app](#optional-tresjs-module); current optional publications do not renew the older r186 graph evidence |

Pinia's Vue peer is `^3.5.11`; its **required** devtools peer is `@vue/devtools-api ^8.2.1` (TypeScript `>=5.6.0` is optional). `@pinia/nuxt@1.0.3` requires Pinia `^4.1.0`. Colada requires Vue `^3.5.41` and admits Pinia `^2.2.6 || ^3.0.0 || ^4.0.2`; `@pinia/colada-nuxt@1.2.1` requires Colada `>=1.4.9` and declares `@pinia/colada-devtools ^2.1.0` as optional. These ranges admit the selected runtime/query packages, not every devtools combination. [Pinia metadata](https://registry.npmjs.org/pinia/4.1.0), [Pinia module metadata](https://registry.npmjs.org/@pinia/nuxt/1.0.3), [Colada metadata](https://registry.npmjs.org/@pinia/colada/1.4.9), [Colada module metadata](https://registry.npmjs.org/@pinia/colada-nuxt/1.2.1).

Keep Colada **1.4.9** here. Nuxt 4.7.1 owns Router (`vue-router ^5.5.3`), and the selected [Router 5.6.1 manifest](https://registry.npmjs.org/vue-router/5.6.1) declares the optional `@pinia/colada ^1.4.9` peer. That peer applies when Colada is installed: the Nuxt module's broader `>=1.4.9` range does not make Colada 2 a compatible replacement. Check the resolved Router in the application lockfile; do not add a second Router.

## Stable manual Vuetify integration

Start with the complete core catalogue files. Install the stable UI and state prerequisites once:

```sh
bun add --exact vuetify@4.3.6 pinia@4.1.0 @pinia/nuxt@1.0.3 @vue/devtools-api@8.2.1
```

Replace the core `nuxt.config.ts` with this complete public profile. The Colada section below adds its module only if chosen.

```ts
// nuxt.config.ts
import { defineNuxtConfig } from 'nuxt/config'

export default defineNuxtConfig({
  typescript: { strict: true },
  modules: ['@pinia/nuxt'],
  css: ['vuetify/styles', '~/assets/css/app.css'],
  build: { transpile: ['vuetify'] },
  app: {
    head: {
      link: [{
        key: 'vuetify-layer-order',
        rel: 'stylesheet',
        href: '/layers.css',
        tagPriority: 'critical',
      }],
    },
  },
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

Complete `app/plugins/vuetify.ts`. Create the instance **inside** the Nuxt plugin, once for each Nuxt app/SSR request, not at module scope. It is universal, not `.client.ts`.

```ts
import { defineNuxtPlugin } from '#app'
import { createVuetify } from 'vuetify'

export default defineNuxtPlugin((nuxtApp) => {
  const vuetify = createVuetify({
    ssr: true,
    theme: { defaultTheme: 'light' },
  })
  nuxtApp.vueApp.use(vuetify)
})
```

Replace `app/app.vue` completely:

```vue
<script setup lang="ts">
import { VApp } from 'vuetify/components/VApp'
</script>

<template>
  <VApp>
    <NuxtLayout><NuxtPage /></NuxtLayout>
  </VApp>
</template>
```

Replace `app/layouts/default.vue` completely. This layout owns the single `VMain`; the skip link and navigation are outside its focusable target so skipping actually bypasses navigation:

```vue
<script setup lang="ts">
import type { HTMLAttributes } from 'vue'
import { VMain } from 'vuetify/components/VMain'

const mainAttrs: Pick<HTMLAttributes, 'id' | 'tabindex' | 'class' | 'style'> = {
  id: 'main-content',
  tabindex: -1,
}
</script>

<template>
  <div class="catalogue-shell">
    <a href="#main-content">Skip to content</a>
    <nav aria-label="Primary">
      <NuxtLink to="/">Home</NuxtLink>
      <NuxtLink to="/catalog/1">Catalogue</NuxtLink>
      <NuxtLink to="/preferences">Preferences</NuxtLink>
    </nav>
    <VMain v-bind="mainAttrs"><slot /></VMain>
  </div>
</template>
```

Complete `app/assets/css/app.css`:

```css
@layer vuetify-overrides {
  .v-application { font-family: system-ui, sans-serif; }
  .catalogue-shell { max-width: 64rem; margin-inline: auto; padding: 1.5rem; }
  .catalogue-shell nav { display: flex; flex-wrap: wrap; gap: 1rem; margin-block: 1rem; }
}
```

Complete unbundled `public/layers.css`, using the same full nested order as [Vuetify setup](vuetify-setup.md#vite-setup-complete-minimal-files):

```css
@layer vuetify-core {
  @layer reset, base;
}
@layer vuetify-components;
@layer vuetify-overrides;
@layer vuetify-utilities {
  @layer theme-base, typography, helpers, theme-background, theme-foreground;
}
@layer vuetify-final {
  @layer transitions, trumps;
}
```

The config's critical stylesheet link establishes top-level **and nested** layer order before bundled framework/component CSS and Vuetify's SSR-generated theme style. Keep it unbundled: a later statement in `app.css` cannot reorder layers already established by earlier CSS. This profile deploys at `/`; its static `href` is literal, so adjust it for the actual deployment base/CDN before a non-root deployment. Preserve an existing deliberate layer policy if it already establishes this full ordering. Inspect actual SSR/browser stylesheet order; Nuxt 4.6.4 changed where inlined component styles are rendered, and bundled CSS order alone doesn't place the SSR theme. [Tagged layer source](https://github.com/vuetifyjs/vuetify/blob/v4.3.6/packages/vuetify/src/styles/generic/_layers.scss), [tagged loading policy](https://github.com/vuetifyjs/vuetify/blob/v4.3.6/packages/docs/src/pages/en/styles/layers.md), [Nuxt 4.6.4 release](https://github.com/nuxt/nuxt/releases/tag/v4.6.4), [Nuxt head configuration](https://nuxt.com/docs/4.x/getting-started/seo-meta), [Unhead priority](https://unhead.unjs.io/docs/head/guides/core-concepts/positions).

There is one `VApp` and one `VMain`; do not put another app wrapper in a page/layout. Nuxt supplies `NuxtPage`, `NuxtLayout` and its router. Explicit Vuetify group imports supply each SFC's components and component CSS, so this profile needs **no** `vite-plugin-vuetify` or auto-import plugin. When adding components, import their actual group exports; register directives you use directly. Do not paste a `vite.config.ts` into a Nuxt app or install a second Vue Vite plugin.

Keep `VApp` at the app root and `VMain` around the default layout's page slot, not around the layout's navigation. `tabindex="-1"` makes the fragment target focusable without adding it to normal Tab order. Verify that activating “Skip to content” focuses `#main-content` and the next Tab reaches page content rather than returning to the skip link or primary navigation.

These complete Nuxt consumers use the [native fallthrough bags](vuetify-setup.md#strict-template-checking-and-native-fallthrough) for undeclared HTML attributes/listeners in Vuetify 4.3.6. Keep the bags narrow, including optional shared `class`/`style` for strict component compatibility; keep declared Vuetify props such as `disabled` outside them. Static layout attributes and the refresh listener use stable bags. Reactive attributes use a computed snapshot: a changed boolean produces new props while Pinia's bound action stays stable. Do not reuse a plain bag with reactive getters: previous and next props can be the same object, or both getters can read the new value during comparison, leaving DOM attributes stale. [Vue 3.5.47 prop comparison](https://github.com/vuejs/core/blob/v3.5.47/packages/runtime-core/src/componentRenderUtils.ts), [tagged VMain root](https://github.com/vuetifyjs/vuetify/blob/v4.3.6/packages/vuetify/src/components/VMain/VMain.tsx), [tagged VBtn root/emits](https://github.com/vuetifyjs/vuetify/blob/v4.3.6/packages/vuetify/src/components/VBtn/VBtn.tsx).

Vuetify 4 ships cascade layers; preserve their order before introducing an application layer. Unlayered CSS outranks normal layered CSS. The example intentionally uses system fonts and no icon-dependent UI, so it has no undeclared Roboto/icon-font dependency. If adding icons, configure a real SVG set or install the selected font stylesheet. The fixed `light` theme is deterministic for SSR; do not read browser storage or media queries to choose initial server markup. Vuetify 4.3.6's theme installer checks `app._context.provides.usehead`: when present it registers a stylesheet with `tagPosition: 'bodyOpen'`; otherwise its browser fallback updates or creates the stylesheet by ID and appends a newly created element to `document.head`. The earlier Vuetify 4.3.0 profile could emit the style in SSR head and retain a single applied `#vuetify-theme-stylesheet` in the body after hydration; that location is not a new test result or a contract. Verify one stylesheet, applied theme variables and stable appearance rather than its parent alone. `ssr: true` updates display values after Nuxt resolves suspense. Do not create a second head manager or duplicate the theme style. [Exact framework](https://unpkg.com/vuetify@4.3.6/lib/framework.js), [theme installer](https://unpkg.com/vuetify@4.3.6/lib/composables/theme.js), [layer declarations](https://unpkg.com/vuetify@4.3.6/lib/styles/main.css), [package exports/peers](https://registry.npmjs.org/vuetify/4.3.6).

[Vuetify 4.3.1–4.3.4](https://github.com/vuetifyjs/vuetify/compare/v4.3.0...v4.3.4) included distribution, layout and overlay fixes. [4.3.5](https://github.com/vuetifyjs/vuetify/releases/tag/v4.3.5) fixes nested overlay stacking and forced-colors button group styling; [4.3.6](https://github.com/vuetifyjs/vuetify/releases/tag/v4.3.6) avoids clipping lists in overlays attached to a navigation drawer. These patches do not change the manual installer, explicit component entry points or cascade-layer prerequisites. If you add dialogs or overlays, recheck focus, Escape and back navigation in the app.

[`vuetify-nuxt-module@1.0.0-rc.6`](https://github.com/vuetifyjs/nuxt-module/releases/tag/v1.0.0-rc.6) is an **opt-in prerelease**, even though its [published peer](https://registry.npmjs.org/vuetify-nuxt-module/1.0.0-rc.6) accepts `vuetify ^3.4.0 || ^4.0.0`. RC.6 fixes a rules import path, not a stable Nuxt/Vuetify 4 migration guarantee. If deliberately selecting the module, replace the manual plugin/style/registration strategy with its own ownership and verify that distinct configuration; never stack both installers. It is not installed by this guide.

## Pinia owned by the Nuxt app

`@pinia/nuxt` installs Pinia, exposes the current instance, and handles payload serialization/hydration. Do not add `createPinia()`, `setActivePinia()` or a manual Pinia hydration plugin. A store definition at module scope is fine; a **store instance**, mutable request state or module-level `useStore()` is not. Call a store in setup; outside setup capture `usePinia()` in a supported Nuxt context and pass that instance to `usePreferencesStore(pinia)` before leaving the context. Do not rely on whichever global active instance happened to run last. [Exact module plugin](https://unpkg.com/@pinia/nuxt@1.0.3/dist/runtime/plugin.js), [Nuxt cookbook](https://pinia.vuejs.org/ssr/nuxt.html).

[Pinia 4.0](https://github.com/vuejs/pinia/releases/tag/v4.0.0) is ESM-only and moves devtools API v8 to the host-supplied peer. [4.0.3](https://github.com/vuejs/pinia/releases/tag/v4.0.3) corrects hydration of reactive `Set`/`Map` to replace rather than union existing entries. [4.1.0](https://github.com/vuejs/pinia/releases/tag/v4.1.0) adds `getStores()` and fixes triggering shallow refs patched with object syntax. The [`@pinia/nuxt` 1.0.3 release](https://github.com/vuejs/pinia/releases/tag/%40pinia%2Fnuxt%401.0.3) resolves default `storesDirs` against each Nuxt layer's app directory; review store-name collisions in layered apps without adding a second Pinia installer.

Complete `app/stores/preferences.ts`:

```ts
import { defineStore } from 'pinia'

export const usePreferencesStore = defineStore('preferences', {
  state: () => ({ compact: false }),
  actions: {
    toggleCompact() { this.compact = !this.compact },
  },
})
```

Complete `app/pages/preferences.vue`:

```vue
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { computed } from 'vue'
import type { ButtonHTMLAttributes } from 'vue'
import { VBtn } from 'vuetify/components/VBtn'
import { usePreferencesStore } from '~/stores/preferences'

const preferences = usePreferencesStore()
const { compact } = storeToRefs(preferences)
const compactAttrs = computed<Pick<ButtonHTMLAttributes, 'aria-pressed' | 'onClick' | 'class' | 'style'>>(() => ({
  'aria-pressed': compact.value,
  onClick: preferences.toggleCompact,
}))
</script>

<template>
  <section>
    <h1>View preferences</h1>
    <p>Compact view: {{ compact ? 'on' : 'off' }}</p>
    <VBtn v-bind="compactAttrs">
      Toggle compact view
    </VBtn>
  </section>
</template>
```

This is application memory with SSR payload transfer, not durable persistence. Initial `false` must be isolated across requests; a browser mutation persists across in-app navigation but not a new unpersisted session. Never persist session proof/tokens or mirror remote query records here. Use [state](state.md) for store design, not its SPA installer.

## Optional Colada query owner

Prefer native Nuxt data for a simple page read. Select Colada when its shared query lifecycle/invalidation is needed; retain an incumbent query owner unless a migration is actually requested. This optional alternative **replaces** the core catalogue page's native data owner. Do not keep both implementations mounted, wrap `useQuery` in `useFetch`/`useAsyncData`, mirror its result in Pinia, or manually dehydrate it alongside the official module. Migrate every consumer of a feature when changing its owner.

```sh
bun add --exact @pinia/colada@1.4.9 @pinia/colada-nuxt@1.2.1
```

**Optional panel, not part of the stock profile.** The [1.2.1 module source](https://unpkg.com/@pinia/colada-nuxt@1.2.1/dist/module.mjs) registers an installed panel only in Vite development with Nuxt DevTools `>=4.0.0-0`. [Nuxt 4.7.1](https://registry.npmjs.org/nuxt/4.7.1) depends on `@nuxt/devtools-onboard`, not Nuxt DevTools itself. Omit the panel from the base setup; the query runtime does not require it, and it is not Pinia's required `@vue/devtools-api` peer. The [Colada DevTools 2.1.0 manifest](https://registry.npmjs.org/@pinia/colada-devtools/2.1.0) declares optional peers Vite `^7 || ^8`, `@devframes/hub`, `@devframes/vite`, `@devframes/hub-ui` all `^1.0.0`, and `@vitejs/devtools-kit ^0.7.5`; its `/vite` entry imports the kit and Vite. [Nuxt DevTools 4.2.2](https://registry.npmjs.org/@nuxt/devtools/4.2.2) requires Vite `^8.1.5` and depends on `@vitejs/devtools-kit ^0.8.3`, which has no common version with `^0.7.5`. No single-kit tuple is established; do not force one or add another devtools owner to this app.

Contextual replacement of the **existing** `modules` property in the public `nuxt.config.ts` above (do not add a second property or module registration):

```ts
modules: ['@pinia/nuxt', '@pinia/colada-nuxt'],
```

Complete optional root `colada.options.ts`:

```ts
import type { PiniaColadaOptions } from '@pinia/colada'

export default {
  queryOptions: { staleTime: 60_000 },
} satisfies PiniaColadaOptions
```

Complete replacement `app/pages/catalog/[id].vue`, requiring the core `CatalogItem` and **existing** `/api/catalog/[id]` handler. Remove that page's previous native `useFetch` implementation; open `/catalog/1` as before. This endpoint returns the two real bundled local records; it is not a substitute external backend.

```vue
<script setup lang="ts">
import { computed, type ButtonHTMLAttributes } from 'vue'
import { useQuery } from '@pinia/colada'
import { VBtn } from 'vuetify/components/VBtn'
import type { CatalogItem } from '#shared/types/catalog'

const route = useRoute()
const id = computed(() => String(route.params.id))
const requestFetch = useRequestFetch()
const { state, asyncStatus, refetch } = useQuery({
  key: () => ['public', 'catalog', id.value],
  query: ({ signal }) => requestFetch<CatalogItem>(
    `/api/catalog/${encodeURIComponent(id.value)}`,
    { signal },
  ),
})
function refreshCatalog() {
  if (asyncStatus.value !== 'loading') void refetch()
}
const refreshAttrs: Pick<ButtonHTMLAttributes, 'onClick' | 'class' | 'style'> = {
  onClick: refreshCatalog,
}
useSeoMeta({ title: 'Query catalogue' })
</script>

<template>
  <section :aria-busy="asyncStatus === 'loading'">
    <h1>Query catalogue</h1>
    <p v-if="state.status === 'pending'" role="status">Loading catalogue item</p>
    <p v-else-if="state.status === 'error'" role="alert">Unable to load this item.</p>
    <article v-else><h2>{{ state.data.title }}</h2></article>
    <VBtn v-bind="refreshAttrs" :disabled="asyncStatus === 'loading'">Refresh</VBtn>
    <nav aria-label="Query catalogue items">
      <NuxtLink to="/catalog/1">Item 1</NuxtLink>
      <NuxtLink to="/catalog/2">Item 2</NuxtLink>
    </nav>
  </section>
</template>
```

`useQuery` registers server prefetch itself; no top-level `await` or extra manual prefetch is needed here. On client navigation the loading state may render immediately. Grouped `state` preserves discriminated-union narrowing; `asyncStatus` separately describes ongoing work, including background refresh. The reactive key includes the changing ID; the supplied abort signal reaches the transport. `useRequestFetch()` captures the current Nuxt SSR request, rather than assuming bare server `$fetch` forwards its cookies. A `public` prefix is a cache policy label, **not** a permission grant; this particular API returns identity-independent catalogue records.

Error ownership differs by lifecycle. Colada 1.4.9's `ssrCatchError` defaults to `false`; `onServerPrefetch` calls `refresh(true)` in that case, so an initial server query rejection propagates to Nuxt's document error handling rather than this page's inline alert. The earlier Nuxt 4.6.2/Vue 3.5.44 and Colada 1.4.8/module 1.2.0 fixture reported a 404 document for direct `/catalog/3` and an inline alert without the stale article when navigating there from `/catalog/1`; those are historical observations, not a new generated-Nuxt run. Verify final document status/production error details and mounted refresh behavior separately. Do not conflate mounted failures with SSR or the native `useFetch` example's different error policy. The button explicitly calls `refetch()` with no event argument: its default falsy `throwOnError` resolves to the error state for visible error UI. `refetch(true)`/`refresh(true)` instead propagate rejection and require an explicit caller policy. Do not enable `ssrCatchError` merely to conceal an unexpected SSR failure. [Exact error option and return contracts](https://unpkg.com/@pinia/colada@1.4.9/dist/index.d.mts), [server-prefetch and refetch implementation](https://unpkg.com/@pinia/colada@1.4.9/dist/index.mjs).

The module depends on the Pinia plugin, installs Colada once, serializes/hydrates its query cache and disables server GC timers. [Colada 1.4.9](https://github.com/posva/pinia-colada/releases/tag/v1.4.9) improves cancellation for in-flight queries with existing data when unmounted. [Nuxt module 1.2.1](https://github.com/posva/pinia-colada/releases/tag/%40pinia/colada-nuxt%401.2.1) now preserves the per-request query cache for final SSR head evaluation: in `app:rendered` it serializes Colada separately and removes the duplicate query-cache store entry from the Pinia payload instead of clearing query entries. Keep instances request-owned and forward abort signals to transport; don't copy a plain-Vue installation or manual serialization. Cache contents enter the HTML/payload and must be safe for the current recipient. [Exact SSR plugin](https://unpkg.com/@pinia/colada-nuxt@1.2.1/dist/runtime/plugin.js), [exact query/cache types](https://unpkg.com/@pinia/colada@1.4.9/dist/index.d.mts), [official Nuxt guide](https://pinia-colada.esm.dev/nuxt.html), [query design](pinia-colada.md).

This example keeps `Query catalogue` as a fixed title. The [older module 1.2.0](https://unpkg.com/@pinia/colada-nuxt@1.2.0/dist/runtime/plugin.js) cleared query entries in `app:rendered`; that fixture reported a fallback SSR title with a title getter derived from the query even though the body contained the item and hydration reused its payload without an initial browser API read. The 1.2.1 source removes that early clear; this is not a new item-specific SEO result. When deriving metadata from the selected query owner, verify the title in final SSR HTML independently of the body/payload and through client navigation. The [native Nuxt example](nuxt.md#local-catalogue-example) is a separate alternative, not a second read to add around Colada.

## Identity transitions and private caches

The application's real session mechanism owns user/session/organization readiness; do not duplicate it in Pinia or treat hydrated profile data as proof. The public Colada page above intentionally contains no private data. If introducing a private query, make that feature choose **either** native Nuxt data **or** Colada, never both. Include accepted identity, session, active organization and every result-changing input in its key; disable work until identity is ready. Forward request credentials only to the intended API and authorize there. A client key isolates display caches, not backend access.

On sign-out, user/session change or organization switch, immediately stop rendering the old identity's data, cancel old reads, remove their entries and reset identity-bound drafts/stores before enabling new work. Pass cancellation signals to transport and reject stale mutation results before committing them. Do not retain previous private data as placeholder content during the transition. Do not indiscriminately persist/hydrate the entire private cache. For native Nuxt private data, use a consistent private-key namespace, the same identity partitioning and each owner's returned `clear()` (or an explicitly owned transport controller), then `clearNuxtData` for namespace invalidation. In 4.7.1, `clearNuxtData` alone deletes pending-promise bookkeeping but does **not** abort the transport; see [the core data lifecycle](nuxt.md#data-payload-and-cancellation). Colada's unmount fix does not replace the explicit identity gate or entry eviction below.

The following complete frontend components apply **only when private Colada consumers are introduced into an application with an existing, implemented session boundary**. They do not install authentication or implement a private endpoint. The application supplies a stable `SessionIdentitySource` object containing a readonly reactive session ref, and a real `PrivateSessionReader`. The source must replace its snapshot synchronously on every invalidation, including logout, permission loss and tenant changes; `revision` must increase even for A → B → A. Use loading/error rather than retaining a formerly ready identity during revalidation. The reader must authenticate the current server request, return only that caller's server-verified identity, runtime-validate its response and reject unauthorized access. It must forward the signal and use the real request-local credentials during SSR. A browser-supplied identity is never server proof.

The boundary owns an immutable accepted identity and a monotonically increasing epoch; children never derive a changing private key directly from a live session. Its synchronous gate invalidates old callbacks before the next render. It cancels reads, waits for child teardown, re-enumerates/removes inactive private entries, then accepts the latest identity. An active entry after teardown fails closed. The source is a stable holder around the ref rather than a snapshot prop, so invalidation is observable immediately without waiting for parent-to-child prop rendering.

For real private pages/APIs and session responses, prohibit prerender/SWR/ISR/shared CDN caching and set `Cache-Control: private, no-store` on success and failure at the actual response owner. Route rules alone do not prove final error-handler/CDN behavior. Inspect final headers/bodies and keep errors free of private details. Nuxt navigation middleware remains a UX gate; the reader's server must verify credentials and authorize each operation independently.

Complete `shared/types/private-identity.ts`. These application-owned interfaces are cache/display contracts, not an authentication implementation or session proof:

```ts
import type { Ref } from 'vue'

export interface VerifiedSession {
  readonly sessionId: string
  readonly userId: string
  readonly orgId: string | null
}

export type SessionSnapshot =
  | { readonly revision: number; readonly status: 'loading' | 'signed-out' | 'error' }
  | { readonly revision: number; readonly status: 'ready'; readonly identity: VerifiedSession }

export interface SessionIdentitySource {
  readonly current: Readonly<Ref<SessionSnapshot>>
}

export type PrivateSessionReader = (signal: AbortSignal) => Promise<VerifiedSession>

export interface PrivateIdentity extends VerifiedSession {
  readonly epoch: number
}
```

Complete `app/components/PrivateCacheBoundary.vue`:

```vue
<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onUnmounted, shallowRef, watch } from 'vue'
import { useQueryCache } from '@pinia/colada'
import type { PrivateIdentity, SessionIdentitySource } from '#shared/types/private-identity'

const props = defineProps<{ session: SessionIdentitySource }>()
const session = computed(() => props.session.current.value)
const cache = useQueryCache()
const transitioning = shallowRef(false)
const blocked = shallowRef(false)
let epoch = 0
let disposed = false
const identityKey = computed(() => {
  const current = session.value
  return JSON.stringify(current.status === 'ready'
    ? [current.revision, current.status, current.identity.sessionId,
        current.identity.userId, current.identity.orgId]
    : [current.revision, current.status])
})
let acceptedIdentityKey = identityKey.value
function captureIdentity(version: number): PrivateIdentity | null {
  const current = session.value
  return current.status === 'ready'
    ? Object.freeze({ ...current.identity, epoch: version })
    : null
}
const accepted = shallowRef<PrivateIdentity | null>(captureIdentity(epoch))
function isCurrent(identity: PrivateIdentity) {
  return !disposed && accepted.value === identity && acceptedIdentityKey === identityKey.value
}
function purgePrivateEntries() {
  let complete = true
  for (const entry of cache.getEntries({ key: ['private'] })) {
    cache.cancel(entry)
    if (entry.active) complete = false
    else cache.remove(entry)
  }
  return complete
}
watch(identityKey, async () => {
  const current = ++epoch
  accepted.value = null
  transitioning.value = true
  blocked.value = false
  cache.cancelQueries({ key: ['private'] })
  await nextTick()
  if (disposed || current !== epoch) return
  if (!purgePrivateEntries()) {
    blocked.value = true
    transitioning.value = false
    return
  }
  acceptedIdentityKey = identityKey.value
  accepted.value = captureIdentity(current)
  transitioning.value = false
}, { flush: 'sync' })
onBeforeUnmount(() => {
  disposed = true
  ++epoch
  accepted.value = null
  cache.cancelQueries({ key: ['private'] })
})
onUnmounted(() => { purgePrivateEntries() })
</script>

<template>
  <div v-if="accepted" :key="accepted.epoch">
    <slot v-bind="{ identity: accepted, isCurrent }" />
  </div>
  <p v-else-if="blocked" role="alert">Private data could not be reset.</p>
  <p v-else-if="transitioning || session.status === 'loading'" role="status">Loading session</p>
  <p v-else-if="session.status === 'error'" role="alert">Session is unavailable.</p>
  <p v-else>Sign in to view private data.</p>
</template>
```

Complete `app/components/PrivateSession.vue`. Its fixed snapshot key starts with `['private', sessionId, userId, orgId, epoch, ...]`. The guard also covers imperative `refetch()`, which is not disabled by `enabled: false` in Colada. The application reader's response must still belong to the captured identity before entering its cache:

```vue
<script setup lang="ts">
import { useQuery } from '@pinia/colada'
import type { PrivateIdentity, PrivateSessionReader } from '#shared/types/private-identity'

const props = defineProps<{
  identity: PrivateIdentity
  isCurrent: (identity: PrivateIdentity) => boolean
  readSession: PrivateSessionReader
}>()
const identity = props.identity
const { state, asyncStatus, refetch } = useQuery({
  key: ['private', identity.sessionId, identity.userId, identity.orgId, identity.epoch, 'session'],
  enabled: () => props.isCurrent(identity),
  query: async ({ signal }) => {
    if (!props.isCurrent(identity)) throw new Error('Private session changed')
    const result = await props.readSession(signal)
    if (!props.isCurrent(identity) || result.userId !== identity.userId
      || result.sessionId !== identity.sessionId || result.orgId !== identity.orgId) {
      throw new Error('Private session changed')
    }
    return result
  },
})
</script>

<template>
  <section :aria-busy="asyncStatus === 'loading'">
    <h2>Server session</h2>
    <p v-if="state.status === 'pending'" role="status">Loading private session</p>
    <p v-else-if="state.status === 'error'" role="alert">Unable to load this session.</p>
    <p v-else>Server-verified user: {{ state.data.userId }}</p>
    <button type="button" :disabled="asyncStatus === 'loading'" @click="refetch()">Refresh session</button>
  </section>
</template>
```

Complete `app/components/PrivateAccount.vue`, an application integration component rather than a replacement Nuxt page or invented login flow. Its host supplies the actual session source and reader under the contract above. Protect its real route/API at the server and response-cache boundaries; this component alone cannot do so.

```vue
<script setup lang="ts">
import type { PrivateSessionReader, SessionIdentitySource } from '#shared/types/private-identity'
import PrivateCacheBoundary from '~/components/PrivateCacheBoundary.vue'
import PrivateSession from '~/components/PrivateSession.vue'

defineProps<{ session: SessionIdentitySource; readSession: PrivateSessionReader }>()
</script>

<template>
  <section>
    <h1>Account</h1>
    <PrivateCacheBoundary :session="session" v-slot="{ identity, isCurrent }">
      <PrivateSession :identity="identity" :is-current="isCurrent" :read-session="readSession" />
    </PrivateCacheBoundary>
  </section>
</template>
```

Mount one boundary around **all** private consumers; public entries remain untouched. Private consumers, including `defineQuery` subscribers, must be subtree-owned: no retained store/effect scope outside it, `KeepAlive`, or leave transition that keeps them active after the teardown tick. Unmount also cancels/removes the departing subtree's cache. The watcher is component-owned; epoch/disposal checks prevent an awaiting callback from reopening an unmounted or superseded subtree. Reset private drafts in the transition owner before publishing the next ready session; the supplied `preferences` store contains none. Apply `isCurrent(capturedIdentity)` before committing mutation results too; cancellation cannot undo a server write. [Exact cache lifecycle](https://unpkg.com/@pinia/colada@1.4.9/dist/index.mjs), [cache APIs](https://unpkg.com/@pinia/colada@1.4.9/dist/index.d.mts), [identity design](auth.md#identity-teardown-and-pinia-integration).

## Verification boundaries

The older core catalogue Bun result does not cover these integrations. Test each selected integration in its own configuration; this guide does not claim a clean combined run even for the public Vuetify/Pinia/Colada profile. Run `bun run typecheck` and `bun run build` using the catalogue's Bun-forced scripts, then launch `NODE_ENV=production bun .output/server/index.mjs`. Request SSR and both API records, navigate between IDs, exercise refresh/error states, mutate Pinia then navigate back, and check clean browser hydration plus the single app/main landmark and emitted Vuetify theme styles. Request isolation and accessible controls are runtime obligations, not consequences of compatible peers.

The [retained audit](../assets/current-audit.json) records earlier Nuxt 4.6.2/Vue 3.5.44 native success separately from Vuetify 4.3.0/Pinia 4.1.0/Colada 1.4.8 integration failures before the native-attribute consumer corrections. Neither those failures nor the corrected Markdown constitute a rerun of the current generated templates.

For the contextual private boundary, use the real application's session mechanism and reader to verify unsigned server rejection, signed-in SSR/client navigation, sign-out, account/session/organization A → B → A transitions with pending reads, late mutation suppression, public-cache retention and private-cache teardown. Verify that an intentionally retained private consumer prevents acceptance of the next identity. Compiler success cannot prove server session verification or tenant authorization. These contracts require no hosted-service account or vendor SDK; no live authentication result is claimed.

**Observed local contract exercise, 2026-10-21:** the unchanged three private components and shared interfaces also passed generated strict Nuxt 4.6.2/Vue 3.5.44 contexts and production SSR/browser execution with Pinia 4.1.0, `@pinia/nuxt` 1.0.3, Colada 1.4.8 and `@pinia/colada-nuxt` 1.2.0. A deliberately local allowlisted-cookie reader—not a production authentication service—returned caller-specific A/B identities; 24 concurrent A/B/invalid-cookie documents remained isolated with `private, no-store`, and an unsigned reader request returned a detail-free 401 with the same policy. Hydration reused the private query payload without an initial browser API read. Browser checks exercised sign-out, user/session/organization replacement, pending-read A → B → A cancellation, private eviction with public retention, reader-identity mismatch rejection, retained-consumer fail-closed behavior, client navigation and SSR refresh. These observations establish the displayed/cache contracts only: the host still owns real session verification, authorization, mutation guards and production response policy; no provider authentication or live tenant-authorization result is claimed.

This dated paragraph preserves the original local observation, not a Bun rerun or proof that every later consumer is unchanged. Its retained [verification record](../assets/verification.json) identifies the private-cache fixture and its limits; production session verification and final response policy still require the host's own evidence.

## Optional TresJS module

Keep this **separate optional application** on its selected Nuxt **4.6.4**, Vue **3.5.46**, Rolldown **1.2.19** and Bun **1.4.5** host. If reusing the core catalogue's manifest shape, generated contexts and Bun scripts, restore those exact pins before installing; that core guide now selects a different host. Keep the Three r186 pair (`three@0.186.1`, `@types/three@0.186.0`), not the SPA/lab's r187 pair. The Nuxt module **5.10.0** depends on Core **5.12.0** exactly, declares `nuxt >=3.16.0` in module metadata and peers on `three >=0.133`. The current optional publications, Cientos **5.13.0** and post-processing **3.14.0**, both peer on Core `^5.9.1`; Cientos declares Vue `>=3.5.17` and Three `>=0.133`, and post-processing declares Vue `>=3.4` and Three `>=0.169`. The latter also depends on `postprocessing ^6.39.5`; [6.39.5's Three peer](https://registry.npmjs.org/postprocessing/6.39.5) is `>=0.168.0 <0.187.0`. Do not carry the effects graph to r187 on the strength of the outer package's peer alone. This is compatibility and entry-point review, not a rerun of the archived r186 graph. [Module](https://registry.npmjs.org/@tresjs/nuxt/5.10.0), [Core](https://registry.npmjs.org/@tresjs/core/5.12.0), [Cientos](https://registry.npmjs.org/@tresjs/cientos/5.13.0), [post-processing](https://registry.npmjs.org/@tresjs/post-processing/3.14.0).

For the cube example, install in the **Nuxt application**, preserving its package manager and lockfile:

```sh
bun add --exact @tresjs/nuxt@5.10.0 @tresjs/core@5.12.0 @tresjs/cientos@5.13.0 three@0.186.1
bun add -D --exact @nuxt/devtools-kit@3.4.4 @types/three@0.186.0
```

Cientos is optional for apps without its helpers; if omitted, remove the `tres.modules` line and do not copy the cube's `OrbitControls`. For effects, optionally install `bun add --exact @tresjs/post-processing@3.14.0`. No config change is needed when that package is a direct app dependency.

Use this `nuxt.config.ts` in a fresh Bun-hosted Nuxt app with page routing. In an existing app, merge the Tres settings into its config; retain its other modules, CSS, runtime config, route policy and Nitro ownership. If an existing `app/app.vue` is present, it must render `<NuxtPage />` (directly or inside `<NuxtLayout>`).

```ts
// nuxt.config.ts
import { defineNuxtConfig } from 'nuxt/config'

export default defineNuxtConfig({
  modules: ['@tresjs/nuxt'], // append alongside existing modules
  nitro: { preset: 'bun' },
  tres: {
    renderer: 'webgpu',
    modules: ['@tresjs/cientos'],
    devtools: false,
    glsl: false,
  },
})
```

### Renderer, catalogue and generated imports

`tres.renderer` (`'webgl' | 'webgpu'`, default `'webgl'`) selects entries **app-wide**, not per page or by GPU capability. This profile selects `@tresjs/core/webgpu`, the corresponding Nuxt client wrapper and compatible ecosystem entries. The Core WebGPU entry registers `three/webgpu` constructors and defaults to **WebGPURenderer**. Its native WebGPU and WebGL2 fallback backends must each support the **whole scene**; fallback does not make legacy GLSL helpers or root-entry effects compatible. Explicit `'webgl'` selects **WebGLRenderer** and root package entries for a deliberately legacy pipeline, not as a hidden failure fallback. See the [module source](https://github.com/Tresjs/tres/blob/%40tresjs/nuxt%405.10.0/packages/nuxt/src/module.ts) and [Core/Cientos WebGPU reference](tresjs-webgpu.md).

The exact module setup:

- Adds `@tresjs` packages to Nuxt's transpilation list, dedupes `three` through Vite defaults and adds optimization defaults for `three`, `three/webgpu`, `three/tsl` in WebGPU mode. Keep one resolved Three identity; this is not permission to install mismatched nested Three versions.
- Reads the selected Core entry's exports and auto-imports names beginning with `use`, including `useUniform`, `useUniforms`, `useNodes`, `useLocalNodes` and `useRenderPipeline` for TSL and pipeline work in this profile. It separately exposes `extend` as **`extendTres`** and the `TresObject` type, and adds the selected Core entry to generated type references. Explicit imports also use `@tresjs/core/webgpu`, where the name is `extend`, not `extendTres`. Call scene composables in descendant setup; `useRenderPipeline(main?, setup?)` configures the pipeline with callbacks or reads it without callbacks.
- Registers `TresCanvas` with separate client/server files. Three primitives such as `TresMesh` are **catalogue intrinsics**, not hundreds of Nuxt component imports. Add an extra constructor with `extendTres({ YourConstructor })` (or explicit `extend`) in client scene setup before using `TresYourConstructor`. Do not register a second Vue app/plugin.
- Scans direct `dependencies` and `devDependencies` with `@tresjs/` names in the app and **one immediate parent** manifest, if present; unions those with `tres.modules` (default `[]`). That list supplies package IDs to inspect, not Nuxt modules to install or options objects. Discovery is not recursive and unresolved packages/builds can be skipped.
- Registers ecosystem exports with uppercase names as Nuxt components and the rest as imports. The case rule does not validate that an export is a Vue component. With Cientos installed, `<OrbitControls />` and `useGLTF` come from `@tresjs/cientos/webgpu`. Explicit equivalents use the same entry. Import `@tresjs/cientos/styles.css` only for a helper that needs its DOM styling.
- In WebGPU mode the [entry selector](https://github.com/Tresjs/tres/blob/%40tresjs/nuxt%405.10.0/packages/nuxt/src/entries.ts) prefers a declared `./webgpu` entry **before** checking the WebGL-only deny list. The published [post-processing 3.14.0 WebGPU entry](https://unpkg.com/@tresjs/post-processing@3.14.0/dist/webgpu.js) exposes `EffectComposer` as a component and `defineEffect` as a composable import under that rule. Explicit imports from the same entry are also valid. Older post-processing versions without that entry are skipped with a warning; use the [post-processing reference](tresjs-post-processing.md) for the TSL composer and its render ownership, not the root-entry GLSL pipeline.
- For packages with `/webgpu`, uppercase exports present only at the root become components in `.nuxt/tres/webgpu-stubs.mjs`; mounting one throws a named error. This does not port legacy Cientos helpers or post-processing effects. Lowercase exports missing from `/webgpu` are not stubbed. Other packages not on the deny list may fall back to their root entry, so successful discovery does not certify renderer safety. [Stub implementation](https://unpkg.com/@tresjs/nuxt@5.10.0/dist/runtime/webgpuStub.js).

The module **assigns**, rather than composes, `vue.compilerOptions.isCustomElement` to Tres's predicate. The predicate recognizes `Tres[A-Z]…`, `tres-…` and `primitive`, with exceptions for Vue components including `TresCanvas`, `TresPortal` and `TresCanvasContext`. If the host has unrelated custom elements, compose the predicates **after module setup**: for example, in `modules:done`, capture the installed Tres predicate as `isTres` before assigning `tag => isTres(tag) || tag.startsWith('company-')`. Do not mark `TresCanvas` or all tags custom. [Exact predicate](https://unpkg.com/@tresjs/core@5.12.0/dist/template-compiler-options.mjs).

`tres.glsl` defaults to `false`; `true` installs `vite-plugin-glsl` to import shader text, not to translate GLSL or make `ShaderMaterial` work with WebGPURenderer. `tres.devtools` defaults to `true`; `false` skips the optional local iframe/tab, not all Nuxt DevTools. The packaged UI is served at `/__tres_nuxt_devtools` by Vite middleware; the source-development branch proxies to `localhost:3300`, not a hosted service. Do not expose development servers or scene inspection to untrusted networks. [Published module](https://unpkg.com/@tresjs/nuxt@5.10.0/dist/module.mjs).

Even with `tres.devtools: false`, the published module imports `@nuxt/devtools-kit` at module load without declaring it in [its manifest](https://registry.npmjs.org/@tresjs/nuxt/5.10.0). For this separate app, declare [kit 3.4.4](https://registry.npmjs.org/@nuxt/devtools-kit/3.4.4) directly, rather than relying on the older Nuxt DevTools tree being hoisted. Nuxt 4.7.1 no longer bundles that tree. Verify the actual linker resolves the import before adopting this profile; the UI flag does not remove the import, and installing a competing DevTools module is not the fix.

### Client scene with an SSR-readable alternative

The module's server `TresCanvas` returns only `<span />` and does not render the scene. The client wrapper forwards attributes/listeners and the **default slot**, not a fallback slot. The explicit `<ClientOnly #fallback>` pattern below provides loading markup; it is not required to make the module canvas client-only. Keep required instructions, links and data in normal DOM **outside** the scene. The `.client.vue` scene keeps browser-only setup out of SSR; do not run `useTres` in the parent page or at module scope. [Server wrapper](https://unpkg.com/@tresjs/nuxt@5.10.0/dist/runtime/TresCanvas.server.vue), [client wrapper](https://unpkg.com/@tresjs/nuxt@5.10.0/dist/runtime/TresCanvasWebGPU.client.vue).

Add `app/components/LocalTresScene.client.vue`:

```vue
<!-- app/components/LocalTresScene.client.vue -->
<template>
  <TresPerspectiveCamera :position="[3, 2, 4]" :look-at="[0, 0, 0]" />
  <OrbitControls />
  <TresMesh>
    <TresBoxGeometry :args="[1, 1, 1]" />
    <TresMeshBasicNodeMaterial color="#82dbc5" />
  </TresMesh>
</template>
```

This uses generated Cientos imports and a catalogue material from `three/webgpu`, without models, fonts, HDRIs, decoders or CDN dependencies. Add `app/pages/scene.vue`:

```vue
<!-- app/pages/scene.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const failed = ref(false)
function onCanvasError(cause: unknown) {
  console.error(cause)
  failed.value = true
}
</script>

<template>
  <section>
    <h1>Local cube</h1>
    <p>A mint-coloured cube. Drag to orbit; scroll to zoom.</p>
    <p>The description remains available without graphics support.</p>
    <p v-if="failed" role="status">The 3D view is unavailable.</p>
    <div v-else style="height: 24rem">
      <ClientOnly>
        <TresCanvas clear-color="#17202a" @error="onCanvasError">
          <LocalTresScene />
        </TresCanvas>
        <template #fallback><p>Loading optional 3D view…</p></template>
      </ClientOnly>
    </div>
  </section>
</template>
```

The container has deterministic dimensions to avoid a zero-height canvas/layout jump. Scene objects are rendered by Tres's custom renderer, not by the DOM renderer: do not put `<p>`, Vuetify controls or an application layout inside its primitive tree. A DOM-overlay helper has its own mounting/accessibility contract; it is not an SSR alternative. Core's `error` event covers its initialization/render-manager errors; a Cientos unsupported-helper setup throw or an independent loader failure needs a Vue error boundary/that loader's error state, not a promise that this canvas handler catches every descendant exception. Never display raw asset URLs, private metadata or internal exception details to users.

### Assets, teardown and privacy

Nuxt owns routing, server rendering and request state; each mounted canvas owns its renderer/context and Tres scene lifetime. A descendant `useLoop` subscription belongs to the component scope; remove separately created timers, listeners and unmanaged GPU resources on teardown. Keep Three instances shallow/non-proxied; never serialize a renderer, geometry, material, texture or scene graph into `useState`, Pinia SSR payloads or `useAsyncData`. Server loaders may return serializable model metadata, but browser Three loaders and WebGPU initialization belong behind the client boundary.

Nuxt `public/models/cube.glb` is served as `/models/cube.glb`, **not** `/public/models/cube.glb`; adjust URLs for the host's base/CDN deliberately. Anything in `public/` is public: no confidential models, session tokens or tenant-specific assets. For private models use the application's authorized asset delivery and identity lifecycle, not an obscured filename. Clear identity-scoped loader caches/resources when the session changes, in addition to the private query-cache contract above. A scene's retained/shared assets must not be disposed while another consumer still uses them; choose one owner for cache eviction, geometry/material/texture disposal and any blob URL revocation. See [Tres ownership and renderer limits](tresjs.md), including the preserved older-version caveats.

The package/module setup requires no Tres account, API key, telemetry endpoint or hosted backend. Loading a remote model, font, HDRI or Draco/KTX decoder is still a browser request; configure local URLs/decoder paths and inspect the actual Network panel if self-hosting/no-egress is required. Installing a helper alone is not proof it has no external default assets. Do not feed signed URLs or secrets into generated component headers, committed configs, SSR payloads or developer screenshots.

### Release transitions and acceptance recipes

The October release inventory covered **23 Nuxt entries through 5.8.0**; many were dependency-only releases. Relevant transitions:

- Module 3.0.0 moved to core 4; 3.0.5 recorded a `useEnvironment` Nuxt fix. Do not copy that old module/core pairing into this profile.
- Module 4.0.0 raised the Nuxt support baseline to 3.16.0. The 5.0 prerelease/stable transition adopted Nuxt 4/core 5 and new devtools; its RC fixed wrapper attribute forwarding, and 5.0.1 followed a core regression fix.
- 5.1.5's GitHub release highlights a core canvas forwarding revert; the package changelog lists the core 5.3.1 bump. Do not infer a new module option from that release title. 5.7.3 selected core 5.9.3 and therefore is not the `/webgpu`-entry module recipe.
- **5.8.0** added renderer-aware `/webgpu` entry selection, updated Core to 5.10.0 and fixed packaged devtools favicon/path handling; 5.4.0's earlier icon/dark-mode fix was not a renderer change. [5.8.0 release](https://github.com/Tresjs/tres/releases/tag/%40tresjs/nuxt%405.8.0), [5.1.5 release](https://github.com/Tresjs/tres/releases/tag/%40tresjs/nuxt%405.1.5).
- **5.8.1**, **5.9.0** and **5.10.0** were dependency-only transitions to Core 5.10.1, 5.11.0 and 5.12.0 respectively. See the [5.10.0 release](https://github.com/Tresjs/tres/releases/tag/%40tresjs/nuxt%405.10.0) and [tagged changelog](https://github.com/Tresjs/tres/blob/%40tresjs/nuxt%405.10.0/packages/nuxt/CHANGELOG.md), which also retains pre-monorepo history.
- [Cientos 5.12.0](https://github.com/Tresjs/tres/releases/tag/%40tresjs/cientos%405.12.0) uses `RenderTarget` for WebGPU FBO APIs; the cube's `OrbitControls` setup is unchanged. [Post-processing 3.13.0](https://github.com/Tresjs/tres/releases/tag/%40tresjs/post-processing%403.13.0) adds HDR/LDR effect stages to the WebGPU composer; select order/stages using the separate [effects reference](tresjs-post-processing.md). The module's registration is not evidence that HDR/LDR effects work with Nuxt hydration or on r187.
- [Cientos 5.13.0](https://github.com/Tresjs/tres/releases/tag/%40tresjs/cientos%405.13.0) adds native WebGPU entries for `ContactShadows`, `MeshPortalMaterial`, `MeshReflectionMaterial` and `MeshTransmissionMaterial`. `ContactShadows` is therefore no longer a valid root-only stub probe at this version. [Post-processing 3.14.0](https://github.com/Tresjs/tres/releases/tag/%40tresjs/post-processing%403.14.0) adds its first built-in WebGPU effects; publication and module registration are not device or hydration evidence.

**Acceptance recipe for this separate Nuxt profile.** The [audit](../assets/current-audit.json) records earlier generated imports, strict app type checking, production build and no-JavaScript SSR on Nuxt 4.6.2/Vue 3.5.44 with the r186 pairing, not a rerun under Bun, Nuxt 4.6.4, Cientos 5.13.0 or post-processing 3.14.0. Neither the current r187 workbench nor archived device reports verify Nuxt hydration or rendering, or transfer exact r186 effects evidence to r187.

1. In the separate Nuxt app, run `bunx --bun --no-install nuxt prepare`. In `.nuxt/imports.d.ts`, component declarations and generated type references, check Core `/webgpu` (including the TSL composables, `extendTres` and `TresObject`) and Cientos `/webgpu` (`OrbitControls` and `useGLTF`). With optional post-processing installed, check its `/webgpu` component `EffectComposer`, import `defineEffect` and root-only component stubs. Without it, the cube has no effects dependency or post-processing registrations.
2. Run `bun run typecheck` and `bun run build` with the scripts from [the core profile](nuxt.md#start-and-generated-types), then serve the Nitro Bun output with `NODE_ENV=production bun .output/server/index.mjs`. Request `/scene` before JavaScript: heading, description and `<ClientOnly>` fallback must exist, without browser globals or a serialized Three graph. Hydrate and navigate away/back: no mismatch, one canvas, usable orbit interaction and cleanup on unmount. Induce an initialization failure and check that the DOM description and unavailable status remain.
3. Exercise the **same scene** in native WebGPU and WebGPURenderer's forced WebGL2 backend. For the latter, supply a client-only `renderer` factory importing `WebGPURenderer` from `three/webgpu` and returning `new WebGPURenderer({ canvas: toValue(ctx.canvas), forceWebGL: true })` (type `TresRendererSetupContext` from `@tresjs/core/webgpu`, `toValue` from `vue`). This is a test variation, not a production fallback switch. In a separate negative fixture mount `AccumulativeShadows`, a [root](https://unpkg.com/@tresjs/cientos@5.13.0/dist/trescientos.js)-only export absent from the [5.13.0 WebGPU entry](https://unpkg.com/@tresjs/cientos@5.13.0/dist/webgpu.js), and require its named “not available for WebGPU yet” error. If adding the optional composer, exercise the complete effects scene in both backends and verify that disabling/unmounting the composer restores direct rendering; follow the [effects acceptance recipe](tresjs-post-processing.md). Review asset requests and private-route policy separately. Generated declarations do not prove runtime behavior.
