# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

This repository builds [zigbee2mqtt.io](https://www.zigbee2mqtt.io) — the documentation site for the Zigbee2MQTT project. It is a [VuePress v2](https://v2.vuepress.vuejs.org/) static site with ~3,000 auto-generated device pages and a Vue/Quasar-based "Supported Devices" browser.

Note: The zigbee2mqtt application code lives in separate repos (`Koenkk/zigbee2mqtt`, `Koenkk/zigbee-herdsman-converters`). This repo only holds docs + generation scripts.

## Node Version

Use Node.js 18 for VuePress (per `.nvmrc` and `README.md`). Other versions are not officially supported locally. CI (`.github/workflows/build-deploy.yml`) runs on Node 20. Always prefer `nvm use` + `npm ci` over `npm install` to match the lockfile.

## Commands

```bash
# Install (deterministic)
npm ci

# Dev server — excludes device pages for speed (device pages = ~3k files)
npm run dev

# Dev server — with ALL device pages (slow)
npm run dev:devices

# Dev server — with one specific device included
npx cross-env INCLUDE_DEVICE=<device_filename_without_md> npm run dev
# Example: npx cross-env INCLUDE_DEVICE=TS011F_plug_1 npm run dev

# Dev server — custom port (default 8080)
npx cross-env DEV_PORT=15080 npm run dev

# Production build → ./dist
npm run build

# Regenerate ALL device pages + supported-devices index from zigbee-herdsman-converters
npm run docgen

# Run the test suite (also run by CI)
npm run test
```

The `test` script runs `docgen/tests/index.ts`, which executes four checks in parallel:
- `check-device-images` — every device has a corresponding image under `public/images/devices/`
- `check-device-image-size` — device images meet size constraints
- `check-links` — internal links in built HTML aren't broken. **Requires `npm run build` to have run first** (iterates `dist/`).
- `check-notes-commet.ts` — every device `.md` has exactly one `Notes BEGIN` and one `Notes END` marker

There is no single-test runner; edit `docgen/tests/index.ts` to isolate a check when debugging.

## High-Level Architecture

### Three parts, glued by VuePress

1. **VuePress site** (`docs/`, `vuepress.config.ts`, `navbar.ts`, `sidebar.ts`) — handwritten markdown under `docs/guide/`, `docs/advanced/`, `docs/getting_started/`, etc. Config is in the repo **root** (not under `docs/.vuepress/`) — `vuepress.config.ts` imports navbar/sidebar from the root.
2. **Docgen** (`docgen/`) — Node/TS scripts that consume `zigbee-herdsman-converters` (pinned in `package.json` `devDependencies`) and emit the ~3k device pages under `docs/devices/*.md` plus the generated `docs/supported-devices/README.md`.
3. **SupportedDevices Vue component** (`supported-devices-component/`) — a Quasar-based filterable device browser mounted on the `/supported-devices/` page. Registered globally in `vuepress.config.ts` via `registerComponentsPlugin`.

### Data flow: zigbee-herdsman-converters → docs

- `docgen/utils.ts` imports `definitions` from `zigbee-herdsman-converters` and expands white-label variants that have a `fingerprint` into standalone definitions (`allDefinitions`). White-labels **with** a fingerprint get their own device page; white-labels **without** are listed on the parent device's page.
- `docgen/index.ts` orchestrates:
  1. `removeObsoleteDevices` — deletes any `docs/devices/*.md` without a matching current definition.
  2. `generate_device.ts` — writes one page per definition (throttled to 20 concurrent via `throat`).
  3. `generate_supportedDevices.ts` — writes `docs/supported-devices/README.md`, which embeds a JSON dump of all definitions into `window.ZIGBEE2MQTT_SUPPORTED_DEVICES` and renders `<SupportedDevices />`.
- Page body comes from generators in `docgen/device_page_exposes.ts`, `device_page_options.ts`, and `device_page_notes.ts`.

### The "Notes" contract (critical)

Each generated device page contains a block:

```
<!-- Notes BEGIN: You can edit here. Add "## Notes" headline if not already present. -->
...user-editable content...
<!-- Notes END: Do not edit below this line -->
```

`generate_device.ts` **preserves** whatever is between those markers when regenerating. Everything outside that block is overwritten on every `npm run docgen` run. When editing device pages:
- Only edit inside the Notes block.
- Never duplicate or remove the BEGIN/END markers (the `check-notes-commet.ts` test enforces exactly one of each).
- The `addedAt:` frontmatter is also preserved across regenerations via `getAddedAt()`.

Vendor-specific notes that apply broadly (e.g. AwoX warning, Philips Hue pairing instructions, Sengled end-device note) are generated automatically from `docgen/device_page_notes.ts` and appended **after** the user Notes block.

### Base URL / develop-branch handling

`getBase.ts` exports `isDevelop = !!process.env.DEVELOP_BRANCH` and a `getBase()` that returns `/` normally or `/develop/` when building the develop branch preview. This threads into `vuepress.config.ts` (title suffix, noindex meta) and into image URLs in `docgen/constants.ts`. If you see unexplained path prefixes in generated output, `DEVELOP_BRANCH` is the likely cause.

### Missing images workflow

`docgen/missing_device_images.ts` handles onboarding device images (not run by `docgen`):

```bash
npm run download-missing-device-images   # google-image-search candidates into docgen/missing-device-images/
npm run prepare-missing-device-images    # square + PNG-convert them
npm run move-missing-device-images       # copy final images into public/images/devices/ (512 or 150 sq)
```

The intermediate folder `docgen/missing-device-images/` is gitignored.

### Navigation

- `navbar.ts` builds top nav; uses `getFiles(dir)` to auto-list `.md` files in `docs/advanced/zigbee`, `docs/advanced/support-new-devices`, etc.
- `sidebar.ts` defines per-section sidebars (`/guide/`, `/advanced/zigbee/`, …). Adding a new page under a managed directory (e.g. `/guide/configuration/`) may require adding it explicitly to `sidebar.ts` — the configuration and usage sections list children manually, while `advanced/*` sections are auto-discovered.

## Key Conventions

- 2-space indent, LF, UTF-8, trailing-whitespace-trim (see `.editorconfig`). Markdown and Pug files keep trailing whitespace.
- TypeScript is run directly via `ts-node` (no compile step for docgen). There is no repo-root `tsconfig.json`; `docgen/tsconfig.json` only pulls in `docgen/types/` to stub `zigbee-herdsman-converters`.
- No linter / no formatter is wired into CI — only the docgen tests gate PRs.
- Device markdown filenames come from `normalizeModel()` (slashes/spaces/colons → `_`). Don't rename device files manually; update the model in `zigbee-herdsman-converters` instead.
- Do not hand-edit `docs/supported-devices/README.md` or any of `docs/devices/*.md` outside the Notes block — they will be overwritten.

## Deploy

`.github/workflows/build-deploy.yml`:
- Runs `npm run test` on every push/PR.
- Runs `npm run build` on `master` and `develop`.
- Deploys `dist/` to the `gh-pages` branch on `master` only (develop-branch deploy is currently commented out).
- A build stamp is written to `dist/build.txt`.
