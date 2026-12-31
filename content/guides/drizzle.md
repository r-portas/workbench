# Setting up Drizzle

Database setup using Drizzle ORM with Bun's native SQLite driver, wired into the project's env
validation and `src/lib` conventions. For an app on Cloudflare Workers, follow the
[Cloudflare D1](#cloudflare-d1) section instead of steps 2, 3, 4, 6 and 7.

## Prerequisites

- Bun project (uses `drizzle-orm/bun-sqlite`, the Bun-native driver)
- `src/lib/env.server.ts` env validation convention already in place, see the
  [environment variables guide](/guides/environment-variables)
- Node.js 22.19 or later, which `drizzle-kit` runs on

> Drizzle 1.0 is currently at release candidate 6 — install `1.0.0-rc.6` of both packages exactly as
> shown below. Plain `bun add drizzle-orm` installs 0.45, which doesn't match this setup.

## Steps

1. Install

   ```sh
   bun add --exact drizzle-orm@1.0.0-rc.6
   bun add -d --exact drizzle-kit@1.0.0-rc.6
   ```

   `drizzle-kit` is the CLI for schema pushes, migrations and Drizzle Studio — dev dependency only.

2. Add scripts to `package.json`
   - Don't add a `bun --bun` prefix. On Node.js, drizzle-kit uses the built-in `node:sqlite` driver,
     while on Bun it fails, see [Gotchas](#gotchas)

   ```jsonc
   {
     "scripts": {
       "db:push": "drizzle-kit push",
       "db:studio": "drizzle-kit studio",
     },
   }
   ```

3. Configure environment
   - Add `DATABASE_URL` to the server environment schema in `src/lib/env.server.ts`

   ```ts
   // src/lib/env.server.ts
   import { z } from "zod";

   const serverEnvSchema = z.object({
     DATABASE_URL: z.string().min(1, "DATABASE_URL is required"),
   });

   export default serverEnvSchema.parse(process.env);
   ```

   - The database path is non-secret config, so it belongs in `.env` (committed) rather than
     `.env.local`

   ```sh
   # .env
   DATABASE_URL=./local.db
   ```

   - Add the database file to `.gitignore`

   ```
   local.db
   ```

4. Create `drizzle.config.ts` at the project root
   - Reads `process.env` directly rather than `@/lib/env.server` as drizzle-kit runs outside the app

   ```ts
   // drizzle.config.ts
   import { defineConfig } from "drizzle-kit";

   export default defineConfig({
     out: "./drizzle",
     schema: "./src/lib/db.schema.ts",
     dialect: "sqlite",
     dbCredentials: {
       url: process.env.DATABASE_URL!,
     },
   });
   ```

5. Define the schema

   ```ts
   // src/lib/db.schema.ts
   import { int, sqliteTable, text } from "drizzle-orm/sqlite-core";

   export const notesTable = sqliteTable("notes", {
     id: int().primaryKey({ autoIncrement: true }),
     content: text().notNull(),
     createdAt: int({ mode: "timestamp_ms" }).notNull(),
     updatedAt: int({ mode: "timestamp_ms" }).notNull(),
   });
   ```

   - `int({ mode: "timestamp_ms" })` stores timestamps as milliseconds since epoch and maps them to
     JS `Date` objects — assign `new Date()` or `Date.now()` directly

6. Wire into project
   - Create the client in `src/lib/db.server.ts`, using `drizzle-orm/bun-sqlite` (the Bun-native
     driver)

   ```ts
   // src/lib/db.server.ts
   import { drizzle } from "drizzle-orm/bun-sqlite";

   import env from "@/lib/env.server";

   export const db = drizzle(env.DATABASE_URL);
   ```

   ```ts
   import { notesTable } from "@/lib/db.schema";
   // src/lib/notes.server.ts
   import { db } from "@/lib/db.server";

   export async function listNotes() {
     return await db.select().from(notesTable);
   }
   ```

   ```ts
   // src/lib/notes.functions.ts
   import { createServerFn } from "@tanstack/react-start";

   import { listNotes } from "@/lib/notes.server";

   export const listNotesFn = createServerFn().handler(() => listNotes());
   ```

7. Push the schema

   ```sh
   bun db:push
   ```

## Optional: relational queries

To load related rows with `db.query`, describe how the tables link and pass that to `drizzle`. In
1.0 this replaces the old `{ schema }` option. The example assumes a `usersTable`, and an `authorId`
column on `notesTable` that references it.

```ts
// src/lib/db.relations.ts
import { defineRelations } from "drizzle-orm";

import { notesTable, usersTable } from "@/lib/db.schema";

export const relations = defineRelations({ notes: notesTable, users: usersTable }, (r) => ({
  notes: {
    author: r.one.users({ from: r.notes.authorId, to: r.users.id, optional: false }),
  },
  users: {
    notes: r.many.notes(),
  },
}));
```

```ts
// src/lib/db.server.ts
export const db = drizzle(env.DATABASE_URL, { relations });

const notes = await db.query.notes.findMany({ with: { author: true } });
```

- Relations only affect queries. Foreign keys in `db.schema.ts` are what the database enforces

## Cloudflare D1

On Cloudflare Workers the database is D1, reached through a binding instead of `DATABASE_URL`, and
changes go through migrations instead of `db:push`. The schema stays the same. Set up hosting with
the [Cloudflare Workers guide](/guides/cloudflare-hosting) first.

1. Create the database, then add it as the `DB` binding in `cloudflare.config.ts`
   - The command prints the ID. It isn't secret

   ```sh
   bunx cf d1 create --name <database-name>
   ```

   ```ts
   // cloudflare.config.ts, inside worker
   env: {
     DB: bindings.d1({ id: "<database-id>" }),
   },
   ```

2. Use a `drizzle.config.ts` without credentials, because `cf` applies the migrations

   ```ts
   // drizzle.config.ts
   import { defineConfig } from "drizzle-kit";

   export default defineConfig({
     out: "./drizzle",
     schema: "./src/lib/db.schema.ts",
     dialect: "sqlite",
   });
   ```

3. Create the client from the binding

   ```ts
   // src/lib/db.server.ts
   import { env } from "cloudflare:workers";
   import { drizzle } from "drizzle-orm/d1";

   export const db = drizzle(env.DB);
   ```

4. Add the migration scripts to `package.json`
   - Drizzle puts each migration in its own folder, so `cf` needs `--pattern` to find them

   ```json
   {
     "scripts": {
       "db:generate": "drizzle-kit generate",
       "db:migrate": "cf d1 migrations apply --dir drizzle --pattern 'drizzle/*/migration.sql'"
     }
   }
   ```

5. Create a migration, check its SQL, then apply it
   - Without `--local`, `db:migrate` changes the real database

   ```sh
   bun run db:generate
   bun run db:migrate <database-id> --local
   bun run db:migrate <database-id>
   ```

Deploys don't apply migrations. Apply one that adds something before deploying the code that needs
it, and one that removes something after, because the version that's already live keeps running
until the deploy finishes.

To unit test queries without D1, run the same migrations on Bun's in-memory SQLite:

```ts
import { Database } from "bun:sqlite";

import { drizzle } from "drizzle-orm/bun-sqlite";
import { migrate } from "drizzle-orm/bun-sqlite/migrator";

const db = drizzle({ client: new Database(":memory:") });
migrate(db, { migrationsFolder: "drizzle" });
```

## Verification

- [ ] `local.db` was created after running `bun db:push`
- [ ] `bun db:studio` opens and shows the `notes` table
- [ ] On D1, a page that reads the database loads in `bun dev`

## Environment variables

- `DATABASE_URL` — SQLite file path, e.g. `./local.db`. Non-secret, goes in committed `.env`. Not
  used with D1

## Gotchas

- Install `1.0.0-rc.6` by its full version. There's no `rc6` tag on npm, so `drizzle-orm@rc6` fails.
  Keep both packages on the same version
- `bun --bun drizzle-kit push` and `migrate` fail with
  ``must be created with `safeIntegers: true` ``. Seen with rc.6 on Bun 1.4.5 and 1.5.0
- Leave `file:` out of `DATABASE_URL`. drizzle-kit accepts it, but the app fails with
  `unable to open database file`
- `cf d1 migrations apply` takes the database ID, not its name, even with `--local`

## References

- [Drizzle ORM docs](https://orm.drizzle.team)
- [Drizzle ORM llms.txt](https://orm.drizzle.team/llms.txt)
- [Cloudflare D1 migrations](https://developers.cloudflare.com/d1/reference/migrations/)
