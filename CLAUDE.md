# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
yarn dev          # Start dev server at http://localhost:3030
yarn build        # Build to dist/
yarn build:netlify  # Build to netlify/ (root) and netlify/currency/ (sub-path)
yarn preview      # Preview the production build locally
yarn format       # Prettier on all files
yarn format:check # Prettier check (read-only — used in CI and pre-commit)
yarn lint         # ESLint check on src/ (no auto-fix — fails on any error)
yarn lint:fix     # ESLint with auto-fix on src/
```

```bash
yarn test         # Vitest in watch mode
yarn test:run     # Vitest single run
yarn coverage     # Vitest with v8 coverage report
yarn test:e2e     # Playwright e2e against the production build (vite preview, port 3031)
```

## Architecture

A single-page React 19 + TypeScript app (Vite 8) that converts amounts between currencies using live exchange rates from a private API endpoint.

**Data flow:**

1. On mount, `Converter` dispatches `fetchUserData` (ipdata.co lookup to detect user's home currency) and `fetchCurrencies` (exchange rates from `api.craigmcn.com`, then country data from `restcountries.com`).
2. State is managed by `converterReducer` in `src/hooks/reducers.ts` via React `useReducer` and exposed through `ConverterContext` (`src/hooks/context.ts`).
3. `ConverterForm` handles input (amount, from-currency, to-currency) via `SelectField` and `TextField`. The `SwitchButton` swaps the two currencies.
4. `ConverterResult` renders the converted amount once all three fields are filled.

**Key source locations:**

- `src/hooks/reducers.ts` — `converterReducer` + `defaultState`; all state shape is here.
- `src/hooks/context.ts` — `ConverterContext`; wraps state + dispatch.
- `src/utils/index.ts` — `fetchUserData` and `fetchCurrencies`; all external API calls.
- `src/types.ts` — shared TypeScript interfaces (`IConversionState`, `ICurrency`, `IConverterAction`, etc.).
- `src/components/` — presentational components.
- `src/fields/` — `SelectField` (react-select wrapper) and `TextField`.
- `src/containers/Converter.tsx` — orchestrates reducer, context, and data fetching.

**Environment variable:** `VITE_IPDATA_CO` must be set (API key for ipdata.co). In development, put it in `.env`. In CI/Netlify, set it as a secret named `VITE_IPDATA_CO`. `src/utils/index.ts` reads it via `import.meta.env.VITE_IPDATA_CO`.

**Font Awesome:** Duotone Light icons (`@fortawesome/duotone-light-svg-icons`). The kit requires `FONTAWESOME_NPM_AUTH_TOKEN` set in the environment (registry auth in `.yarnrc.yml` under the `fortawesome` scope).

**Styling:** AlbertCSS served via CDN in `index.html`. Component-level styles in `src/styles/` as plain CSS (`.css`).

**Netlify build:** `build:netlify` runs two sequential Vite builds: one to `netlify/` (serves at the domain root) and one to `netlify/currency/` (serves at the `/currency/` sub-path). Both use `base: './'` for relative asset paths so they work at either location.

## ESLint + Prettier

Formatting is handled by Prettier (`.prettierrc` is `{}` — all defaults). Run `yarn format` to apply or `yarn format:check` to verify.

ESLint (`eslint.config.mjs`, ESLint 9 flat config, no `.eslintrc`) handles code quality only. Run `yarn lint` (read-only, fails on any error) or `yarn lint:fix`.

Rules in force:

- `no-console` — warn
- `react/function-component-definition` — named components must be function declarations, not arrow functions
- `react/jsx-no-bind` — no inline arrow functions as JSX props
- `react/jsx-pascal-case` — component names must be PascalCase
- `@typescript-eslint/member-ordering` — consistent member ordering
- `@typescript-eslint/naming-convention` — interfaces must be prefixed with `I` (e.g. `IConversionState`)
- `@typescript-eslint/no-unused-vars` — error, with `ignoreRestSiblings: true`

## Key decisions

- **Security headers in `netlify.toml` (Netlify only)** — CSP `style-src` needs `'unsafe-inline'` because react-select injects emotion `<style>` tags at runtime (static headers can't carry a nonce); `connect-src` allows `https://api.ipdata.co` for the browser-side home-currency lookup. `index.html`'s inline redirect script is allowed by SHA-256 hash — editing it means updating the hash; `src/securityHeaders.test.ts` fails until you do.
- **Vite `base: './'`** — both the local `dist/` build and the two Netlify builds use relative asset paths, so the same build config works when the app is served from the domain root or the `/currency/` sub-path.
- **`REACT_APP_IPDATA_CO` → `VITE_IPDATA_CO`** — Vite only exposes env vars prefixed with `VITE_`; the key was renamed in `.env` and in `src/utils/index.ts` (now uses `import.meta.env.VITE_IPDATA_CO`). Update the Netlify environment variable to match.
- **Sass removed** — the two `.scss` files had no Sass features beyond nesting and a single `rgba(hex, alpha)` interpolation. BEM nesting was expanded to flat selectors; `#{rgba(#005b99, 0.1)}` became `rgba(0, 91, 153, 0.1)`. No CSS nesting used — kept genuinely plain.
- **`jsx: "react-jsx"`** in tsconfig — uses the modern JSX transform; existing `import React from 'react'` imports in components are harmless and were left in place.
- **ESLint flat config API quirks** — `typescriptEslint.configs['flat/eslint-recommended']` is a plain object (not an array); `typescriptEslint.configs['flat/recommended']` is an array (spread with `...`). For react-hooks (v7), use `reactHooks.configs.flat.recommended` — the top-level `'recommended'`/`'recommended-latest'` keys are the legacy string-array format and fail in flat config.
- **Prettier over `@stylistic`** — removed `@stylistic/eslint-plugin` in favour of Prettier + `eslint-config-prettier`. All formatting rules stripped from ESLint; `ecmaVersion: 5` and `sourceType: 'script'` bugs in the old config were fixed, which surfaced 12 real `comma-dangle` errors (auto-fixed).
- **Configs are `vite.config.mts` / `vitest.config.mts`; no `"type": "module"`** — Vite's native config loader (planned default) warns on ESM `.ts` configs in a CommonJS package. Don't fix that with `"type": "module"`: it switches the production build to Node-style CJS interop, so `import IPData from "ipdata"` (CJS, `exports.default`) yields the exports object and `new IPData()` throws (shipped in #88; `yarn dev` and the mocked unit tests don't show it). `tsconfig.node.json` sets `allowImportingTsExtensions` for the `./vite.config.mts` import.
- **`.yarnrc.yml` — no `enableScripts` or `approvedGitRepositories`** — Yarn 4.14.1 auto-injects these during upgrade for backward compatibility, but no package in this tree uses lifecycle scripts and there are no git-sourced deps. Both were removed; the Yarn 4 secure default (scripts disabled) is preferable.
- **`tar` forced to 8 in `resolutions`** — Dependabot #284–#291 are fixed only in tar 8, but node-gyp 13.1.0 (reached via vite → optional fsevents, macOS-only) requests `tar@^7.5.7`, so `"tar@^7.5.7": "^8.0.0"` forces it (#95). It's safe because node-gyp never runs here (scripts disabled) and tar 8 still exports CJS `extract`. Drop it once a node-gyp release requests `tar@^8`.

## Modernization tasks — COMPLETE

PR #53 merged (2026-04-29). Branch `vite-migration` — all tasks done:

- [x] Migrate Webpack + Babel → Vite 8; bump Node to 24
- [x] Replace Sass with plain CSS; remove `sass` devDependency
- [x] Clean up ESLint — deleted `.eslintrc`; rewrote `eslint.config.mjs` natively; removed `@eslint/compat` and `@eslint/eslintrc`
- [x] Add Prettier; streamline ESLint to quality rules only; remove `@stylistic/eslint-plugin`
- [x] **Vitest + Testing Library + tests** — 39 tests covering `converterReducer` (all 15 action types), `fetchCurrencies`/`fetchUserData` (mocked fetch/ipdata), `TextField`, `SelectField`. `vitest.config.ts` uses `mergeConfig` pattern; setup in `tests/setup.ts`; globals type augmentation in `src/types/vitest.d.ts`.
- [x] **`test.yml` CI workflow** — lint → build → coverage on PRs and weekly on main. Needs `VITE_IPDATA_CO` and `FONTAWESOME_NPM_AUTH_TOKEN` set as secrets in GitHub repo settings.
- [x] **Update README** — usage, stack, development, testing, and deployment sections.
- [x] **`.github/CODEOWNERS`** — `* @craigmcn`.
- [x] **Branch protection** — require PR, 1 approval, require `test` status check, dismiss stale reviews, block force push + deletion. Owner bypass is implicit (personal repo, `enforce_admins: false`).
- [x] **Favicon** — no action needed. Favicons are served from the `craigmcnaughton` parent app at `www.craigmcn.com`; sub-path deploys inherit them correctly from the official domain.

## Tooling sync — COMPLETE

PR #54 merged (2026-05-08). Branch `chore/sync-tooling`:

- [x] Reset `.prettierrc` to `{}` (all Prettier defaults); run format pass — switches from single→double quotes, etc.
- [x] Add `format:check` script to `package.json`
- [x] Add Husky — `prepare: husky` in `package.json`; `.husky/pre-commit` runs `prettier --check . && yarn lint && yarn tsc -b && yarn test --run`
- [x] Bump Yarn 4.9.1 → 4.14.1
- [x] Add `src/vite-env.d.ts` (`/// <reference types="vite/client" />`) — fixes `import.meta.env` and CSS import type errors surfaced by the Yarn bump
- [x] Import `FormatOptionLabelMeta` from `"react-select"` root (not deep internal path) — required under `moduleResolution: "bundler"`

## Open TODOs

Tracked as issues in the [currency GitHub Project](https://github.com/users/craigmcn/projects/4) (GitHub Actions bump, axe tooling, Playwright E2E).

## Follow-up items — COMPLETE

PR #55 merged (2026-05-08). Branch `fix/follow-ups`:

- [x] `onKeyPress` → `onKeyDown` in `src/fields/TextField.tsx`, `TextField.test.tsx`, and `ConverterForm.tsx`
- [x] `ConverterForm` integration test — duplicate-currency error path in `src/components/ConverterForm.test.tsx`; uses a real `useReducer` wrapper to exercise the full `handleCurrencyToChange` → `setErrors` → context update path
- [x] `SelectField` `handleChange` interaction test — click to open menu, click option, assert callback; note react-select passes `(value, actionMeta)` so assertion uses `expect.objectContaining({ action: "select-option" })`

## Test suite notes

- **Playwright e2e runs against the production build** (`yarn build && yarn preview` on port 3031, never reusing a server), not `yarn dev` — dev-mode CJS interop differs from the bundle, which is how #88 shipped a build-only crash. `vite.config.mts` makes `vite preview` send `netlify.toml`'s headers (parsed at config load; dev gets none, since HMR's inline scripts would break), and an auto fixture in `e2e/converter.spec.ts` fails any test that logs an uncaught page error or a CSP violation — so a CSP change that blocks the app fails CI. `vite preview` doesn't serve `/api/exchange-rates/latest`, so the `page.route` mocks are still required.
- **IPData mock** must use `function()` not an arrow function — arrow functions cannot be used as constructors with `new`.
- **react-select** without `classNamePrefix` uses CSS-in-JS (no `.react-select__control` class). Use `screen.getByRole('combobox')` to find the select input.
- **"no country list" branch** in `fetchCurrencies` is unreachable — EUR is always present as the reduce accumulator seed; no test needed for it.
- **`ConverterForm` test wrapper** uses a real `useReducer(converterReducer, state)` + `ConverterContext.Provider` — do not mock `dispatch`; the reducer itself is what needs exercising. Set `loading: false` in the initial state so the form renders (not `<Loader />`).
- **react-select `onChange` passes two args**: `(value, actionMeta)` — assertions must account for the second argument. Use `expect.objectContaining({ action: "select-option" })` rather than asserting exact equality on the full call.
