# Setting up Cloudflare Access

Puts a login in front of an app on Cloudflare Workers, so only the email addresses you choose can
open it. Use it for private apps, admin tools and previews. The app doesn't need its own login page
or passwords.

## Prerequisites

- A deployed Worker, see the [Cloudflare Workers guide](/guides/cloudflare-hosting)
- `cf` installed in the project and logged in with `bunx cf auth login`
- `jq`, which comes with macOS 15 and later
- `jose` for checking logins in the app (`bun add jose`)

## Steps

> The commands change your live Cloudflare account. Add `--dry-run` to a `create` command to see the
> request without sending it. Run them all in one terminal window, because later steps use variables
> set by earlier ones.

1. Check that Zero Trust is on

   ```sh
   bunx cf zero-trust organization get
   ```

   - If there's no organization, open **Zero Trust** in the
     [Cloudflare dashboard](https://dash.cloudflare.com) and finish its setup. The Free plan covers
     50 users, but may still ask for a payment card

2. Turn on the login methods
   - Passkeys allow Face ID or a fingerprint. Emailed codes are the backup, and verify each person
     before they create a passkey
   - List what's already there, then create whichever is missing

   ```sh
   bunx cf zero-trust identity-providers list

   bunx cf zero-trust identity-providers create \
     --body '{ "name": "Passkeys", "type": "passkeys", "config": { "login_page_auto_prompt": true } }'

   bunx cf zero-trust identity-providers create \
     --body '{ "name": "One-time PIN", "type": "onetimepin", "config": {} }'
   ```

3. Create a policy listing who is allowed in
   - Create it on its own, then attach it by ID in the next step. Cloudflare flags a policy written
     inside an application as legacy

   ```sh
   bunx cf zero-trust access policies create --body '{
     "name": "Allowed people",
     "decision": "allow",
     "include": [
       { "email": { "email": "first@example.com" } },
       { "email": { "email": "second@example.com" } }
     ]
   }'
   ```

4. Protect the Worker
   - Each `echo` should print one ID. If not, stop and check the name

   ```sh
   WORKER_ID=$(bunx cf workers get <worker-name> | jq -r .id)
   POLICY_ID=$(bunx cf zero-trust access policies list | jq -r '.[] | select(.name == "Allowed people") | .id')
   echo "$WORKER_ID"
   echo "$POLICY_ID"
   ```

   ```sh
   bunx cf zero-trust access applications create --body '{
     "name": "<app-name>",
     "type": "self_hosted",
     "session_duration": "720h",
     "destinations": [{ "type": "worker", "worker_id": "'$WORKER_ID'" }],
     "policies": [{ "id": "'$POLICY_ID'", "precedence": 1 }]
   }'
   ```

   - The `worker` destination covers the `workers.dev` address, custom domains and every preview.
     Use `preview_worker` to protect only the previews
   - `session_duration` is how long a login lasts. `720h` is 30 days
   - To use the dashboard instead, open the Worker's **Access** tab

5. Give the app its team address and AUD tag
   - Neither is secret. The AUD tag identifies this Access application

   ```sh
   bunx cf zero-trust organization get | jq -r .auth_domain
   bunx cf zero-trust access applications list | jq -r '.[] | select(.name == "<app-name>") | .aud'
   ```

   ```ts
   // cloudflare.config.ts, inside worker
   env: {
     ACCESS_TEAM_DOMAIN: bindings.text("https://<team-name>.cloudflareaccess.com"),
     ACCESS_AUD: bindings.text("<aud-tag>"),
   },
   ```

6. Check the login in the app too
   - Access adds a signed token to each request. Checking it tells the app who is logged in, and
     keeps strangers out if Access is ever turned off or set up wrongly

   ```ts
   // src/lib/auth.server.ts
   import { type JWTVerifyGetKey, jwtVerify } from "jose";

   interface AccessConfig {
     getKey: JWTVerifyGetKey;
     teamDomain: string;
     audience: string;
   }

   /**
    * Returns the email that logged in, or null if the token can't be trusted.
    */
   export async function verifyAccessToken(
     token: string | null,
     { getKey, teamDomain, audience }: AccessConfig,
   ) {
     if (!token) return null;
     try {
       const { payload } = await jwtVerify(token, getKey, {
         issuer: teamDomain,
         audience,
         algorithms: ["RS256"],
         requiredClaims: ["exp"],
       });
       return typeof payload.email === "string" ? payload.email : null;
     } catch (error) {
       console.warn(`Refused a login token: ${String(error)}`);
       return null;
     }
   }
   ```

   ```ts
   // src/lib/auth.functions.ts
   import { createMiddleware } from "@tanstack/react-start";
   import { env } from "cloudflare:workers";
   import { createRemoteJWKSet } from "jose";

   import { verifyAccessToken } from "@/lib/auth.server";

   // Shared between requests, so Cloudflare's public keys are remembered
   const getKey = createRemoteJWKSet(new URL("/cdn-cgi/access/certs", env.ACCESS_TEAM_DOMAIN));

   function getEmail(request: Request) {
     // Local dev has no Access in front of it
     if (import.meta.env.DEV) return "you@example.com";
     return verifyAccessToken(request.headers.get("cf-access-jwt-assertion"), {
       getKey,
       teamDomain: env.ACCESS_TEAM_DOMAIN,
       audience: env.ACCESS_AUD,
     });
   }

   export const authMiddleware = createMiddleware().server(async ({ next, request }) => {
     const email = await getEmail(request);
     if (!email) return new Response("This app is private.", { status: 403 });
     return next({ context: { email } });
   });
   ```

   - Run it on every page and server function

   ```ts
   // src/start.ts
   import { createCsrfMiddleware, createStart } from "@tanstack/react-start";

   import { authMiddleware } from "@/lib/auth.functions";

   // TanStack Start only adds its own CSRF check when there's no start.ts
   const csrfMiddleware = createCsrfMiddleware({ filter: (ctx) => ctx.handlerType === "serverFn" });

   export const startInstance = createStart(() => ({
     requestMiddleware: [csrfMiddleware, authMiddleware],
   }));
   ```

   - Server functions can then read `context.email`. To give people names or roles, look the email
     up in a users table, and refuse anyone who isn't in it

## Optional: keep one file public

Some requests never carry the login cookie, so they get the login page instead of the file. An
iPhone fetching `/apple-touch-icon.png` for a Home Screen icon is one. A more specific address wins
over the Worker's rule, so give that path its own application with a `bypass` policy:

```sh
bunx cf zero-trust access policies create \
  --body '{ "name": "Public file", "decision": "bypass", "include": [{ "everyone": {} }] }'

PUBLIC_POLICY_ID=$(bunx cf zero-trust access policies list | jq -r '.[] | select(.name == "Public file") | .id')
echo "$PUBLIC_POLICY_ID"

bunx cf zero-trust access applications create --body '{
  "name": "<app-name> icon",
  "type": "self_hosted",
  "destinations": [
    { "type": "public", "uri": "<your-domain>/apple-touch-icon.png" }
  ],
  "policies": [{ "id": "'$PUBLIC_POLICY_ID'", "precedence": 1 }]
}'
```

- Add a destination for each address the app uses, including `workers.dev`
- A web app manifest doesn't need this if its link has `crossorigin="use-credentials"`, which makes
  the browser send the cookie

## Verification

- [ ] `curl -sI https://<your-domain>` redirects to a `cloudflareaccess.com` login page, and so does
      the `workers.dev` address
- [ ] In a private window, an allowed email can log in and the app loads
- [ ] A pull request's preview link asks for a login
- [ ] Any file made public returns a 200 with `curl -sI`

## Environment variables

- `ACCESS_TEAM_DOMAIN` — the team's `https://<team-name>.cloudflareaccess.com` address, from step 5.
  Non-secret
- `ACCESS_AUD` — the Access application's AUD tag, from step 5. Non-secret

## Gotchas

- **An application with no policy locks everyone out.** They get the login page, but nobody can log
  in
- **A code that never arrives usually means the address isn't allowed.** Cloudflare says it was sent
  either way, so check the policy and that it's attached to the application
- **Recreating the application changes its AUD tag.** The app refuses everyone until `ACCESS_AUD` is
  updated and deployed
- **`ctx.access` is missing in TanStack Start apps.** Cloudflare doesn't pass it to Workers with
  static assets, which is why step 6 checks the token itself
- **A valid signature isn't enough.** Check the issuer and audience too, or a token from another
  Access application would be accepted
- **The built app refuses every page locally.** `bunx vite preview` runs the real check with no
  Access in front of it, so use `bun dev`
- **WebSockets don't work with a `worker` destination.** Use a `public` destination with the app's
  hostname instead
- Cloudflare's docs don't say whether passkeys are on the Free plan. If creating them is refused,
  emailed codes work on their own
- Cloudflare's docs don't say how Workers Cache and Access work together, so send
  `Cache-Control: private` on pages behind a login, or leave `cache` off
- Keep real email addresses out of the repo. They only need to be in the policy

## References

- [Access for Workers](https://developers.cloudflare.com/workers/configuration/cloudflare-access/) —
  what each destination covers, and the dashboard steps
- [Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/policy-management/)
- [Passkeys](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/passkeys/)
- [One-time PIN](https://developers.cloudflare.com/cloudflare-one/identity/one-time-pin/)
- [Validating the login token](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/)
- [Session durations](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/)
