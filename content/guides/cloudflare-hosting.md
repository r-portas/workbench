# Setting up Cloudflare Workers hosting

Deploy config for hosting a Bun + TanStack Start app on Cloudflare Workers, using Cloudflare's Vite
plugin and the `cf` CLI (Wrangler's replacement).

## Prerequisites

- Cloudflare account
- Bun project using TanStack Start + Vite
- Node.js 22.19 or later. `cf` and Vite run on Node, while Bun handles packages, scripts and tests

## Steps

1. Install

   ```sh
   bun add -D cf @cloudflare/vite-plugin
   ```

2. Add the Cloudflare plugin to `vite.config.ts`

   ```ts
   import { cloudflare } from "@cloudflare/vite-plugin";
   import { tanstackStart } from "@tanstack/react-start/plugin/vite";
   import react from "@vitejs/plugin-react";
   import { defineConfig } from "vite";

   export default defineConfig({
     plugins: [cloudflare(), tanstackStart(), react()],
   });
   ```

   - Remove any other deployment adapter, such as `nitro()`, and its import. It conflicts with the
     Cloudflare plugin

3. Add `cloudflare.config.ts` at the project root

   ```ts
   import { defineConfig } from "cf/config";

   export default defineConfig({
     worker: {
       name: "<project-name>",
       entrypoint: "@tanstack/react-start/server-entry",
       compatibilityDate: "<today, YYYY-MM-DD>",
       observability: { logs: { enabled: true, invocationLogs: true } },
     },
   });
   ```

   - `name` should match the Worker's name in the Cloudflare dashboard
   - `compatibilityDate` should be today's date. From `2026-08-04`, Node.js APIs are on by default,
     so `nodejs_compat` isn't needed

4. Update the scripts in `package.json`

   ```json
   {
     "scripts": {
       "dev": "cf dev",
       "build": "cf build && bun check && oxlint .",
       "deploy": "cf deploy",
       "deploy:preview": "cf previews deploy"
     }
   }
   ```

   - `cf dev` and `cf build` generate types in `.cloudflare/types`, so run type checks after
     `cf build`

5. Include the config and generated types in `tsconfig.json`

   ```json
   {
     "include": ["src", "vite.config.ts", "cloudflare.config.ts", ".cloudflare/types"]
   }
   ```

6. Add the build output to `.gitignore`

   ```
   .cloudflare/
   ```

7. Cache static assets with `public/_headers`
   - Vite puts a hash in these file names, so browsers can keep them forever

   ```
   /assets/*
     Cache-Control: public, max-age=31536000, immutable
   ```

8. Deploy
   - Commit and push the changes in Git
   - Create the project via the Cloudflare dashboard, importing the git repo
   - Under Settings > Build, replace the default Wrangler commands

   | Setting         | Command                  |
   | --------------- | ------------------------ |
   | Deploy command  | `bun run deploy`         |
   | Preview command | `bun run deploy:preview` |

   Cloudflare then deploys every push to the production branch, and builds a preview for each pull
   request if preview builds are enabled.

9. If the app is private, put a login in front of it with the
   [Cloudflare Access guide](/guides/cloudflare-access)

## Optional: bindings and cron

Add databases, buckets and schedules to `worker` in `cloudflare.config.ts`. Point `entrypoint` at a
custom server file if you need a cron handler.

```ts
import { bindings, defineConfig, triggers } from "cf/config";

export default defineConfig({
  worker: {
    // ...
    entrypoint: "./src/server.ts",
    env: {
      DB: bindings.d1({ name: "<database-name>" }),
      BUCKET: bindings.r2({ name: "<bucket-name>" }),
    },
    triggers: [triggers.scheduled({ schedule: "*/15 * * * *" })],
  },
});
```

```ts
// src/server.ts
import handler from "@tanstack/react-start/server-entry";
import { env } from "cloudflare:workers";

export default {
  fetch: handler.fetch,
  async scheduled() {
    await env.DB.prepare("select 1").first();
  },
};
```

- Read bindings with `env` from `cloudflare:workers`, in server code only. They work in `bun dev`
  too, using local data
- Create databases and buckets before the first deploy. `cf deploy` can create a missing one from
  its `name`, but it can't choose where a bucket is stored. To use an existing database, pass its
  `id` instead of `name`
- For D1 with Drizzle, see the [Drizzle guide](/guides/drizzle#cloudflare-d1)
- To test the cron handler, start the dev server and open
  `/cdn-cgi/local/scheduled?cron=*/15+*+*+*+*`

## Optional: Workers Cache

For a public site, let Cloudflare answer GET and HEAD requests from its cache before invoking the
Worker:

```ts
worker: {
  // ...
  cache: { enabled: true },
},
```

- Leave it off for private apps, because it can cache pages meant for one person
- Responses are cached per their `Cache-Control` header. A 200 with none can still be cached, so set
  `Cache-Control` explicitly on dynamic SSR pages, and use `private` for anything specific to a user

## Optional: separate data for previews

Previews use the same bindings as the live app unless you choose others, so a pull request could
change real data. Pass a function to `defineConfig` to pick by environment:

```ts
import { loadEnvFile } from "node:process";

import { bindings, defineConfig } from "cf/config";
import { z } from "zod";

// `cf` doesn't load .env before reading this file
loadEnvFile();

const env = z
  .object({ PRODUCTION_DATABASE_ID: z.uuid(), PREVIEW_DATABASE_ID: z.uuid() })
  .parse(process.env);

export default defineConfig(({ isPreview }) => ({
  worker: {
    // ...
    env: {
      DB: bindings.d1({ id: isPreview ? env.PREVIEW_DATABASE_ID : env.PRODUCTION_DATABASE_ID }),
    },
  },
}));
```

- These IDs aren't secret, so they can go in the committed `.env`
- Parsing them stops the build when one is missing, instead of letting the deploy create a new
  database

## Optional: secrets and variables

Values in `.env` aren't sent to the deployed Worker. List what it needs under `env`:

```ts
env: {
  API_URL: bindings.text("https://api.example.com"),
  API_KEY: bindings.secret(),
},
```

Set the secret's value once. Later deploys keep it:

```sh
printf %s "$API_KEY" | bunx cf workers secrets update API_KEY --worker <project-name> --type secret_text
```

- A deploy fails while a listed secret isn't set, including the first deploy of a new Worker. Set
  the secret, then retry
- For local dev, put it in the git-ignored `.env.local`
- Previews have their own secrets, which `cf` can't set. In the dashboard, open the Worker's
  **Settings > Variables and secrets** and switch from **Production** to **Previews Base**. Only
  previews created afterwards get them

## Verification

- [ ] Run `bun dev` and confirm pages load, including one that uses a React hook
- [ ] Run `bun run build`, then `bunx vite preview`, and confirm the built Worker loads
- [ ] Run `bunx cf deploy --dry-run` and check the bindings it lists. This doesn't need a login
- [ ] Open a pull request and confirm the Cloudflare build passes

## Gotchas

- **Don't use `bun --bun` with Vite or `cf`.** `cloudflare.config.ts` can't load on Bun until it
  supports [`module.registerHooks`](https://github.com/oven-sh/bun/issues/50349) and
  [`cf` stops refusing to run on it](https://github.com/cloudflare/cf/issues/252). The dev server
  also fails with `ECONNREFUSED` because of
  [Bun's built-in `undici`](https://github.com/oven-sh/bun/issues/50395)
- **Don't use Nitro for Workers.** Its Cloudflare dev server loads React twice, so components that
  use hooks fail to server-render in dev. Seen with Nitro 3 and `env-runner` 0.3.15
- **Pull request builds fail with the default commands.** They run Wrangler, which doesn't read
  `cloudflare.config.ts`. A preview that already exists keeps its own copy of the commands, so
  change them there too, with `bunx cf builds previews edit`
- **Preview URLs are public by default.** Put [Cloudflare Access](/guides/cloudflare-access) in
  front of them, and the `workers.dev` URL, if the app is private
- **D1 migrations hit production by default.** `cf d1 migrations apply` needs `--local` for local
  runs. It takes the database ID, not its name
- **`cf` can't export a D1 database.** Use `wrangler d1 export` for backups until
  [this is added](https://github.com/cloudflare/cf/issues/199)

## Migrating from Wrangler

1. Commit your changes, then run `bunx cf migrate`. It creates `cloudflare.config.ts`, installs
   version 2 of the plugin and lists anything left to do by hand
2. Resolve each `TODO` in `cloudflare.config.ts`, then delete the `throw` at the top
   - An empty `previews` block isn't needed any more, so the `ctx.isPreview` branch can go
3. Replace `cloudflare({ viteEnvironment: { name: "ssr" } })` with `cloudflare()`
4. Follow steps 4 to 8 above
5. Once a `cf` deploy works, delete `wrangler.jsonc` and remove `wrangler`

## References

- [`cf` docs](https://developers.cloudflare.com/cf/)
- [Migrating a Wrangler project](https://developers.cloudflare.com/cf/wrangler/migrate/)
- [Wrangler to `cf` command reference](https://developers.cloudflare.com/cf/wrangler/reference/)
- [Workers Builds configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)
- [Cloudflare TanStack Start guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/tanstack-start/index.md)
- [Cloudflare Workers Cache](https://developers.cloudflare.com/workers/cache/)
