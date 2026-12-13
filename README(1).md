# MARTIGELIYE Premium — TypeScript/Astro migration

A premium, server-rendered hotel discovery and direct-contact website for Somalia and Eastern Africa.

## Technology

- **TypeScript 7** — application language and strict type checking.
- **Astro 7 + `@astrojs/cloudflare` 15** — server-rendered public pages, destination SEO and hotel profiles.
- **Hono 5** — typed API compatibility gateway to the existing production Worker.
- **Cloudflare Workers + `cf` CLI** — deployment runtime and build tooling.
- **Cloudflare D1 + Drizzle ORM** — typed, read-only public hotel queries.
- **Tailwind CSS 4** — responsive styling foundation and premium custom design system.

Versions are pinned to stable releases current on 13 December 2026. The project uses the Cloudflare `cloudflare.config.ts` workflow; Wrangler configuration files have been removed because the Astro Cloudflare 15 adapter moved to the `cf` CLI.

## Architecture and migration safety

The new frontend is designed to run as a separate Worker:

- Preview Worker: `martigeliye-premium-preview`
- Production Worker target: `martigeliye-premium`
- Existing production API Worker: `martigeliye`
- Existing production D1 database: `martigeliye-production`

The new frontend reads published hotel/room/review data directly from D1 through Drizzle. During the migration, all writes and sensitive workflows are delegated to the existing `martigeliye` Worker through a Cloudflare service binding. This preserves existing admin login cookies, partner applications, memberships, moderation, support, and aggregate analytics while the public UI is replaced.

**The `martigeliye.com` route is not attached in this project configuration.** Do not move the public custom domain until preview QA, API integration checks, and the rollback drill have passed.

## Run and deploy

Requirements: Node.js 22.18+ (Node 24 LTS is recommended), npm, a Cloudflare account with permission to deploy Workers and use the existing D1 database/service binding.

```bash
npm install
npm test
npm run check
npm run dev
```

For an isolated, read-only Cloudflare preview deployment:

```bash
npm run deploy:preview
```

The repository also includes a manual GitHub Actions preview workflow. Add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` as GitHub environment secrets in the `preview` environment, then run **Deploy MARTIGELIYE preview** from the Actions tab. The workflow never deploys the production route.

The preview uses production hotel data for display but blocks every non-GET request before it reaches the legacy Worker, so test submissions cannot send OTP mail or write to the production D1 database. Local development is also read-only.

For a Cloudflare production build (without changing the public hostname route):

```bash
npm run build
npm run deploy:production
```

For the separate production Worker target (still without binding the public domain):

```bash
npx cf deploy --mode production
```

Cloudflare CLI authentication should be provided through the normal Cloudflare login flow or environment variables in a secure CI secret store. Never commit API tokens or secret values. The existing Worker service binding and D1 database are declared in `cloudflare.config.ts`.

## Routes

- `/` — discovery homepage.
- `/search` — destination/hotel search, without check-in/out or traveller guest fields.
- `/eastern-africa-hotels`, `/somalia-hotels`, and all existing destination pages — SEO-oriented directory pages.
- `/hotel/[slug]` — hotel profile, room information, facilities, published anonymous feedback, and direct hotel contact options.
- `/admin` and `/api/*` — proxied to the existing production Worker during migration.

## Data and privacy model

- The public interface does not ask a visitor for their name, e-mail, telephone number, travel dates, booking reference, check-in/check-out, or proof of stay.
- Visitors contact the hotel directly. Availability, booking arrangements and payment remain between the visitor and hotel.
- Reviews collect rating and comment only. They are anonymous, unverified as stays, and pending moderation before publication.
- Analytics retain only monthly aggregated profile-view and contact-click counters by hotel/channel. A click is not proof that contact connected or a reservation occurred.
- Hotel partner registration and hotel-partner support collect business/property information only and continue through existing backend validation/rate limiting.
- The frontend reads public listings only when `status=published`, `verification_status=verified`, `membership_status=active`, and membership has not expired.
- No D1 schema migration is included. No data is seeded, deleted or transformed.

## Security baseline

- Strict TypeScript configuration.
- Drizzle prepared query builder for public D1 reads.
- Hono service-binding proxy; no direct database writes in the new frontend.
- Same-origin checks, rate limits, admin OTP login and partner form validation continue to run in the existing Worker.
- CSP and common security headers on the new public pages; the legacy admin response keeps its own CSP because it contains its existing inline admin scripts.
- No secrets in source files; CI is read-only and does not deploy on push.
- Node built-in tests guard URL coverage, privacy boundaries, API proxying, and preview isolation.

## Known validation limitation

This source was prepared in an execution environment with Node.js 22.16.0 and no package registry DNS access. The current `cf` toolchain requires a newer Node release and could not be installed here. Therefore `npm install`, Astro type checks, the production build and a live preview deployment have **not** been executed in this environment. Run the listed checks on Node 24 before moving any live route. The existing production Worker and its D1 data are not changed by this source package.
