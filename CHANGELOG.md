# CHANGELOG

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) rules.

## Unreleased

### Added

- Added `publish:package` to build the library explicitly before publishing when lifecycle scripts are disabled.
- Added a merge-triggered cleanup workflow for the ten Renovate PRs superseded by [#103](https://github.com/open-resource-discovery/ui-components/pull/103).

### Changed

- Set the minimum supported Node version to `22.23.5` and use it for library builds and npm releases. Storybook builds, deployment, and previews use the latest Node 26 patch; CI tests the library on Node 22, 24, and 26.
- Updated `react-resizable-panels` to `4.27.0`, development React and React DOM to `19.3.1`, and their TypeScript types. React 18/19 peer support is preserved.
- Updated Storybook to `10.6.10`, Vite to `8.4.1`, `@vitejs/plugin-react` to `6.3.1`, Vitest and its coverage plugin to `5.1.2`, ESLint to `10.16.0`, jsdom to `31.0.1`, and Prettier to `3.10.1`. Updated the shared GitHub release-action pin and consolidated the dependency lockfile ([#103](https://github.com/open-resource-discovery/ui-components/pull/103)).

### Fixed

- Corrected `test:ci` and `test:watch` to use Vitest instead of stale Jest commands, and added the matching coverage plugin.
- Fixed Storybook CI, preview, and deployment failures caused by selecting a prerelease Node version.

### Security

- Hardened dependency installs by disabling lifecycle scripts, enforcing strict peer resolution, and adding a two-day package-age gate. Repository development now requires npm `11.20` or newer.
- Hardened GitHub Actions with immutable Action pins, scoped job permissions, and CODEOWNERS coverage for CI, Storybook, and installation policy.
- Restricted releases to `main` and added npm provenance to package publishing. PR previews are limited to same-repository pull requests; the privileged fork-preview worker was removed.
- Updated vulnerable transitive dependencies, including `cross-spawn` and `ws` ([#100](https://github.com/open-resource-discovery/ui-components/pull/100)).

## [[0.3.1](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.3.1)] - 2026-10-23

### Fixed

- `MarkdownText` was sometimes cutting a line in the middle. To fix it, `-webkit-line-clapm` is used

## [[0.3.0](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.3.0)] - 2026-10-02

### Added

- **Metadata UI** component batch for the Equilibrium/Explorer use cases: `Breadcrumbs`, `CopyButton`, `EmptyState`, `StatusBadge`, `MetricCard`, `EntityCard`, and `EntityGrid`. APIs are neutral and framework-agnostic (no router/app/domain dependencies); link-like components accept a caller-supplied `LinkRender` render-prop (`src/utils/link.tsx`). Each ships a Storybook story (grouped under "Metadata UI") and a Vitest render/interaction test.
- Icon buttons: extracted a lean `IconButton` primitive (two swappable icons + `onClick`, no state) that `CopyButton` now composes, and added `LinkButton` (chain icon — navigates via `LinkRender`/`href`) and `ExternalLinkButton` (square-with-arrow icon — opens in a new tab). All share the `buttonVariants` surface.
- `StatusBadge`: soft tonal `--ord-statusbadge-*` tokens derived from the semantic tokens (dark mode tracks automatically), wired via `@theme inline` bridges.

### Changed

- `CodeEditor`: `@monaco-editor/react` is now loaded lazily via a runtime `import()` instead of a static import. Consumers that never render `CodeEditor` no longer need the peer installed; a "Loading editor…" / "Editor unavailable" placeholder is shown while the module resolves or if it cannot be found.
- `CodeEditor`: themes are defined via a `beforeMount` handler so the editor's initial render uses the correct ORD theme without a flash of the VS Code default.
- Build: switched minifier to Terser to preserve `webpackIgnore`/`@vite-ignore` magic comments on the lazy Monaco `import()` through the published bundle. The `"use client"` RSC directive is injected as a Terser `preamble` so it survives minification and lands before any hoisted imports.
- Build: added `resolve.conditions` and `resolve.mainFields` overrides to select isomorphic (non-browser) builds for dependencies, preventing `document.createElement` calls at module scope under SSR/prerender (notably `decode-named-character-reference` via `react-markdown`).

### Fixed

- `CodeBlock`: `HighlightOptions` is now a type-only import, removing a spurious runtime reference.

## [[0.2.0](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.2.0)] - 2026-09-14

### Added

- Added a `.ord-ui`-scoped reset, private `ordu:` component utilities, namespaced Tailwind implementation variables and animations, and a build-time CSS-isolation guard.
- Added host-isolation Storybook coverage and regression tests for `ThemeRoot` behavior and cross-namespace `className` merging.

### Changed

- **Breaking:** Version 0.2.0 moves ORD's reset and complete component styling into the package. Existing consumers should remove copied ORD resets, dependency layer stripping, and dependency selector rewriting, while keeping isolation needed for their own embeddable CSS.
- Tailwind consumers that override component defaults must emit their own utilities unlayered after the package stylesheet and map semantic utilities to the public `--ord-*` tokens with `@theme inline`.
- A later `.ord-ui` token override now applies consistently in both light and dark modes. Consumers that need mode-specific values can add a later `.ord-ui.dark` rule.

### Fixed

- Prevented component styles from leaking into host pages and protected component defaults from ordinary host element rules and generic utility-class collisions.
- Restored Tooltip fade animations with package-owned keyframes and preserved private defaults when a consumer repeats an identical utility class.

## [[0.1.6](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.1.6)] - 2026-07-15

### Fixed

- `CollapsibleSection`: chevron SVG now correctly rotates 90° when the section is open (`group-data-[panel-open]:rotate-90` was referencing the wrong element).
- `CollapsibleSection`: bottom border is no longer visible when the section is open.

### Added

- `HttpLogEntry`: new `extraBadges?: ReactNode` prop — renders additional badges (e.g. `SSE`, `WS`) in the trigger row between the method badge and the status code badge.
- `HttpLogEntry`: new `responseBodyContent?: ReactNode` prop — when provided, replaces the default `<CodeBlock>` response body rendering with arbitrary React content, enabling custom layouts such as per-event collapsible lists for SSE streams.

- `CodeBlock`: built-in highlight.js default highlighter now covers ten languages — `json`, `xml`/`html`, `yaml`/`yml`, `bash`/`sh`, `typescript`/`ts`, `javascript`/`js`, `css`, `markdown`/`md`, `sql`, `python`/`py`. Previously only `json` was registered, so all other languages fell back to unstyled plain text.
- `--ord-hljs-*` design tokens (`keyword`, `string`, `number`, `attr`, `function`, `literal`, `tag`, `comment`, `punctuation`) added to `tokens.css` with VSCode-style light and dark values, and corresponding `.ord-ui .hljs-*` class rules added to `base.css`. Consumer apps (`a2a-editor`, `mcp-server-card-ui`) that previously defined their own `--hljs-*` tokens and class rules can remove those duplicates.

### Changed

- `CodeBlock` Storybook stories updated: `YAML`, `SQL`, and `Python` stories added to cover the newly registered languages; Shiki loader extended with the same language set.
- `autoScroll` property of the `ScrollArea` is set to `false` by default

## [[0.1.5](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.1.5)] - 2026-07-07

### Fixed

- `CodeEditor`: Monaco's global theme now reads the active `.ord-ui` theme from the DOM at apply-time, so mounting a new editor (e.g. `HttpLogEntry`'s edit panel) no longer flips every editor on the page to light in dark mode.

## [[0.1.4](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.1.4)] - 2026-07-07

### Added

- `HttpLogEntry`: new `onEdit` prop and inline edit panel with Monaco-based headers/body editors and a Send button, so users can tweak a request before re-sending.
- `CodeEditor`: new `height` prop to size the editor explicitly (in addition to `minHeight`).

### Changed

- `HttpLogEntry`: "Copy as cURL" button now flashes a green checkmark and "Copied" label for 2s after being clicked.
- Storybook `Compositions/MCP Playground` now wires `onResend`, `onCopy`, `onEdit`, and `requestHeaders` on its `HttpLogEntry` instances so the action buttons are visible in the composition.
- Dependency updates

## [[0.1.3](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.1.3)] - 2026-06-24

### Fixed

- In `Card.Header` and `CollapsibleSection` badges row collapses in two or more lines instead of be hidden in narrow screens
- `--ord-accent-foreground` color in both dark and light themes is changed to be readable on `--ord-primary` background
- `usePortalContainer` now falls back to `document.querySelector(".ord-ui")` when no `PortalContainerContext` provider is present, so portal components (`Select`, `SimpleSelect`, `Sheet`, `Dialog`, `Combobox`, `Tooltip`) work correctly when the library is embedded inside a host app that has its own `ThemeRoot`-equivalent (e.g. `a2a-editor`, `mcp-server-card-ui`) without requiring any additional context wiring.

## [[0.1.2](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.1.2)] - 2026-03-22

### Fixed

- Switch Tailwind import back to `@import "tailwindcss"` and add `utilities` to the explicit `@layer` order declaration (`theme, base, components, utilities`) so the full Tailwind layer stack is correctly registered in Storybook.

## [[0.1.1](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.1.1)] - 2026-03-18

Initial open-source release of `@open-resource-discovery/ui-components`.

### Changed

- Replace `bg-card` with `bg-card-bg` across `CollapsibleSection`, `ConnectionCard`, `HttpLogEntry`, `InfoCard`, and `SectionCard` so background color correctly resolves from the `--ord-card-bg` token rather than the raw `--ord-card` color value.
- Switch Tailwind import from `@import "tailwindcss"` to explicit `@import "tailwindcss/theme.css" layer(theme)` + `@import "tailwindcss/utilities.css" layer(utilities)`, removing the preflight reset so the library can be embedded in host pages (e.g. metadata-renderer) without requiring the `@tailwindcss/vite` plugin.
- Add `--ord-code-bg` and `--ord-code-fg` tokens (derived from muted) and wire them as `--color-code` / `--color-code-foreground` Tailwind colors.
- Update `CodeBlock` to use `bg-code` and `text-code-foreground` classes instead of `bg-muted` / `text-muted-foreground`.
- Add `<code>` element styling inside `.ord-ui` using the new code tokens.
- Improve `CollapsibleSection`, `InfoCard`, and `SectionCard` appearance (spacing, borders, typography).
- Fix issue with broken styles in the storybook and a2a-editor heading

### Added

- React component library built on Base UI (`@base-ui/react`) and Tailwind v4, distributed via `@open-resource-discovery/ui-components`.
- `ThemeRoot` wrapper that scopes `.ord-ui`, exposes design tokens, and switches light / dark / system mode via `useTheme`.
- Component set:
  - **Forms & input** — Button, Input, Textarea, PasswordInput, Checkbox, Switch, Combobox / SimpleCombobox, Select / SimpleSelect, Field, RadioGroup
  - **Layout** — Card / SimpleCard, Tabs, Separator, ScrollArea, SplitPane, CollapsibleSection, SectionCard, Sheet, Dialog
  - **Feedback & display** — Badge, Tooltip, Avatar, Progress, Spinner
  - **Code & content** — CodeBlock (Shiki-powered), CodeEditor (Monaco-powered), MarkdownText, HttpLogEntry
  - **Chat** — ChatMessage, ChatInput, TypingIndicator
  - **Composite** — ConnectionCard, InfoCard
- Semantic CSS-variable theme on `.ord-ui` covering surface, brand, state, and border tokens with `.ord-ui.dark` overrides.
- Storybook docs site published to GitHub Pages with PR preview workflow.
- CI workflow with typecheck, lint, unit tests (vitest), and Storybook build.
- Apache-2.0 license and REUSE compliance.


## [unreleased]

## [[0.3.2](https://github.com/open-resource-discovery/ui-components/releases/tag/v0.3.2)] - 2026-12-02
This release includes the changes below.

