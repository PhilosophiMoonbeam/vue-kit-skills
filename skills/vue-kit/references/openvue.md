# OpenVue: capability ownership and progressive discovery

Use for an existing OpenVue application or an explicitly selected rich-widget alternative. **Vuetify 4.3.x remains the default for new general-purpose UI.** Preserve an incumbent framework during a narrow fix; OpenVue is not a reason to add a second application-wide reset, token system, form owner or overlay manager.

## Release and evidence boundary

**OpenVue 1.2.0 is the current stable adoption target.** Start with the [1.2.0 Vite setup](openvue-setup.md#adopt-120-in-a-vite-app); evaluate the Nuxt module separately. The [1.2.0 tagged changelog](https://github.com/openvi-foundation/openvue/blob/1.2.0/CHANGELOG.md#120---2026-11-24) describes changes to multi-value selection, nested overlays, localized input and Chart. Read the relevant owner below before carrying forward a workaround or changing an app's state contract.

The current Vite profile uses **Vue 3.5.47 / OpenVue 1.2.0**. Keep the component, core, SVG icon, theme, optional Forms and official Nuxt module/resolver packages aligned where used. `openvue` brings exact `@openvue/core` and `@openvue/icons` dependencies; core alone does not bring the icons. Icon fonts, Chart/Quill runtime features, utility CSS and Forms are separate choices. The strict declaration graph still needs the Chart.js type prerequisite in [setup](openvue-setup.md). Packages are MIT licensed; no application license key, hosted account or commercial service is required. [Components manifest](https://registry.npmjs.org/openvue/1.2.0), [core manifest](https://registry.npmjs.org/@openvue/core/1.2.0), [icons manifest](https://registry.npmjs.org/@openvue/icons/1.2.0).

**Retained evidence:** the 122-document corpus and complete specimens target Vue 3.5.44 and OpenVue 1.0.0, a fork of PrimeVue 4.5.5, with matching 1.0.0 packages.

**Current evidence:** [Scoped verification](../assets/verification.json) records a passing strict typecheck and production build for a standalone OpenVue 1.2.0 Vite app on a Bun-only PATH. That check did not exercise browser or accessibility behavior, the Nuxt module, or optional features, and it did not rerun the historical 1.0.0 specimens or their checks.

The official Context7 library now resolves as **`/openvi-foundation/openvue`**. Its indexed Markdown comes from `apps/showcase/server/assets/llms/{pages,components}` in the upstream repository. Use Context7 for targeted discovery, then reconcile the locked release's exported declarations and runtime: repository `master` and generated documentation can lead the published package or contain stale examples. A snippet's presence is not compatibility or accessibility evidence.

Source roles: **showcase** supplies component/guide documentation and examples; **volt** supplies a separate source-owned, unstyled/Tailwind showcase; **announcement** is a static landing surface. Do not install the whole monorepo, copy its sample customers/assets, or treat showcase services as an application's backend. The upstream's blanket accessibility claim does not certify your composed screen.

## Read only the owner needed

| Responsibility | Owner | Material boundary |
| --- | --- | --- |
| Vite/Nuxt installation, exact dependencies, SSR styles, registration and migration setup | [Setup](openvue-setup.md) | Host owns bootstrap and request lifetime; a Nuxt module is not a SPA plugin |
| Styled/unstyled modes, token presets, PT, CSS layers, icons, RTL and theme changes | [Theming](openvue-theming.md) | One theme owner; document-root scope includes body portals |
| Inputs/selectors, native labels, optional Form/FormField/resolvers and file/editor boundaries | [Forms](openvue-forms.md) | One draft/validation/submit owner; formatting and invalid styling are not validation |
| DataTable/TreeTable, trees, lists, pagination, virtualization and optional Chart | [Data](openvue-data.md) | Stable identity and one data pipeline; UI state is not server data or authorization |
| Dialog/Drawer/Popover, confirmations, dynamic dialogs, toast and focus/busy utilities | [Overlays](openvue-overlays.md) | Distinguish plugin, rendered host and caller; cancellation must not perform the action |
| Buttons, menus, tabs, accordion, stepper and navigation composition | [Navigation](openvue-navigation.md) | Native links navigate; in-place selection is not router state or access control |
| Layout, media, feedback, progress, scroll/animation utilities and local terminal | [Components](openvue-components.md) | Preserve semantic content, measurable geometry and component-owned effects |

All eight references are directly indexed by the master skill. These links are conditional owners, not a reading checklist. For cross-feature ownership add [UI architecture](architecture-ui.md); for validation/submit policy add [forms](forms.md); for focus/keyboard obligations add [accessibility](accessibility.md). Keep Quasar in its [separate incumbent reference](alternative-ui.md).

## Architectural contracts

1. **One host and UI owner.** Standalone Vue installs the plugin once before mount; Nuxt uses its official module and generated styles. Do not put a second `createApp`, router, client-only stylesheet workaround or provider behind an integration wrapper.
2. **Use concrete component semantics.** Select is single-valued; MultiSelect is separate. Dialog models `visible`; tabs/accordion/stepper use their declared `value` composition. Carousel is data plus an item slot, not compound carousel imports. Similar names in another library do not establish compatibility.
3. **Separate data from presentation.** Keep application records, stable IDs and canonical server state outside transient table/overlay state. Put local sorting/filtering/paging in one pipeline. A lazy table delegates processing to the application; it does not fetch, cache or secure records for you.
4. **Give drafts one owner.** Plain `v-model`, the optional OpenVue form package, native/Vuetify validation or an existing form library are alternatives for one draft. Do not let two owners reset, validate or submit it. Service errors remain authoritative even when a client resolver accepts the input.
5. **Treat PT as a contract, not a bypass.** Use declared native/internal sections for attributes and compose generated handlers/ARIA rather than replacing them. A public prop typo is not repaired by spreading an arbitrary object; do not add casts to hide mismatched models or events.
6. **Keep lifecycle and security explicit.** A Toast is local UI, not success from a service; ConfirmDialog does not authorize deletion; Terminal does not execute shell commands. Stop listeners and cancel stale publication with their owner. Upload and rich-text controls do not sanitize or secure stored content.
7. **Preserve adaptive behavior.** Use real names/help/errors on the actual focus target. Test keyboard, focus restoration, long text, empty/error/pending states, touch width, live reduced motion and body-portaled theme scope. Avoid replacing business components merely to restyle or animate them.

## Authorized cutover, not compatibility aliases

Inventory dependencies, imports, component names, models, events, slots, styles, directives, services, auto-imports, Nuxt configuration and tests before a requested migration. The optional `@openvue/migrate` tool can produce a preview/reviewable diff; inspect its current published command contract rather than running an unbounded rewrite in an incumbent application. A codemod cannot establish semantic parity, keyboard behavior, server isolation or accepted values.

Migrate all callers in the selected slice, remove obsolete packages/configuration, and keep unrelated frameworks unchanged. Do not ship namespace aliases, re-exports, patched dependencies, mixed-major services or a second form/theme manager as a migration strategy. The owning references record exact-release discrepancies and supported alternatives; they are not instructions to restore retired integrations.

## Verification and primary sources

[OpenVue coverage](../assets/openvue-coverage.json) records the complete pinned official-document population, native routing hypotheses, final dispositions and release conflicts. [Scoped verification](../assets/verification.json) records only exercised consumers and exact compiler/runtime limits. Historical audits remain historical; source routing and successful bundles are not blanket runtime, accessibility, hydration or future-major certification.

Primary discovery: [official introduction](https://openvue.dev/introduction), [documentation index](https://openvue.dev/llms.txt), [source applications](https://github.com/openvi-foundation/openvue/tree/1.2.0/apps), [current theme manifest](https://registry.npmjs.org/@openvue/themes/1.2.0), [current Forms manifest](https://registry.npmjs.org/@openvue/forms/1.2.0), [official configuration](https://openvue.dev/configuration), [accessibility guide](https://openvue.dev/guides/accessibility). The pinned corpus and the individual owner guides link the exact 1.0.0 sources used for their specimens.
