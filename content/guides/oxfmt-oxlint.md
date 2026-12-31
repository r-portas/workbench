# Setting up oxfmt and oxlint

Rust-based formatter and linter for JS/TS projects, drop-in replacements for Prettier and ESLint
with near-instant runtimes.

## Prerequisites

- Bun (or npm/pnpm) project

## Steps

1. Install

   ```sh
   bun add -d oxfmt oxlint
   ```

2. Configure oxfmt
   - Config file lives at the project root

   ```jsonc
   // .oxfmtrc.jsonc
   {
     "$schema": "./node_modules/oxfmt/configuration_schema.json",
     "ignorePatterns": ["*.gen.ts"],
     "proseWrap": "always",
     "sortImports": true,
     "sortTailwindcss": {
       "stylesheet": "./src/styles.css",
       "functions": ["cn"],
     },
   }
   ```

   - `ignorePatterns` — skip generated files (e.g. TanStack Router's `routeTree.gen.ts`)
   - `sortTailwindcss` is only relevant if the project uses Tailwind — point `stylesheet` at the
     global CSS file and list any class-merging helper functions (e.g. `cn`) in `functions` so
     classes inside them get sorted too

3. Configure oxlint
   - Config file lives at the project root

   ```jsonc
   // .oxlintrc.jsonc
   {
     "$schema": "./node_modules/oxlint/configuration_schema.json",
     "plugins": ["eslint", "typescript", "oxc", "jsdoc", "react", "react-perf", "unicorn"],
     "categories": {
       "correctness": "error",
       "suspicious": "error",
     },
     "rules": {
       // Not needed for React 17+
       "react/react-in-jsx-scope": "off",
     },
     "settings": {
       "jsdoc": {
         // Allow TSDoc's `@remarks`
         "tagNamePreference": { "remarks": "remarks" },
       },
     },
   }
   ```

   - `plugins` must be listed explicitly — only `eslint`, `typescript` and `oxc` are on by default
   - Drop `react` and `react-perf` for non-React projects
   - Add rule overrides under `rules`, with a one-line comment explaining any non-obvious one

4. Add scripts to `package.json`

   ```jsonc
   {
     "scripts": {
       "fmt": "oxfmt .",
       "fmt:check": "oxfmt --check .",
       "build": "bun --bun vite build && bun check && oxlint .",
     },
   }
   ```

   - Run `oxlint` as part of `build` (or CI) rather than a separate script, so a lint failure blocks
     the build the same way a type error would
   - On Cloudflare Workers, replace `bun --bun vite build` with `cf build`, see the
     [Cloudflare Workers guide](/guides/cloudflare-hosting)

5. Wire into Zed
   - Install the `oxc` extension and route formatting through the `oxfmt` language server

   ```jsonc
   // .zed/settings.json
   {
     "lsp": {
       "oxfmt": {
         "initialization_options": { "settings": { "fmt.configPath": null, "run": "onSave" } },
       },
     },
     "languages": {
       "TypeScript": {
         "format_on_save": "on",
         "prettier": { "allowed": false },
         "formatter": [{ "language_server": { "name": "oxfmt" } }],
       },
     },
   }
   ```

   - Repeat the `languages` entry for each language to format (TSX, JavaScript, CSS, JSON, Markdown,
     YAML). See `templates/tss/.zed/settings.json` for the full config

## Verification

- [ ] `bun fmt:check` exits 0 on a freshly formatted repo
- [ ] `bun run build` fails when a `correctness`-category lint error is introduced
- [ ] Saving a file in Zed auto-formats it via the oxc extension

## Gotchas

- The `jsdoc` plugin rejects TSDoc's `@remarks` tag as invalid, unless `tagNamePreference` lists it
- oxlint plugins are opt-in — forgetting to list `react` in `plugins` silently disables all React
  rules instead of erroring
- `sortTailwindcss.stylesheet` must point to a real CSS file with `@import "tailwindcss"` (or
  equivalent) in it, or class sorting silently no-ops

## References

- [oxfmt docs](https://oxc.rs/docs/guide/usage/formatter.html)
- [oxlint docs](https://oxc.rs/docs/guide/usage/linter.html)
- [oxc Zed extension](https://github.com/oxc-project/oxc-zed)
