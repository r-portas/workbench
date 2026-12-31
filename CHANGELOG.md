# Changelog

> All notable changes are documented in this file

## 2026-12-31

- `content/guides`: Add a Cloudflare Access guide, and update the other guides after building a
  Cloudflare app ([#49](https://github.com/r-portas/workbench/pull/49))

## 2026-12-24

- `content/guides`: Compile to a single executable with Bun AOT in the Docker hosting guide

## 2026-11-09

- `dotfiles`: Track shell aliases, starting with an ssh→ghostty wrapper

## 2026-10-31

- `repo`: Use the `cn` package directly in `templates/tss` and all apps, dropping `lib/utils.ts`
  ([#40](https://github.com/r-portas/workbench/pull/40))
- `apps/docs`: Show the changelog on the website
  ([#39](https://github.com/r-portas/workbench/pull/39))

## 2026-10-24

- `dotfiles`: Replace VS Code config with Zed, and link all dotfiles into `$HOME`
  ([#37](https://github.com/r-portas/workbench/pull/37),
  [#38](https://github.com/r-portas/workbench/pull/38))

## 2026-10-23

- `dotfiles`: Add basic dotfiles and a macOS setup script
  ([#35](https://github.com/r-portas/workbench/pull/35))
- `templates/tss`: Replace `tsc --noEmit` with `bun check`
  ([#29](https://github.com/r-portas/workbench/pull/29))

## 2026-10-11

- `apps/news`: Add drizzle-orm releases, including prereleases
  ([#33](https://github.com/r-portas/workbench/pull/33))

## 2026-10-10

- `apps/news`: Add the news app, a personal news feed reader
  ([#26](https://github.com/r-portas/workbench/pull/26))
- `apps/docs`: Move the website here from `web`
  ([#30](https://github.com/r-portas/workbench/pull/30))

## 2026-10-03

- `apps/recipes`: Use shadcn components instead of custom markup
  ([#25](https://github.com/r-portas/workbench/pull/25))

## 2026-09-25

- `apps/recipes`: Warm theme, categorised recipe cards, and a cook-friendly recipe page
  ([#22](https://github.com/r-portas/workbench/pull/22))

## 2026-09-18

- `ci`: Skip unaffected jobs and Vercel deploys
  ([#17](https://github.com/r-portas/workbench/pull/17))
- `ci`: Consolidate build jobs into one matrix job
  ([#19](https://github.com/r-portas/workbench/pull/19))

## 2026-09-12

- `apps`: Add the `apps/` directory and scaffold the recipes app
  ([#13](https://github.com/r-portas/workbench/pull/13))
- `apps/recipes`: Add recipes list/detail pages backed by JSON content files
  ([#14](https://github.com/r-portas/workbench/pull/14))

## 2026-09-11

- `repo`: Configure Bun workspaces ([#11](https://github.com/r-portas/workbench/pull/11))

## 2026-08-29

- `content`: Consolidate notes into a single `content/` folder
  ([#10](https://github.com/r-portas/workbench/pull/10))

## 2026-08-25

- `content/cheatsheets`: Add cheatsheets collection
  ([#9](https://github.com/r-portas/workbench/pull/9))

## 2026-08-18

- `apps/docs`: Add the website ([#3](https://github.com/r-portas/workbench/pull/3))

## 2026-08-17

- `content`: Add guides and conventions ([#1](https://github.com/r-portas/workbench/pull/1))
- `templates/tss`: Add the TanStack Start template
  ([#1](https://github.com/r-portas/workbench/pull/1))
