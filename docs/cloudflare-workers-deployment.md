# KANÈ SA — Cloudflare Workers deployment

KANÈ SA uses Next.js 15 with OpenNext for **Cloudflare Workers**. It is not a static Cloudflare Pages site.

## Required Cloudflare project configuration

The deployment log that scans the repository as a Pages asset directory is coming from a Pages build pipeline. A repository commit cannot convert an existing Pages project into a Worker project by itself. In the Cloudflare dashboard, use the existing `kane-sa` Worker and configure its Builds integration (Workers Builds), not a Pages project.

Use these build settings:

- Build command: `npm run cf:build`
- Production deploy command: `npx wrangler deploy`
- Preview-only command (if intentionally using a preview environment): `npx wrangler preview`
- Build environment: Node.js 22
- Root directory: repository root
- Wrangler configuration: `wrangler.jsonc`

The equivalent one-command local/CI deployment is `npm run cf:build:deploy`. The existing `.github/workflows/deploy-cloudflare.yml` also deploys through the Workers API after its explicit production confirmation gate.

Do **not** set `.next` or the repository root as a Pages output directory. Do not try to work around the 25 MiB Pages limit by publishing only `.open-next/assets`: that would omit the OpenNext server Worker and break dynamic Next.js routes, authentication, and API routes.

## Expected Worker configuration

`wrangler.jsonc` names the existing production Worker `kane-sa`, with entry point `.open-next/worker.js` and static assets in `.open-next/assets`. It also includes an empty `previews` configuration so an explicitly selected `wrangler preview` command can run. **A preview deployment is not a Production deployment.** To update Production, Cloudflare's Deploy command must be `npx wrangler deploy`.

## Safety

This deployment change does not modify Supabase schema, user records, RLS, savings balances, deposits, withdrawals, or real-money controls. Keep all real-money / go-live gates disabled until separately approved and validated.

After switching the Cloudflare build integration to Workers Builds, run a build/deploy and verify:
1. `/api/health` reports the expected Supabase configuration booleans.
2. `/inscription` loads from the deployed Worker.
3. A controlled signup test returns a Supabase user and creates the matching `profiles` row.
4. `auth.users` and `profiles` are checked in the same Supabase project ref used by the Worker.
