# Setup and tooling

Read for a new Vue/Vite application, dependency/toolchain changes, TypeScript or
SFC type errors, Biome linting, aliases, environment variables, CSS integration,
and build scripts.
For a local application change, inspect the existing setup rather than replacing
it with this example. Read [Vuetify setup](vuetify-setup.md) only when Vuetify is
selected; [Nuxt](nuxt.md) owns Nuxt host lifecycle and module boundaries.
[Debugging and SSR](debugging-ssr.md) owns hydration diagnostics and request-isolation
investigation. [Migration](migration.md) owns actual application/API upgrades.
For an explicitly selected OpenVue alternative, use its [dedicated Vite shell](openvue-setup.md#setup-in-a-dedicated-vite-app), not the default Vuetify workbench. The [official Nuxt module profile](openvue-setup.md#official-nuxt-module-complete-separate-application) has a separate host lifecycle. [OpenVue theming](openvue-theming.md) owns token/PT/layer contracts.

## Exact example baseline and API status

The bundled [dependency manifest](../assets/example-app/package.json) pins stable
packages; these are a reproducible direct-dependency snapshot, not a claim that
every package is the latest release or that all combinations have been exercised.
These are the standalone defaults, not version ceilings for existing apps.
The [routing](routing.md) and [state](state.md) references distinguish current
authoring from incumbent and separately executed profiles. Changing these
pins does not renew historical receipts.

| Package | Exact example version | Responsibility |
| --- | --- | --- |
| `vue` | `3.5.47` | Runtime and matching SFC compiler via `vue/compiler-sfc` |
| `vuetify` | `4.3.6` | UI components/styles |
| `pinia` | `4.1.0` | Local in-memory task state |
| `@vue/devtools-api` | `8.2.1` | Explicit peer dependency of Pinia 4.1.0 |
| `vue-router` | `5.6.1` | SPA navigation through the classic `vue-router` entry |
| `@tresjs/core` | `5.12.0` | Graphics scene runtime; renderer selected by entry |
| `three` | `0.187.0` | Three.js r187 rendering and scene primitives |
| `@types/three` | `0.187.0` | Matching r187 development declarations |
| `vite` | `8.4.1` | Dev server and production bundling |
| `@vitejs/plugin-vue` | `6.1.1` | Vue SFC transform and HMR |
| `typescript` | `6.0.3` | TypeScript language/compiler compatible with the pinned Vue checker |
| `vue-tsc` | `3.3.14` | Type checking `.ts` and `.vue` files |
| `@types/bun` | `1.4.5` | Bun globals and runtime declarations |

[Vite 8.4.1](https://registry.npmjs.org/vite/8.4.1) and
[plugin-vue 6.1.1](https://registry.npmjs.org/@vitejs%2fplugin-vue/6.1.1)
publish a Node engine range of `^20.19.0 || >=22.12.0` for their Node runtime
profile. The plugin's peer ranges include Vite 8 and Vue 3.5.47.
The workbench instead pins Bun **1.4.5** in `packageManager` and `engines.bun`;
its Vite and `vue-tsc` scripts select Bun and do not invoke a separate Node
executable. Follow [Bun's TypeScript guide](https://bun.com/docs/runtime/typescript)
and declare `@types/bun` directly; it provides Bun's type entry and pulls in
`bun-types`, which in turn depends on `@types/node`. Vite also declares an
optional `@types/node` peer. Those compatibility declarations may remain in
the dependency tree for tooling and Bun-supported imports such as `node:url`;
neither the declarations nor those imports require a system Node runtime.
Preserve an incumbent tool's runtime policy and verify Bun compatibility
before overriding a shebang for any other tool.

[`vue-tsc` 3.3.14](https://registry.npmjs.org/vue-tsc/3.3.14) declares TypeScript
`>=5.0.0`, but that range is not an SFC compatibility guarantee. In isolated
probes recorded on **2026-11-22** on Bun **1.4.5**, TypeScript **7.0.2** with `vue-tsc` **3.3.14** failed
because `typescript/lib/tsc` could not be resolved. Bun's native `bun check`
also failed on a real `.vue` import; it does not replace the Vue SFC checker
for this profile. TypeScript **6.0.3** with `vue-tsc` **3.3.14** passed a valid
SFC and caught a deliberate template error (**TS2339**). This is bounded checker
evidence, not an application build or dependency-tree result. Keep the full
`vue-tsc --noEmit` scope, including real `.vue` files.

In the earlier Bun 1.4.5 probe, `vue-tsc` 3.3.13 (Volar `@volar/typescript` 2.4.28)
ran unpatched TypeScript because Bun's native module loader bypassed Volar's
`fs.readFileSync` hook. SFC imports could fail with TS2307; a wildcard `*.vue`
declaration could hide that error and let the command pass without checking SFCs.
Use `vue-tsc` 3.3.14 with Volar 2.4.30 instead: the
[upstream fix](https://github.com/volarjs/volar.js/pull/310) loads the patched
compiler via `Module#_compile`, and the upgraded Bun probe caught a deliberate
type error inside a `.vue` component. Do not use a wildcard shim as a workaround.

## Existing application or greenfield?

| Situation | Action |
| --- | --- |
| Existing app, monorepo, or framework-owned config | Read workspace package manifests, lockfile, `packageManager`, runtime policy, Vite/framework config, `tsconfig` references, aliases, scripts, CSS entry and plugin registration. Preserve its package manager and conventions. |
| New ordinary Vue SPA | Use official `create-vue`, choose TypeScript, and add Router/Pinia/testing only for actual requirements; or copy the complete bundled workbench when its scope matches. |
| New minimal Vite experiment | `create-vite` supports `vue-ts`; it is a smaller starting point, not a replacement for a selected framework's generator. |
| Nuxt/SSR/SSG application | Use that framework's own modules, generated types and server/client configuration. Do not paste SPA `main.ts`, history, or environment assumptions into it. |
| Vue CLI/webpack incumbent | Keep narrow work compatible; a Vite migration is a separate scoped change with deployment, plugin, env and build parity. |

For a **new directory**, the official rolling generator is:

```sh
bunx --bun create-vue@latest
```

Choose TypeScript and add Router, Pinia or tests only as needed. Skip ESLint if
offered; see [Biome linting](#biome-linting). For a minimal Vue/TypeScript
experiment, use `bunx --bun create-vite@latest my-vue-app --template vue-ts`.
Both rolling entrypoints were checked with `--help` under Bun, not as full
template or dependency verification. They fetch current releases, not this
skill's pinned snapshot. In the new directory, inspect the generated tool
versions and runtime policy. For a Bun app, run `bun install`, verify those
tools under Bun and make the CLI launches explicit before `bun run dev`.
The workbench scripts below show the launch syntax for the pinned Vite and
`vue-tsc` versions. Do not run a generator over a populated app. Keep generated
TypeScript project references that separate app, configuration and test globals.
If the project declares another manager or runtime, respect that choice.

### Package-manager and lockfile care

1. Respect the repository's declared manager/version and authoritative lockfile;
   the Bun preference applies to new/equivalent workflows, not forced migration.
   Do not introduce `bun.lock` beside an incumbent npm/pnpm/Yarn lock or update
   unrelated workspace dependencies. Install from the correct workspace root.
2. For a new Bun snapshot, `bun install` resolves dependencies and creates/updates
   `bun.lock`; commit the generated lockfile with the application. Exact direct
   pins alone do not lock the transitive tree. To intentionally add a package,
   use `bun add`; `bun add --exact vue@3.5.47` adds an exact runtime pin, while
   `bun add --dev --exact vue-tsc@3.3.14` adds an exact development pin. These are
   examples for a project choosing these versions, not instructions to downgrade
   an incumbent app. Commit manifest and lock changes together.
3. For locked reproduction, first require a nonempty committed `bun.lock`, then
   use `bun install --frozen-lockfile` with **Bun 1.4.5**. The frozen flag rejects
   resolution changes against the committed text lock. It does not guarantee
   the lockfile exists or create a clean dependency tree; require the file
   explicitly (see the POSIX check below), and use a fresh checkout or copy
   when a clean tree is needed. Keep the matching lock and `npm ci` only when
   maintaining an incumbent npm workflow.
4. An explicitly requested migration may use Bun's automatic existing-lock import.
   Preserve the old lock until resolved package versions/integrities and direct
   pins have been compared, then retain one authoritative lock. Earlier migration
   notes recorded an npm lockfile-v3 → Bun 1.4.3 cutover preserving 88 package
   name/version/integrity records and nine direct pins before removing the old
   `package-lock.json`. That is historical evidence, not a fresh comparison:
   the deleted npm lock is not available to this source review. Do not hand-edit
   resolutions or certify another migration from those counts.
   The archived **Bun 1.4.3** checks reported that a missing lock could resolve
   without saving and an imported npm/Yarn/pnpm or binary Bun lock could write
   a migrated `bun.lock` even with the frozen flag.
   [Exact 1.4.3 checks and migration exception](https://github.com/oven-sh/bun/blob/bun-v1.4.3/src/install/PackageManager/install_with_manager.rs#L2164-L2195)
   apply to that release; neither case was locked reproduction.
5. Inspect engine/peer conflicts rather than hiding them with force flags. Bun
   dependency lifecycle scripts follow a trust policy, not npm's default behavior:
   inspect install output and `bun pm untrusted`. Review any required script before
   granting trust to that specific package; never trust all merely to make an
   install pass. Omitting `trustedDependencies` uses Bun's built-in default allowlist
   for npm packages; specifying the field replaces that default list. This fixture
   leaves it omitted. Earlier Linux migration notes reported no blocked scripts
   and zero entries from `bun pm untrusted`; they identified optional Darwin-only
   `fsevents` as the old lock's only `hasInstallScript` package. These are historical
   observations, not a newly executed install or a fresh inspection of the deleted
   lock, and establish neither macOS behavior nor that every ecosystem script runs.
6. Keep one intended Vue runtime per application. For lower-level compiler tools,
   prefer `vue/compiler-sfc`; if `@vue/compiler-sfc` is explicitly installed, match
   its version to `vue`. Also align `@vue/server-renderer` with Vue when used.
   Do not install a Vue 3.6 compiler to obtain macros for a Vue 3.5 runtime.

## Run the bundled workbench

Use a fresh copy if changes should not modify the installed skill. Keep its
committed `bun.lock`, install Bun **1.4.5**, and confirm `bun --version` matches
`packageManager`. From the skill root, in a POSIX shell:

```sh
cd assets/example-app
test -s bun.lock || { echo "Missing committed bun.lock" >&2; exit 1; }
bun install --frozen-lockfile
bun run typecheck
bun run build
bun run dev
```

These commands are runnable instructions, not recorded typecheck/build results.
Do not substitute plain `bun install` for locked reproduction: that is the
resolution/update workflow above. Bun resolves script binaries from local
`node_modules/.bin`. For the pinned tools, `bun --bun <bin>` or
`bunx --bun --no-install <bin>` runs a locally installed CLI under Bun even if
its shebang says `node` and Node is on `PATH`. Pass application arguments after
the script name directly: `bun run dev --host 127.0.0.1 --port 5173 --strictPort`
binds to loopback and fails instead of selecting another port if 5173 is busy.
These flags are defined in the [Vite 8.4.1 CLI](https://github.com/vitejs/vite/blob/v8.4.1/packages/vite/src/node/cli.ts).
The example needs no root lint configuration, `.env`, API keys, backend, external
font or icon service.
It provides Tasks (`/`), About (`/about`) and a lazy Graphics (`/graphics`) route,
light/dark UI, validated task creation, completed-state toggling and reset
confirmation; all task state is memory-only and resets on reload. Graphics waits
for explicit **Start scene** before importing renderer packages. It mounts one
renderer per scene: the default experimental WebGPURenderer uses
`@tresjs/core/webgpu`, and the explicit compatibility WebGLRenderer uses
`@tresjs/core`. The actual initialized backend is shown separately from the
renderer family. The workbench does not switch families automatically.
Stop, renderer change, native loss or leaving the page retires its scene;
returning never starts it automatically. Hide/show and width changes retain the
mount, with a positive-size draw gate that waits for the canvas buffer to match.
The DOM description and errors remain available without graphics, and optional
rotation respects reduced motion. See the [workbench composition](tresjs.md#bundled-workbench-composition).
The [archived Core 5.9.3 renderer-factory recipe](tresjs.md#experimental-webgpu-and-custom-rendering)
and its Three 0.186.1 device evidence are not the current workbench profile.
This example does not certify native hardware or demonstrate persistence,
authorization, SSR or deployment.

For new compatible Vite scenes, prefer WebGPURenderer and use the
[current Core/Cientos WebGPU entry guide](tresjs-webgpu.md) for imports and
compiler setup. Add Cientos only for its helpers. Claim WebGL2 fallback only
when all scene materials, effects, dependencies and enabled features work
on both WebGPURenderer backends. Use WebGLRenderer explicitly for unported
GLSL ShaderMaterial/onBeforeCompile, legacy EffectComposer or other
incompatible pipelines. It is not an interchangeable automatic fallback.

| Script | Actual command | What success establishes |
| --- | --- | --- |
| `bun run dev` | `bun --bun vite` | Development server starts; inspect its actual printed URL/port |
| `bun run typecheck` | `bun --bun vue-tsc --noEmit` | Selected TypeScript/SFC inputs satisfy the configured types |
| `bun run build` | `bun --bun vite build` | Production assets can be bundled; not a type or behavior check |

Vite does not typecheck during transpilation. Keep `typecheck` and `build` as
separate scripts or explicitly run both in the application's CI. Do not infer one
from the other. Vite 8 uses **Oxc** for TypeScript transformation and **Rolldown**
for bundling; older esbuild/Rollup-specific configuration recipes need version
review, not mechanical copying. See [Vite features](https://vite.dev/guide/features).

For isolated SFC evidence, distinguish `parse`, `compileScript`, and
`compileTemplate` (or `compileScript` with explicit `inlineTemplate: true`).
Parsing a descriptor or compiling setup alone does not establish template code
generation. Inspect returned template/style diagnostics, supply the real binding/
compiler options, and distinguish client from SSR compilation. Even successful
block compilation does not resolve the application's imports, CSS preprocessors,
plugin transforms or bundle graph; use the real build for those and runtime tests
for behavior. [Exact compiler workflow](https://github.com/vuejs/core/blob/v3.5.47/packages/compiler-sfc/README.md),
[3.5.47 compiler options/results](https://unpkg.com/@vue/compiler-sfc@3.5.47/dist/compiler-sfc.d.ts).

## Biome linting

For a new standalone Vue app on Bun, pin **Biome 2.6.10** as a development
dependency and commit the updated lockfile:

```sh
bun add --dev --exact @biomejs/biome@2.6.10
```

Put this `biome.json` in the app root. It opts into Biome's experimental
[full Vue SFC support](https://biomejs.dev/introduction/language-support/#html-super-languages-support)
for templates, scripts and styles rather than checking only script blocks.
Start with the recommended preset, Vue's recommended domain and selected
rules such as stable `v-for` key checks and type-aware floating-promise checks.
Adjust the allowlist to the project's authored files. Keep build output,
generated files, vendor code and archived example sources or Markdown fences
outside the gate.

```json
{
  "$schema": "https://biomejs.dev/schemas/2.6.10/schema.json",
  "files": {
    "includes": ["src/**", "tests/**", "vite.config.ts", "index.html", "!**/generated", "!!**/dist"]
  },
  "html": { "experimentalFullSupportEnabled": true, "formatter": { "enabled": true } },
  "linter": {
    "enabled": true,
    "domains": { "vue": "recommended", "types": "recommended" },
    "rules": {
      "preset": "recommended",
      "correctness": { "useVueValidVFor": "error" },
      "nursery": { "noFloatingPromises": "error" }
    }
  }
}
```

Run `bunx --bun --no-install biome lint . --error-on-warnings` from the app root.
This gate reads but does not write files and fails on warnings as well as errors.
For safe fixes, add `--write` to the lint command; do not enable automatic unsafe
fixes. To format, use `bunx --bun --no-install biome format --write` with a
specific file path. Keep `bun run typecheck` (`vue-tsc`) and `bun run build`
separate: lint neither checks all Vue types nor proves the app bundles or works.
Preserve an incumbent project's lint policy unless migration is requested. This
recipe does not depend on Vue Kit's repository-root Biome configuration; the
installed workbench does not require Biome.

## Minimal configuration and plugin ownership

The following is a **complete alternative `vite.config.ts`** for a Vue SPA using
an optional `@` alias. It is not an instruction to overwrite the fixture or an
incumbent framework config. The Bun typing setup below includes compatibility
declarations for the `node:url` import without requiring a Node executable.

```ts
import { fileURLToPath, URL } from 'node:url'
import vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
})
```

Matching **complete minimal `tsconfig.json`** for this single-project SPA variant:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "types": ["vite/client", "bun"],
    "strict": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "jsx": "preserve",
    "jsxImportSource": "vue",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.vue", "vite.config.ts"]
}
```

For a larger project, separate browser and tooling/test configurations so
runtime or test globals do not leak into browser code. Preserve generated
`@vue/tsconfig` and project references when present. `paths` informs TypeScript; the explicit Vite
alias resolves runtime imports. Vite 8 also offers `resolve.tsconfigPaths`, but
choosing that is an alternative to duplicate alias ownership, not a required
extra plugin. `target` in tsconfig does not configure Vite's browser support;
choose Vite's production `build.target` from actual supported browsers.

[TypeScript 6 defaults `compilerOptions.types` to an empty array](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html#types-now-defaults-to-).
List the ambient packages this project needs explicitly: the single-project
example selects `vite/client` for Vite client types and `bun` (from `@types/bun`)
for runtime tooling types. In split configs, keep these entries in the projects
that need them. Imported modules still receive their normal types.
Add genuine ambient prerequisites deliberately (for example the
[VueUse Bluetooth/Temporal types](vueuse.md#authoring-globals-and-reproducible-typing-scope));
do not replace missing declarations with invented globals or runtime polyfills.
See [TypeScript `types`](https://www.typescriptlang.org/tsconfig/types.html).

- `vue()` handles SFCs. Add `@vitejs/plugin-vue-jsx` only for actual JSX/TSX use;
  TypeScript's JSX options alone do not provide Vue's full JSX transform.
- Respect each plugin's documented ordering. Vite groups `enforce: 'pre'`, normal,
  and `enforce: 'post'` plugins around its core/build plugins; array position is
  not the only ordering rule. Do not blanket-set every plugin to `pre`.
- The fixture uses explicit Vuetify component/directive registration and **no**
  `vite-plugin-vuetify`. If choosing that optional plugin for auto-imports or
  Sass customization, follow [Vuetify setup](vuetify-setup.md) for the verified
  plugin API/order. Do not register competing component resolvers for the same UI.
- Auto-imports, DevTools plugins, bundle visualizers, compression and monitoring
  integrations are optional, not an “essential plugins” bundle. If incumbent,
  preserve their generated declaration ownership and include those declarations
  in typecheck. Do not invent ambient declarations to hide unresolved imports.
- At runtime, install application plugins before `mount`. Install Pinia before
  Router when initial navigation/guards use stores; pass the intended Pinia
  instance to store calls outside component setup when context is unavailable.
  Install Vuetify before mounting its components. Vite's transform-plugin order
  and Vue's `app.use` registration order solve different problems; neither is a
  universal alphabetical ordering rule. See [state](state.md) and
  [routing](routing.md) for injection and initial-navigation details.

### Strict templates and native data attributes

For the pinned **vue-tsc / `@vue/language-core` 3.3.14** profile, the published
defaults are **`dataAttributes: []`** and **`htmlAttributes: ["aria-*"]`**.
When legitimate native `data-*` attributes are part of the application contract,
this supported configuration can be merged into the existing tsconfig:

```json
{
  "vueCompilerOptions": {
    "strictTemplates": true,
    "dataAttributes": ["data-*"]
  }
}
```

This option **skips attribute typechecking for matching names**; it does not
validate their values, selector spelling, virtual-row indices, or measurement
registration. Keep those application invariants in typed helpers and behavioral
checks where required. It does not turn off unknown component-prop checks or
permit unrelated undeclared props such as `unknownProp`; retain strict template
checking and fix actual consumer defects. Prefer a narrower pattern when only a
specific data-attribute namespace is intended. Do not broaden `htmlAttributes`
to `["*"]` or disable strictness as a substitute.
[Exact 3.3.14 option table](https://unpkg.com/@vue/language-core@3.3.14/README.md),
[exact defaults/resolver](https://unpkg.com/@vue/language-core@3.3.14/lib/compilerOptions.js),
[official option semantics](https://github.com/vuejs/language-tools/wiki/Vue-Compiler-Options#dataattributes).

### CSS, assets, and production boundaries

Load global CSS explicitly from the application entry; the fixture imports
`vuetify/styles` before app-specific styling. Scoped SFC styles remain local;
use deliberate global tokens/resets instead of a second UI framework's reset.
Sass syntax requires a separately selected compatible Sass dependency; plain
Vuetify CSS does not. Component auto-imports do not imply icon fonts or their CSS
are loaded. Keep icon strategy and required assets explicit.

Vite handles imported assets and extracts production CSS. Start with its defaults;
do not disable CSS splitting, choose `esnext`, force manual vendor chunks, or
raise chunk warnings merely to silence feedback. Measure a real requirement
before changing output strategy. A hidden source map is still a generated file;
exclude it from public deployment or upload/delete it deliberately if it contains
sensitive source. A dev proxy is neither a production API server nor authorization.
Do not expose the dev server on all interfaces unless needed and permitted.

## Advanced tooling: diagnose and change one contract

These contracts use **Vite 8.4.1** (published Rolldown range `~1.3.4`); they are not a
request to add every optional integration. Preserve the installed framework's
configuration owner and use its matching plugin declarations.

| Task | Action and failure boundary |
| --- | --- |
| Local HTTP/WebSocket backend | `server.proxy` matches path prefixes (or `^` regexes). Set a fixed trusted `target`; rewrite only the prefix the backend does not accept. `changeOrigin` adjusts the upstream Host header, not browser authorization. `ws: true` forwards upgrades; ensure the backend validates Origin/auth. Do not enable `rewriteWsOrigin` to bypass CSRF checks. A nonrelative Vite `base` must prefix matching rules. |
| Dev access or CORS failure | `server.host` controls bind interfaces; `allowedHosts` limits accepted names; `server.cors` controls which browser origins can read the dev response. None replaces another or backend authentication. Keep explicit trusted host/origin lists, not blanket `true`; avoid exposing source via LAN/public bindings or DNS rebinding. Proxying makes the browser call the dev origin, not a production CORS solution. |
| Debug a transformed source | Dev transform maps are separate from `build.sourcemap`. Build `false` emits none; `true` emits separate `.map` files with a linking comment; `'inline'` embeds maps into JS; `'hidden'` emits maps without the comment. Match generated file/release and original source paths. Set a debugger's web root to the actual workspace and map actual URL prefixes only when needed; do not paste webpack path overrides into a Vite session. |
| Application-owned production symbolication | Preserve source maps through all transforms and retain the **same** generated artifacts deployed by the CI job in an access-controlled application-owned artifact store. Match generated file/release and original sources when resolving a stack. Keep `.map` files out of public output, including CDN/storage copies; `'hidden'` alone is not access control. Do not introduce a hosted monitoring SDK, upload token or account as an implicit build prerequisite. |
| Components/API auto-imports | A resolver maps component names to actual package exports/styles; an API auto-import transform maps identifiers to imports. They are optional alternatives to explicit imports, not runtime registries. Keep one resolver per component namespace, include generated `.d.ts` files in the app's typecheck, and regenerate them when the scan/config changes. Generated declarations must agree with transformed runtime imports; neither suppress missing modules nor assume auto-imported components load icon CSS. |
| Reduce bundle/update cost | First inspect initial and lazy chunks, duplicate libraries, large assets and module evaluation. ESM named imports are clear, but namespace imports do **not** inherently disable tree shaking: static usage, package side effects and the bundler decide. In a published package, declare CSS/registration/polyfill side effects accurately; `sideEffects: false` can incorrectly remove them. Application `package.json` metadata does not rewrite dependencies' contracts. |
| Split chunks deliberately | Start with dynamic route/component imports and default splitting. Vite 8 uses `build.rolldownOptions`; `build.rollupOptions` is a deprecated alias, not proof every old Rollup option works unchanged. Advanced grouping uses Rolldown `output.codeSplitting.groups` after inspecting the locked version. Splitting every `node_modules` path is fragile for scoped packages, pnpm paths, request overhead and execution ordering; a forced vendor chunk can eagerly load lazy dependencies or reorder side effects. Keep order-sensitive modules together and measure cache hits/network waterfalls. |
| Tune transformation/minification | Vite 8 defaults to Oxc and Rolldown; do not copy `minify: 'esbuild'`, old optimizer options, CSS-unsplitting or `target: 'esnext'` as universal speed fixes. `optimizeDeps` targets development prebundling, not a general production chunk plan. Preserve supported browser/WebView targets, async CSS loading and measured correctness before changing defaults. |
| Deliver compressed output | `.gz`/`.br` files alone do nothing. Configure the real host/CDN to select an accepted encoding, return the original MIME type plus correct `Content-Encoding`, and vary cache entries by `Accept-Encoding` (`Vary`). Retain an identity representation, avoid double compression, and inspect actual response/transfer sizes. Compression changes transfer cost, not parsed JS or execution cost. |
| Optimize images | Supply intrinsic width/height (reserve aspect ratio), useful `alt`, responsive `srcset`/`sizes` or `<picture>` formats with a fallback, and appropriately sized encoded assets. Preserve SVG `viewBox` and visual semantics when optimizing. `decoding="async"` is a hint; `loading="lazy"` suits offscreen images, **not** the likely LCP/hero image. Use eager loading and, when justified, `fetchpriority="high"` for that image rather than assigning high priority to all assets. |
| Establish improvement | Record release, device/network, route/interaction and dataset. Compare production bundle graphs and real network transfer, then CPU/render work and field distributions; smaller gzip alone is not proof of lower interaction latency. Core Web Vitals are LCP, CLS and **INP**; old `onFID` code is obsolete. FCP/TTFB are useful diagnostics, not replacements. Use an analyzer compatible with the locked Rolldown/Vite release; a treemap does not establish runtime benefit. |

Complete alternative dev config; **requires an application-owned local backend**
on port 3000. It does not provide that backend, and is not a production proxy:

```ts
import vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [vue()],
  server: {
    host: '127.0.0.1',
    port: 5173,
    strictPort: true,
    proxy: {
      '/api': {
        target: 'http://127.0.0.1:3000',
        rewrite: path => path.replace(/^\/api(?=\/|$)/, ''),
      },
      '/ws': { target: 'ws://127.0.0.1:3000', ws: true },
    },
  },
})
```

Complete optional **web-vitals 6.2.3** module; call once from the browser bootstrap
when authorized. `report` is the application's real consent-aware reporting
contract, not an invented endpoint. This module does not adopt a backend or claim
observed performance:

```ts
import { onCLS, onINP, onLCP, type Metric } from 'web-vitals'

export function observeCoreVitals(report: (metric: Metric) => void) {
  onCLS(report)
  onINP(report)
  onLCP(report)
}
```

Report only permitted metric fields; avoid leaking URLs, user data or DOM content.
Investigate field regressions alongside a reproducible profile, not just a single
lab score. [Vite server options](https://vite.dev/config/server-options),
[build options](https://vite.dev/config/build-options),
[Rolldown splitting](https://rolldown.rs/reference/OutputOptions.codeSplitting),
[pinned vitals exports](https://unpkg.com/web-vitals@6.2.3/dist/modules/index.d.ts).

## Environment values are not credentials

[Vite env rules](https://vite.dev/guide/env-and-mode) expose `VITE_*` values to
client bundles as strings and replace them at build time. Never place secret API
keys, database passwords, private signing material, or provider credentials in
those variables, `define`, or serialized app state. A publishable browser key is
public by design, not a way to conceal a secret. Keep private operations behind an
application-owned server; changing a variable prefix is not a security boundary
if code later sends the value to the browser.

Complete optional `src/vite-env.d.ts` for a **public** title; no import statements:

```ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_TITLE?: string
}
```

Contextual component fragment consuming that optional public value:

```vue
<script setup lang="ts">
const title = import.meta.env.VITE_APP_TITLE?.trim() || 'Vue application'
</script>

<template>
  <h1>{{ title }}</h1>
</template>
```

No `.env` file is required for this example: the fallback is an explicit UI title,
not a fake service implementation. Declarations do not validate runtime env values.
Parse numbers/booleans intentionally; `Boolean('false')` is `true`. Mode-specific
files override generic files, while existing process env has highest priority.
Restart Vite after env changes. **Bun also preloads `.env` into `process.env`**,
so those already-present values can prevent Vite's mode-specific files from
overriding generic values. When Vite should own env-file selection, launch with
`bun --bun --no-env-file vite --mode staging` (or add `build` before `--mode`);
explicitly supplied process variables still win. See [Vite's Bun caveat](https://vite.dev/guide/env-and-mode#env-files)
and [Bun's env-file switch](https://bun.com/docs/runtime/environment-variables#disabling-automatic-env-loading).
Ignore local env files in version control; `*.local` alone does not prevent
accidental client bundling. `--mode staging` selects env mode and does not itself
make a development build. For browser runtime configuration, define a separately
validated public delivery mechanism rather than assuming build-time env changes
after deployment.

## SSR is a different setup

The workbench is a client-rendered SPA: `createApp`, a DOM mount, and browser
history are not an SSR implementation. SSR needs a server entry, client hydration
entry, request-scoped application/router/state, safe state serialization, and
appropriate server/client build/deployment handling. Browser-only imports may
execute before a runtime `window` guard; defer or replace them at the integration
boundary. Keep server-only credentials/modules out of the client graph.

Use Nuxt's module/runtime-config/server-route conventions in Nuxt, not generic
`defineNuxtPlugin`/`useNuxtApp` snippets in a Vite SPA. Vite's own SSR guide is a
low-level integration API, not a promise that adding `--ssr` converts an SPA into
a complete server app. Continue with [debugging and SSR](debugging-ssr.md).

## Proposed checks, not observed verification

When authorized, run the locked install and, separately, the application's
lint gate when configured, typecheck and production build. Exercise navigation
and direct route entry, validation, keyboard submission, dialog cancel/confirm
focus, light/dark UI and narrow layout
in the browser when they are affected. For deployment, check base paths, SPA
fallback or SSR route handling, public assets and credential exposure. Report only
commands and outcomes actually observed. The checker probes above do not
establish an application install, production build or browser result.

## Sources

- [Vue quick-start](https://vuejs.org/guide/quick-start.html), [TypeScript overview](https://vuejs.org/guide/typescript/overview.html), and [Vue 3.5.47 compiler-SFC README](https://github.com/vuejs/core/blob/v3.5.47/packages/compiler-sfc/README.md): scaffolding, SFC typechecking and matched compiler entry.
- Published metadata: [Vue 3.5.47](https://registry.npmjs.org/vue/3.5.47), [Vuetify 4.3.6](https://registry.npmjs.org/vuetify/4.3.6), [Vue Router 5.6.1](https://registry.npmjs.org/vue-router/5.6.1), [Vite 8.4.1](https://registry.npmjs.org/vite/8.4.1), [plugin-vue 6.1.1](https://registry.npmjs.org/@vitejs%2fplugin-vue/6.1.1), [TypeScript 6.0.3](https://registry.npmjs.org/typescript/6.0.3), and [vue-tsc 3.3.14](https://registry.npmjs.org/vue-tsc/3.3.14): exact versions, engines and peers. The example manifest records the remaining direct pins.
- [Vite features](https://vite.dev/guide/features), [plugin ordering](https://vite.dev/guide/using-plugins#enforcing-plugin-ordering), [shared config](https://vite.dev/config/shared-options), [env/modes](https://vite.dev/guide/env-and-mode), and [SSR boundary](https://vite.dev/guide/ssr): Vite 8 behavior. Prefer these current transform details over older references to esbuild in general Vue tooling prose.
- [Bun install](https://bun.com/docs/pm/cli/install), [lockfile/migration](https://bun.com/docs/pm/lockfile), [dependency lifecycle trust](https://bun.com/docs/pm/lifecycle), [script launching](https://bun.com/docs/runtime), and [bunx](https://bun.com/docs/pm/bunx): installation, migration and runtime boundaries. See the [Bun 1.4.5 frozen-lock implementation](https://github.com/oven-sh/bun/blob/bun-v1.4.5/src/install/PackageManager/install_with_manager.rs#L2196-L2205); [npm ci](https://docs.npmjs.com/cli/v12/commands/npm-ci) applies only to an incumbent npm workflow.
- [Biome 2.6.10 schema](https://biomejs.dev/schemas/2.6.10/schema.json), [lint domains](https://biomejs.dev/linter/domains/), [CLI](https://biomejs.dev/reference/cli/), and [tagged diagnostic flags](https://github.com/biomejs/biome/blob/%40biomejs/biome%402.6.10/crates/biome_cli/src/cli_options.rs): Vue SFC opt-in, type-aware rules and read-only lint.
- [Vite 8.4.1 declarations](https://unpkg.com/vite@8.4.1/dist/node/index.d.ts), [server/proxy/security](https://vite.dev/config/server-options), [build/source maps](https://vite.dev/config/build-options), [Rolldown code splitting](https://rolldown.rs/reference/OutputOptions.codeSplitting).
- [web-vitals 6.2.3 exports](https://unpkg.com/web-vitals@6.2.3/dist/modules/index.d.ts), [web-vitals project](https://github.com/GoogleChrome/web-vitals).
- [HTTP encoding negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept-Encoding), [image loading/size contracts](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img).
