# Agent Instructions — Stone Dragon Media Website

This file is the source of truth for AI coding agents working in this repo. `CLAUDE.md` just points
here — keep this file, not that one, up to date. `README.md` is the human-facing companion; when you
change something documented in both, change both.

## What this project is

The website for Stone Dragon Media, LLC, a web design and digital strategy agency based in Sandusky,
Ohio, live at [stonedragonmedia.com](https://stonedragonmedia.com). It is two things in one Astro app:

1. **Marketing site** (`/`, `/about`, `/services`, `/services/*`, `/products`, `/work`, `/work/*`, `/contact`,
   `/thank-you`, `/privacy-policy`, `/sitemap`, `/404`) — prerendered to static HTML at build time.
2. **Client portal + admin** (`/login`, `/dashboard/*`, `/admin/*`, `/api/*`) — server-rendered per
   request, backed by Cloudflare D1.

Astro 7, TypeScript, `output: 'server'` via `@astrojs/cloudflare` (v14). No UI framework — everything is
`.astro` with inline `<style>`/`<script>`.

## What belongs in this repo

Only what builds, tests, deploys, or documents the code: `src/`, `public/`, `migrations/`, `scripts/`,
config, generated types, `README.md`/`AGENTS.md`/`CLAUDE.md`/`LICENSE.md`, and `docs/` for notices
that must ship with bundled data. Everything else goes in the local project library at
`C:\Users\JD\projects\stone-dragon-media`, not here. Name every file and folder there in
kebab-case:

- `assets/` — original and large images, design files, marketing and social graphics. Only
  optimized production copies go in `public/` (see Images).
- `documents/reviews/` — copy reviews, audits, and other write-ups, named `YYYY-MM-DD-title.md`.
- `portfolio/` — dated screenshots and review captures.
- `business-records/` — private legal and tax documents. Never copy their contents into this repo.
- `outreach/` — prospect notes, one file per business.
- `website-backups/` — zipped copies of other client sites.

Don't commit review reports, scratch notes, or source artwork here. Write them to the project library.

## Commands

```bash
npm install                # install deps (Node >= 24.0.0)
npm run dev:astro          # astro dev in workerd, hot reload, local D1 — the fast loop
npm run dev                # full Cloudflare runtime via wrangler dev (D1, cookies, auth)
                           #   builds first; NO hot reload — re-run after each change
npm run build              # astro build -> dist/client (static assets) + dist/server (worker)
npm run preview            # astro preview of the built worker (workerd + local D1)
npm run deploy             # build + wrangler deploy (manual deploy; normally git push does it)
npm run d1:migrate:local   # apply migrations/*.sql to local D1
npm run d1:migrate:remote  # apply migrations/*.sql to production D1
npm run cf:types           # regenerate worker-configuration.d.ts
npm run check              # astro check (typecheck; CI runs it after cf:types)
npm test                   # regression scripts, serially; run npm run build first
```

Always run `npm run build` after non-trivial changes. For `/dashboard`, `/admin`, or auth work, also
exercise the real flow via `npm run dev` — `astro check`/`build` won't catch a broken redirect or a
missing D1 binding. As of 2026-11-06, `astro check` has 0 errors, 0 warnings and 4 existing hints.
The checked-in `scripts/test-*.mjs` regressions exercise the built Worker with disposable local D1
state on port 4331; run `npm run build` first, then `npm test`. The runner discovers all
`scripts/test-*.mjs` except the shared `test-runtime.mjs` harness, runs them one at a time,
and stops on the first failure. They use Node 24's read-only SQLite inspection.

`scripts/seed-local.mjs` generates local test-data SQL (real PBKDF2 hashes) and is **not** wired into
`package.json` — pipe its output into `npx wrangler d1 execute sdm-db --local`. Local only. The generated SQL is not tracked; generate it fresh.
The local password is `test-password-123` for `admin@example.test`,
`maya@riversideroasters.test`, and `owen@harborlightlegal.test`.

**`compressHTML: true` in `astro.config.mjs` is deliberate.** Astro 7's default (`'jsx'`) strips
whitespace between inline elements, so `<strong>Total:</strong> <span>` would render as one word;
v2.19.0 kept the v6 behaviour (prerendered text verified identical) rather than audit every page.

## CI

`.github/workflows/ci.yml` calls the shared `jmusick/ci` workflows (Baseline and Web app), pinned by commit
SHA with the release tag as a comment; Dependabot's `github-actions` entry proposes new releases. Web app
runs `npm run cf:types`, `npm run check`, `npm run build`, then `npm test` through its
`after-build-command` input. Require the **CI gate** job in branch protection, not the individual jobs.

## Deployment

- Cloudflare **Worker** `stone-dragon-media` (Workers Builds), git-integrated with GitHub `jmusick/stone-dragon-media` — pushing
  to `main` builds (`npm run build`) and deploys (`npx wrangler deploy`). Migrated from a Pages
  project in v2.17.0; `@astrojs/cloudflare` v13+ doesn't support Pages for SSR.
- **`wrangler.toml` is the source of truth for bindings and runtime config** (D1 `DB`, compatibility
  date/flags) — no dashboard step. `main` is `@astrojs/cloudflare/entrypoints/server`; `astro build`
  writes the real deploy config to `dist/server/wrangler.json` and points `.wrangler/deploy/config.json`
  at it, which is what `wrangler deploy`/`wrangler dev` pick up.
- Dashboard-only settings: the Workers Builds production branch (`main`; Settings → Build → Branch control), plain env vars/secrets (e.g. `ADMIN_SETUP_ENABLED`, `NODE_VERSION` overrides `.node-version` for the
  build) and the `stonedragonmedia.com` custom domain.

## Dependencies & repo security

- **Dependabot** (`.github/dependabot.yml`): monthly PRs on the 1st — one npm group for Astro and
  Cloudflare, one for other minor/patch bumps, and one group for GitHub Actions. Workers Builds builds every
  PR branch (`wrangler versions upload`); that check and the **CI gate** are the merge gates, and
  merging deploys like any push to `main`.
- **TypeScript majors are ignored** because `@astrojs/check` only accepts TypeScript `^5 || ^6`
  (v2.26.2). Drop the `ignore` entry once it supports 7.
- **`allowScripts` must list every installed `workerd` version.** Two are usually installed (root, via
  `@astrojs/cloudflare`'s vite plugin, and nested under `wrangler`). `npm install-scripts approve`
  keeps only one version per package and drops the other as "stale", so add the second entry by
  hand; `npm install-scripts ls` should report nothing unreviewed.
- **`main` ruleset "Protect main"** blocks force-pushes and deletion — no PR or status-check
  requirement, and no bypass list (admins included). Disable it temporarily under Settings → Rules
  if a force-push is ever truly needed.
- **GitHub security settings:** Dependabot alerts and security updates, CodeQL default setup
  (JavaScript/TypeScript), secret scanning and push protection are on. Secret-scanning validity
  checks and non-provider patterns stay off — they need a paid Secret Protection license.

## Portal / admin architecture

- **Every new marketing page must be prerendered** (`export const prerender = true;`) or it runs
  through the Worker on every request.
- **Auth guards return, never throw.** `src/lib/http.ts`'s `ensureRole`/`requireUser`/
  `ensureClientContext` return a redirect `Response` on failure — a *thrown* one isn't caught by the
  renderer. Every call site must do `if (result instanceof Response) return result;`.
- **CSRF backstop behind `SameSite=Lax`:** `assertSameOrigin(context)` (`src/lib/http.ts`) 403s any
  non-GET/HEAD request whose `Origin`/`Referer` isn't same-origin. It's folded into `requireUser`, so
  every guarded route has it; the unguarded auth/setup POST routes call it directly. A new mutating
  route that uses none of the guards must call it itself.
- **Security response headers** are defined once, in `src/lib/security-headers.ts`'s
  `SECURITY_HEADERS`. Portal SSR responses get them from `applySecurityHeaders`, called in
  `src/middleware.ts`; the prerendered marketing pages Workers serves straight from static assets
  (never reaching the Worker) get them from `dist/client/_headers`, whose `/*` block the
  `securityHeadersFile` integration in `astro.config.mjs` generates from the same object at build
  time. `public/_headers` holds only the `/_astro/*` cache rule — never hand-copy headers into it.
  `scripts/test-security-headers-file.mjs` checks the built file against the module. Middleware
  also sets `Cache-Control: private, no-store` on every
  `/admin`, `/dashboard`, `/api/`, and `/login` response — portal pages must never be cached.
  CSP uses `'unsafe-inline'` for script/style (Astro inlines per-build-hashed scripts + component
  styles; a static `_headers` can't carry a nonce) and allow-lists Google Fonts, GA/gtag, hCaptcha,
  and the Web3Forms fetch.
- **D1 access** goes through `src/lib/db.ts`'s `ensureDB(locals)` (`cloudflare:workers`' `env`, not
  `Astro.locals.runtime.env`). `src/middleware.ts` resolves session/user/impersonated client per
  request. SQL lives in `src/lib/*.ts`, not in pages (`services.ts`/`social.ts` are content, not SQL).
- **Auth model**: `users` holds both `admin`/`client` roles; `clients` holds the client business
  profile. Sessions are a first-party cookie (`sdm_session`, httpOnly/SameSite=Lax, 14 days), PBKDF2
  via Web Crypto, no external provider. The cookie holds a raw token; `sessions.id` stores only its
  SHA-256 (`hashSessionToken`) — a D1 dump can't be replayed. Login runs a dummy PBKDF2
  (`verifyPasswordDummy`) on an unknown/inactive email so latency isn't a user-enumeration oracle.
  **Don't raise `PASSWORD_ITERATIONS` above 100,000.** Cloudflare's production Web Crypto rejects
  PBKDF2 iteration counts above 100k (local workerd doesn't, so it passes locally and breaks every
  production login), and the Free plan's 10 ms CPU budget leaves no headroom. Staying at 100k plus
  the online rate limits is a deliberate decision (2026-10-12, issue #4). The evaluated upgrade path,
  an AES-GCM pepper wrap of stored hashes and chained rounds on Workers Paid, is written up in the
  project library's `documents/reviews/2026-10-12-password-hash-hardening-options.md`. Revisit it
  if the plan changes.
  Login counts failures atomically (eight failures lock for 15 minutes); blocked requests do not extend the lock, expiry starts a fresh count, and a successful login cannot clear an active concurrent lock.
  Session issuance is bound to the credential that was verified: `createSession` takes the verified hash and its INSERT also checks active, unlocked and unexpired-temporary state, so a password change or reset between verify and insert yields no session. Self-service `updateUserPassword` is compare-and-swap on that hash and returns false (changing nothing) if an admin reset landed first. `scripts/test-session-credential-race.mjs` pins these interleavings.
  Every failed sign-in is logged as one JSON line (`event: "login_failed"`, reason, email, IP,
  country, UA — never the password) to Workers Logs, enabled by `[observability]` in `wrangler.toml`;
  the privacy policy discloses this with a 3-day retention (Workers Free; Paid keeps 7), so keep
  them in step if the plan changes.
- `/admin/setup` + `/api/setup/create-admin` bootstrap the first admin. Gated on **both** 0 users
  **and** env var `ADMIN_SETUP_ENABLED === "true"` (`src/lib/setup.ts`) — plus a separately provisioned `ADMIN_SETUP_SECRET` of at least 32 characters; the form requires that secret and creation atomically checks for an empty users table. A future ISO `ADMIN_SETUP_EXPIRES_AT` deadline within 15 minutes is also required; expired/missing deadlines disable setup. All are normally unset, so both
  302 → `/login`. Set it on the Worker (dashboard → Variables and Secrets) only for a deliberate re-bootstrap, then
  unset the flag and remove the setup secret.
- **Ticket notifications:** the `EMAIL` send binding schedules owner-only alerts for client ticket creation
  and replies with `waitUntil`; admin replies and impersonation do not send them. Set `NOTIFY_FROM` to an
  address on the routing domain and `NOTIFY_TO` to a verified destination in Worker variables after enabling
  Cloudflare Email Routing. Missing configuration skips delivery. Alerts contain company, subject, priority and
  the portal link, never the ticket message body; delivery failures log only stage and status and do not affect writes.
- **Impersonation** ("View as client") is strictly read-only — write forms are hidden and API routes
  are protected centrally in middleware using the session impersonation flag, even if the client no longer resolves. Admin business pages redirect to the dashboard so write forms are unavailable. Only exit/logout and explicitly labelled own-account settings may mutate during client view. Keep route-level checks as defense in depth.
  `projects.client_id` is nullable (`NULL` = internal project) — use `LEFT JOIN`, not `INNER JOIN`.
- **Client deletion cascades permanently** (`deleteClient()`, `ON DELETE CASCADE`: `clients` →
  `projects` → `tasks`/`project_notes` → `task_notes`/`time_entries`, plus `invoices`,
  `tickets`→`ticket_messages`), gated behind re-entering the admin's password. **Archiving**
  (`clients.isActive`) is the reversible alternative — prefer it unless told to delete permanently. Archiving atomically revokes sessions, clears password flashes and invalidates unclaimed temporary hashes; reactivation needs a fresh login (admin reset for invalidated temporary credentials). Session insertion checks active status to close an in-flight archive race.
  Invoices are a manual D1 record (description, amount, status, dates) — nothing syncs from Stripe. An
  invoice may carry an optional `payment_url` (a Stripe Payment Link or hosted-invoice URL, https on
  `buy`/`checkout`/`invoice.stripe.com` only, checked by `paymentUrl()` in `src/lib/mutation-validation.ts`);
  `/dashboard/billing` shows it as a new-tab **Pay now** link only while the invoice is `sent` or `overdue`.
  The admin still marks it paid by hand.
- **Kanban task board** (`/admin/projects/[id].astro`): tasks have `type`, `priority`, optional
  `assignedToUserId` (admins only), and a `lane` (planning/to_do/in_progress/qa/done, starting in
  `planning`). Drag-and-drop goes through `/api/tasks/update-lane`, the app's only non-redirect JSON
  write route — don't extend that pattern. **Drag-and-drop isn't keyboard-operable**, so every card also
  has a lane `<select>` that calls the same `moveTask()` path; keep the two in step (WCAG 2.1.1). Columns
  are `<section>`s with an `<h3>`, cards are `<li>`s in a `<ul>`, and each card link carries a
  visually hidden "in <lane>" label kept in sync on move. Task details/notes/time are edited in **one shared
  `<dialog>` modal**, not a separate page; notes/time are pre-rendered per-task into `<template>`
  elements and cloned in on open. They come from one project-wide query each
  (`listTaskNotesByProject`, `listTimeEntriesByProject`), grouped by task in the frontmatter, so the
  page's D1 query count stays fixed however many tasks there are — Workers Free caps D1 at 50
  queries per invocation, so never add per-task queries here (`test-project-page-queries.mjs` seeds
  24 tasks). Writes stay plain POST + redirect back to `?openTask={id}`, which
  reopens the modal on load. Time entries are add/delete-only, stored in minutes.
- **Screen-reader announcements**: `AdminLayout`/`DashboardLayout` each render one visually hidden
  polite live region (`#portal-announcer`). Any change a page makes without a navigation must report
  its result — failure included — through `announce()` from `src/lib/announce.ts`. The layouts also
  announce any server-rendered `main .notice` on load (the result of a POST + redirect).
  `.visually-hidden` lives in `public/universal.css`.
- **Client dashboard task views are read-only by omission** (same markup, no drag/write forms) — the
  guarantee is every `/api/{tasks,project-notes,task-notes,time-entries}/*` route being admin-gated.
- **Account settings are self-service only** — `/admin/settings` and `/dashboard/settings` share
  `SettingsForm.astro`, posting to `/api/settings/{profile,password}`, which always act on
  `context.locals.user.id`, never a `userId` from input. `/dashboard/settings` redirects non-`client`
  users to `/admin/settings`. A password change/reset evicts the account's other sessions
  (`updateUserPassword`/`resetClientPassword`).
- **Temporary passwords** (client create + admin reset) never travel in the URL — the plaintext is
  written to `password_flash` (atomic one-time read for the intended client, 15-min TTL) and the redirect carries only an opaque
  `?pwflash=<id>`, consumed on render in `admin/clients/[id].astro`. Password resets and self-service password changes remove stale reveals; reset and replacement reveal are stored in one transaction. Temporary credentials use 24 base64url characters (144 bits) and expire after 15 minutes; migration 0009 expires legacy temporary accounts until admin reset. Such accounts get
  `users.must_change_password = 1`; middleware pins them to `/dashboard/settings?mustchange=1` (or
  `/admin/settings`) until they set a real password, which clears the flag.

Generic Worker failures return controlled responses with security headers and private portal caching. Session-resolution failures clear all auth state and return 503. Operational diagnostics log only failure stage and status to the same three-day (Workers Free) log sink, without exception messages or submitted data.

Expensive auth work uses shared atomic D1 source/account budgets with 15-minute windows: login 40/source and 16/email, reauthentication/reset 20/source and 5/actor, setup 10/source, client ticket writes 40/source and 20/account. Keys are SHA-256 digests; missing edge IP metadata shares a conservative bucket. Expired rows are removed on subsequent limiter activity; inactive rows and provider backups may persist. Every host running this Worker uses the same DB budgets; edge WAF/hostname behavior still requires production verification.

## Database migrations

Add a new numbered file under `migrations/` — never edit an applied one — then `npm run
d1:migrate:local` (`:remote` for production). `0001_initial` → `0011_invoice_payment_url`; notably
`0003` renamed `project_features` to `tasks` and added the notes/time tables, `0006` added the login
lockout columns, `0007` added `must_change_password` + the `password_flash` table, and `0008` clears
`sessions` (the id column changed from raw token to its SHA-256). `0009` adds temporary-credential
expiry and expires legacy temporary accounts; `0010` adds shared auth-work budgets; `0011` adds the
nullable `invoices.payment_url`. Rebuilds
that change `CHECK` constraints or rename columns follow `PRAGMA foreign_keys=OFF` → create replacement → copy → drop →
rename → reindex → `PRAGMA foreign_keys=ON`, per `0002`.

**`PRAGMA foreign_keys=OFF` does not reliably survive to later statements in the same file** —
enforcement returns per-statement, so a later `DROP TABLE parent` still cascades into any table with
an `ON DELETE CASCADE` FK to it. This wiped `task_notes`/`time_entries` in `0004`. **Before rebuilding
a table with live cascade children, back up and reinsert their rows rather than dropping the parent.**

## SEO is a first-class concern

Actively worked for local SEO, targeting "Sandusky Ohio web design" and the region around it.

- Every marketing page goes through `BaseLayout.astro` (all `<head>` metadata, GA4 gtag) — always
  pass `title`/`description`/`canonical`/`ogUrl` and a page-specific `ogImage`/`ogImageAlt` (its own
  hero `.webp`; `logo.png` is only the fallback). **Titles and H1s must carry keywords, not bare
  labels** ("Web Design Services in Sandusky, OH"), title + `| Stone Dragon Media` under ~65 chars.
- **Every marketing page carries JSON-LD**: `BreadcrumbList` from `BaseLayout`'s `breadcrumb` prop
  (its optional `breadcrumbParent` makes that trail three-level for pages under a hub, like the
  service subpages), `Organization`/`LocalBusiness` on `index`, plus a per-page `Service`/
  `CollectionPage`/`SoftwareApplication`/`AboutPage`/`ContactPage`. Keep `areaServed` identical to the
  visible "Areas We Serve" list — both render from `src/lib/service-area.ts`. No street address anywhere (home-based business) — city/state only.
- **Owned publications and products:** Firelands Current is owned and operated by Stone Dragon Media, LLC. It appears on `/work` and `/products` alongside Tagstash; describe its shipped news, events, and community features. Chomp Chomp Panic! appears in `/products`' Upcoming Products section as a kaiju game currently in development; do not imply it has launched. The products page uses `CollectionPage` with `WebSite` (Firelands Current), `SoftwareApplication` (Tagstash), and `VideoGame` (Chomp Chomp Panic!) entries. Portfolio screenshots live in `public/work/`; game title artwork lives in `public/products/`.
- **No FAQ section, deliberately** — a prior one duplicated content above it and was removed. If
  revisited, only answer things not covered elsewhere, and only with the Q&A visibly on the page.
- **`src/lib/services.ts`** is the single source of truth for the service catalogue: four categories,
  the two services in each, their copy, icons, and anchor ids. It feeds the homepage `#services`
  cards, the `/services` hub, the `[category].astro` subpages, all of their JSON-LD, the header
  dropdown, and `/sitemap`. Anchor ids are linked as `/services/<slug>/#<service-id>` from `/`
  (generated) and from `/about` (hand-written) — renaming means updating `/about`.
- **`src/lib/work.ts`** is the single source of truth for the portfolio: each project's `/work` grid
  card, its `/work/<slug>/` case study (copy, "at a glance" facts, gallery, linked services), and the
  JSON-LD on both (`CollectionPage` on `/work`; `WebPage` about the project's `WebSite`/`WebApplication`
  on each case study), plus the `/sitemap` entries. Its ordered `featuredWork` list feeds the Recent
  work block on `/` and `/services/` (`src/components/FeaturedWork.astro`): the first project leads at
  full width with its `cardSummary`, the rest are tiles with their `shotDesc`. Unknown
  featured slugs fail the build. Slugs double as `/work` card anchor ids and are linked from `/`,
  `/services`, and `/products` — renaming means updating those. A project's
  `services` reference `src/lib/services.ts` by category slug and service id; a stale reference fails
  the build. Screenshots are `public/work/<project>.webp` (grid thumbnail, case-study lead, and
  `og:image`) and `<project>-<page>.webp` (gallery), all 1180×615. Raw captures go in the project
  library's `portfolio/<date>/`.
- **`src/lib/service-area.ts`** is the single source of truth for service coverage: `inPersonCities`
  (the authorized in-person ring) feeds the homepage "Areas We Serve" list, the homepage
  `LocalBusiness`/`Organization` `areaServed`, and every `Service` `areaServed` on
  `/services/<category>/`. `remoteCoverage` (Columbus/Akron/Canton/Lima plus anywhere in the US) is
  visible copy only and never goes in `areaServed`. The Toledo-to-Cleveland sentences on the
  services hub and `/about` are hand-written prose; keep them consistent with this file.
- **`src/lib/social.ts`** is the single source of truth for social profile URLs, feeding
  `SocialLinks.astro` and the homepage JSON-LD `sameAs`. The Google Business Profile is the canonical
  `maps?cid=` URL, never a `share.google`/`maps.app.goo.gl` redirect; never add a guessed URL. Brand
  icons come from `@iconify-json/simple-icons`, not `lucide` — check aspect ratio first, several are
  illegible wordmarks (Nextdoor's square glyph is vendored at `src/icons/nextdoor.svg`).
- `/sitemap-index.xml` is generated entirely by `@astrojs/sitemap`, filtered in `astro.config.mjs`
  (excludes thank-you/login/dashboard/admin/api) — no hand-maintained duplicate. Its `serialize` stamps
  `<lastmod>` from the last git commit touching the page's source file (plus `services.ts` for
  `/` and `/services/*`, and `work.ts` for `/`, `/services/`, and `/work/*`); a new marketing page outside `src/pages/<route>.astro` needs a case in
  `sourceFilesFor()`. A shallow clone skips `lastmod` rather than guess; the `prebuild` script (`scripts/unshallow.mjs`) unshallows Workers Builds' clone first so production still gets it. `/sitemap` is a
  separate human-facing HTML page with its own `pages` array; update it when a marketing page changes.
- **Slashless marketing URLs get a permanent 308.** Workers static assets answer `/about` with a 307
  to `/about/` by default, so the `permanentSlashRedirects` integration in `astro.config.mjs` writes
  `dist/client/_redirects` (`/about /about/ 308`, one rule per emitted prerendered non-root page) in
  `astro:build:done`. A new prerendered marketing page is covered automatically — don't add a
  `public/_redirects` or a hand-kept list (the integration appends to one if present). It runs in the
  static-assets layer, so `astro dev` doesn't show it; check the built Worker. Unknown paths have no
  rule and stay true 404s. The rules are method-agnostic, so a POST to a slashless page also gets the
  308. `scripts/test-slash-redirects.mjs` pins all of this.
- `noindex, nofollow`: `404`, `thank-you`, `login`, `admin/setup`, and everything under
  `AdminLayout`/`DashboardLayout`. `/privacy-policy` is intentionally indexable. Every real page,
  `404` included, renders `<SiteHeader />` and `<SiteFooter />`.

## Page conventions

Marketing pages (`about`/`services`/`products`/`work`/`contact`) share one shape: `Icon`/`SiteHeader`/
`SiteFooter`/`PageHero`/`BaseLayout` imports → `prerender = true` → `<BaseLayout>` with `title`/
`description`/`canonical`/`ogUrl` → `<Fragment slot="head"><style>` with that page's layout CSS →
`<SiteHeader active="…" />`, then `<main id="main-content">` holding `<PageHero>`, a `.page` column,
and optionally a full-bleed `.band` → then a **sibling** `<div class="footer-wrap">` + `<SiteFooter />`.

**`PageHero` renders the page's only `<h1>`** (plus the breadcrumb trail on subpages, from its
`crumbs` prop — Home is added automatically), so a page using it must not add another. Its default
slot is the hero's button row. The shared building blocks — `.page`, `.section`/`.section-title`,
`.lead`, `.card` (chamfered corner), `.card-link`, `.shot` (portfolio
screenshot tile), `.band`/`.cta-band` — live in `public/universal.css`; a page's own `<style>` only
holds its grid/layout rules. Don't re-skin those blocks per page.

The service category pages and the work case studies are the exceptions to "a page per file": a
single `src/pages/services/[category].astro` with `getStaticPaths()` over `serviceCategories`, and a
single `src/pages/work/[slug].astro` over `workProjects`, so each shape — CSS block included — is
written once. Adding a category = one entry in `src/lib/services.ts`; adding a project = one entry in
`src/lib/work.ts` plus its screenshots.

**The footer must stay outside `<main>`** — `<footer>` only gets the `contentinfo` role when not
nested in `main`/`article`/`aside`/`section`; `.page`/`.wrapper` carries no bottom padding so
`.footer-wrap` can carry it. `SocialLinks.astro` renders a `<ul>`, not a `<nav>` (it appears twice per
page — two identically labelled nav landmarks is a duplicate-landmark failure); its CSS is scoped
through `li` (`.social-links li a`) since `.site-footer a`/`:hover` would otherwise win on specificity.

`public/universal.css` holds the global tokens, typography, resets, the shared blocks above, and the
header/footer/button rules — site-wide changes go there, one-page changes in that page's `<style>`.
The marketing palette (`--slate`, `--stone`, `--stone-face`, `--seam`, `--lake`, `--mist`) comes from
the logo's faceted slate stone. BaseLayout renders `<body class="site">`, and `.site` remaps the older
portal tokens (`--ink`, `--brand`, `--surface`, …) onto that palette, so the portal keeps its own look.
The page background is a solid `--stone`; `--ink-soft` and `--lake` both clear 4.5:1 on it and on
`--stone-face` cards. The facet — `--cut` on card corners, `--cleave` on the hero's bottom edge and a
band's top edge — is the site's one decorative device; keep it to those. Body copy links are styled by
`.page p a`/`.page li a` (not `.button`/nav).

**Cards are for sets of real items** (service categories, portfolio entries), not for every section:
pricing on `/services/` is a `<dl>`, the case-study services are a plain list, and `/about`'s aside shows
the two products we run (screenshots) rather than fact cards. Cards carry no icon watermark.
**Headings (`h1`–`h3`, including the `h1` strings in `services.ts`/`work.ts`) are sentence case**;
nav items and button labels stay Title Case. Page `<title>`s are SEO strings and keep their own casing.

**Fonts:** marketing headings (`h1`–`h3`) use Schibsted Grotesk bold (`--font-display`) and
everything else uses Archivo at normal width (`--font`), both linked in `BaseLayout`
and loaded with only the axes in use (Archivo `wdth` 87.5–100 for the breadcrumb, `wght` 400–700);
the portal layouts link Sora + Outfit themselves. `universal.css` has no
`@import`.

`SiteHeader`'s `active` prop drives nav highlighting — extend its type union for any new route. It
opens with a utility bar (phone + city + `SocialLinks`) above the logo/nav row, ends with a
visually-separated **Client Login** link, collapses to a hamburger at `max-width: 920px` (where a compact **Start a Project** button sits beside it on every page but `/contact/`, replacing the homepage panel's `showCta` copy, and `.utility-social` is hidden below 640px), and renders
the page's first element — a skip-to-`#main-content` link, so every `<main>` must keep that id.
Services is the only nav item with a submenu: `SiteHeader` handles desktop hover/focus and chevron
click/tap through one `aria-expanded` state, which controls dropdown visibility and chevron rotation.
Escape dismisses it without hover/focus reopening it; keyboard focus returns to the chevron. On the
stacked mobile nav only the chevron opens it; closing the main nav or changing breakpoint resets it.
The chevron target is at least 32px square on desktop and 44px square on mobile.
**`.site-head` is a stacking context** (`position` + `z-index`), so the `z-index` lifting
the services dropdown over the page's `PageHero` sits on `.site-head`, not on `.nav-dropdown`.

Portal layouts use `body.portal` and the same `portal-shell`/`portal-sidebar`/`portal-nav`/`portal-main`/`portal-header` classes. The portal component rules both share (shell, cards, tables, forms, buttons, badges, notices, threads, kanban) and the reflow rules live in `public/universal.css`, scoped with `:where(.portal)` so they stay single-class and a page's scoped `<style>` still overrides them. Each layout's `<style is:global>` holds only its own rules: admin nav icons, `.btn-danger`, kanban drag and `.modal*` in `AdminLayout`, and the impersonation banner and `.btn[disabled]` in `DashboardLayout`. Put a portal style fix in `universal.css` once, not in both layouts. Narrow screens stack the sidebar/forms; data tables stay in named, keyboard-focusable `.table-scroll` regions. Keep table scrolling contained and ordinary controls within the viewport.

## Code style

**Mutation parsing:** Middleware bounds actual streamed bytes (64 KiB URL-encoded forms; 8 KiB lane JSON), rejects multipart/file parts, and limits unique field count and lengths before route hashing/storage. New POST routes must use `readForm(context)`/`readJson(context)` from `src/lib/request-body.ts`, since the original request is already consumed. Passwords allow 1,024 Unicode code points; other string fields default to 4,096. Adjust named field caps deliberately when adding a route.

**Runtime validation:** Add each form mutation to `src/lib/mutation-validation.ts`'s writable-field allowlist. It checks UUIDs, email shape, enums, actual calendar dates, string caps and parent chains for authenticated admins before route work. Client ownership checks stay in the route guards. Invoice amounts use exact decimal cents (no exponent/rounding/unsafe integer); time amounts resolve to positive safe-integer minutes. Do not rely on TypeScript casts or a D1 CHECK failure to validate input.

**Password policy:** Setup and self-service password changes share `src/lib/password-policy.ts`: 15–1,024 NFC-normalized Unicode code points and local whole-password blocklist screening (see `docs/password-blocklist.md`). Keep accessible hints in step. New `pbkdf2-nfc` hashes normalize input; legacy `pbkdf2` hashes verify exact input. Do not normalize legacy login input globally, trim passwords, add composition rules, or send passwords to a lookup service.

No linter or formatter; conventions differ by directory. **Match the file you're editing:**

| Path | Line endings | Indent |
|---|---|---|
| `src/components/*.astro`, `public/universal.css` | CRLF | tabs |
| `src/layouts/*.astro` | CRLF | 2 spaces |
| `src/pages/**`, `src/lib/*.ts` | LF | 2 spaces |
| `*.md` | LF | — |

**In client `<script>` blocks, avoid `document.querySelector<HTMLSelectElement>(...)`** (or any DOM
subtype besides `HTMLElement`) — `worker-configuration.d.ts`'s global `Element` (HTMLRewriter) merges
with the DOM lib's and breaks querySelector's generic constraint, red-squiggling every
`HTMLXxxElement` call (fails `astro check`, not `build`). Use `... as HTMLSelectElement | null`.

## Images

Compress/resize with `sharp` (transitive Astro dependency at `node_modules/sharp` — don't add it to
`package.json`) before committing. Hero/portfolio shots: `.webp` quality ~80–85. Logo/favicon:
palette-compressed `.png` (lossy WebP blurs flat-color edges). Target well under 200 KB per hero image
and 100 KB per logo/favicon — this site had a real page-speed problem from multi-MB PNGs. Portfolio
thumbnails in `public/work/` are 1180×615 WebP, ~30–40 KB. New `<img>` tags need real descriptive
`alt`. Originals and design files live in the project library's `assets/`, not this repo.

## Business content — don't invent it

Pricing, phone number, portfolio claims, and business details come from the business owner, not
assumptions. Base client-work claims on what actually shipped, not what a typical site would have.
**Case studies (`src/lib/work.ts`)** are written from each project's own repo (README, data files,
commit history — all under `C:\Users\JD\source\`), not from the live site's marketing copy. Per the
owner (2026-10-13): describe the JD Musick, Simon Rook, Dorian Black, and Pneumaris work without
claiming either way whether they are outside clients — no "the client asked" framing, no client
quotes — and include no results, metrics, or testimonials until the owner supplies them. Don't
describe features a repo marks as placeholder, unconfirmed, or not yet activated. Refer to the
artists and authors by name, not by a guessed pronoun.
**Service-area cities are an exception (2026-08-15)** — the owner authorized adding cities that help
local SEO without asking, but the "Areas We Serve" list/`areaServed` JSON-LD covers only the in-person
ring (~1 hour from Sandusky); farther cities go in the following sentence, named as remote. Don't move
Columbus/Akron/Canton/Lima back into the in-person list — removed for overclaiming the radius.
Edit the city list only in `src/lib/service-area.ts`.

Contact-form keys (Web3Forms `access_key`, hCaptcha `sitekey`) are inlined in `contact.astro` — don't
copy them into docs or new files. The form's optional "What do you need help with?" select is
generated from `src/lib/services.ts` (value = category name, `data-slug` = slug); each
`/services/<category>/` CTA links to `/contact/?service=<slug>`, and a client script preselects only
an exact `data-slug` match. The submit handler builds its payload field by field, so a new field
must be added there too. `/privacy-policy` covers both the marketing form/analytics and
client portal account data in D1 — if either half changes (new third-party service, new data
collected, changed retention), update the policy and its effective date together.

## License

This code is public for transparency and reference only — no commercial use. See `LICENSE.md`. Don't
add an OSS license badge, contribution guide, or anything implying this project accepts contributions.
