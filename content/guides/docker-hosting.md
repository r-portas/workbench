# Setting up Docker hosting (Bun + TanStack Start)

Self-hosted deploy config for a Bun project using TanStack Start, compiled ahead of time (AOT) into
a single executable, and run on a plain Alpine image with Docker Compose on your own machine or
server.

## Prerequisites

- Docker with Compose on the host
- Bun 1.5 or later, which added `bun compile`
- Bun project using TanStack Start + Vite

## Steps

1. Install Nitro

   ```sh
   bun add -D nitro
   ```

2. Add the Nitro plugin with the Bun preset to `vite.config.ts`
   - The preset bundles the server and its dependencies into `.output`, which is what gets compiled

   ```ts
   import { tanstackStart } from "@tanstack/react-start/plugin/vite";
   import { nitro } from "nitro/vite";
   import { defineConfig } from "vite";

   export default defineConfig({
     plugins: [tanstackStart(), nitro({ preset: "bun" })],
   });
   ```

3. Add `.output` to `.gitignore`
   - Tailwind skips git-ignored files when looking for class names. Without this it scans the build
     output, and the server links to a stylesheet that doesn't exist

   ```
   .output
   ```

4. Add a `build:exe` script to `package.json`
   - `--asset` embeds the public files, so the executable is all you need to ship

   ```json
   {
     "scripts": {
       "build:exe": "bun --bun vite build && bun compile ./.output/server/index.mjs --asset .output/public --outfile .output/app"
     }
   }
   ```

5. Add a `Dockerfile` at the project root

   ```dockerfile
   # AOT compilation can't cross-compile, so build on Alpine to get a musl executable for the release image
   FROM oven/bun:1-alpine AS build
   WORKDIR /usr/src/app

   # copy manifests first so the install layer is cached until dependencies change
   COPY package.json bun.lock ./
   RUN bun install --frozen-lockfile
   COPY . .

   ENV NODE_ENV=production
   RUN bun run build:exe

   # the executable embeds the Bun runtime, server code and public assets, so it only needs the C++ runtime
   FROM alpine:3.24 AS release
   RUN apk add --no-cache libstdc++
   ENV NODE_ENV=production PORT=3000
   COPY --from=build /usr/src/app/.output/app /usr/local/bin/app

   USER nobody
   EXPOSE 3000/tcp
   ENTRYPOINT [ "app" ]
   ```

6. Add a `.dockerignore`

   ```
   node_modules
   Dockerfile*
   .dockerignore
   .git
   README.md
   LICENSE
   .vscode
   .env
   coverage*
   .output
   .tanstack
   dist
   ```

7. Add `compose.yaml`

   ```yaml
   services:
     app:
       build: .
       ports:
         - "${PORT:-3000}:3000"
       restart: unless-stopped
   ```

   - `PORT` sets the published host port, and can be put in a git-ignored `.env` file next to
     `compose.yaml`
   - `restart: unless-stopped` brings the app back after a reboot or crash

8. Deploy
   - Commit and push the changes in Git
   - On the host, clone the repo, then run `docker compose up -d`
   - To ship later changes, run the following on the host

   ```sh
   git pull
   docker compose build --pull
   docker compose up -d
   ```

## Verification

- [ ] Run `docker compose build` locally and confirm it completes without errors
- [ ] Run `docker compose up -d` and open `http://localhost:3000`, checking that styles load
- [ ] Run `docker compose logs app` and confirm the server started without errors

## Environment variables

- `PORT` — host port the app is published on (default `3000`). The container always listens on
  `3000` internally

## Gotchas

- Copy `package.json` and `bun.lock` before the rest of the source, or every code change invalidates
  the dependency install layer
- Don't name the script `compile`: `bun compile` runs a `package.json` script of that name instead
  of the built-in command, so it calls itself forever
- `Script not found "compile"` during the image build means the cached `oven/bun:1-alpine` is older
  than 1.5. `docker compose build --pull` refreshes it
- `docker compose up -d` alone reuses the existing image, so build first to pick up new code
- Alpine doesn't include `libstdc++`, which Bun's musl runtime needs, so the executable won't start
  without it
- `nobody` can't write to root-owned volumes or open root-owned sockets, so fix the permissions or
  set `user:` in `compose.yaml` if the app needs them
- The build can warn about dynamic `RegExp` and `require()` calls in dependencies. These don't stop
  the build, but check the affected pages still work
- AOT compilation is experimental, so test the compiled app rather than relying on the dev server
- Adding `--no-aot` to compare against the JIT breaks static files, because embedded assets then
  live at a different path. Run `bun .output/server/index.mjs` instead

## References

- [Bun Docker guide](https://bun.com/guides/ecosystem/docker) — official image and Dockerfile
  patterns
- [Bun AOT compilation](https://bun.com/docs/compiler/aot) — what `bun compile` does and its flags
- [Bun AOT with frameworks](https://bun.com/docs/compiler/libraries#frameworks) — where the
  `--asset` command comes from (see Nuxt, which also uses Nitro)
- [Nitro Bun preset](https://nitro.build/deploy/runtimes/bun) — how the Bun server output is built
- [Compose file reference](https://docs.docker.com/reference/compose-file/) — `compose.yaml` options
