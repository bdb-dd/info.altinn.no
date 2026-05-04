# Adopt headless preview on altinn-infoportal

Bring CMS draft preview to altinn so editors can preview unpublished content before publishing. Mirrors the existing kinorge pattern: backoffice "Preview" button → Umbraco builds a signed frontend URL via `Kjac.HeadlessPreview` → the Astro frontend detects the preview flag, bypasses edge cache, fetches drafts from the Delivery API, and renders with a `PreviewBanner` overlay.

Source-of-truth reference (already working): `apps/umbraco-kinorge/Composers/HeadlessPreviewUrlProvider.cs`, `apps/astro-kinorge/src/middleware.ts`, `apps/astro-kinorge/src/components/shared/PreviewBanner.astro`, `apps/astro-kinorge/src/pages/api/exit-preview.ts`.

Current state on altinn — verified via `MIGRATION_PLAN.md` Task 4 follow-ups + dev-stack inspection on 2026-05-04:
- `astro-infoportal` has **zero** preview wiring: no `src/middleware.ts`, no `PreviewBanner`, no `/api/exit-preview`, no `isPreview` plumbing on any page, none of the 7 wrappers in `src/api/umbraco/client.ts` accept a preview flag.
- `umbraco-infoportal` has **no** `Kjac.HeadlessPreview` package reference and no `IDocumentPreviewService` — backoffice "Preview" button has no URL provider to call.
- Cloudflare Worker stack reached parity with kinorge in Task 4 (adapter, env access, wrangler config). That's the runtime substrate; this plan is the application-layer feature on top.

---

## Status

| # | Task | State |
|---|---|---|
| 1 | Add `Kjac.HeadlessPreview` + altinn `IDocumentPreviewService` to `umbraco-infoportal` | pending |
| 2 | Author `apps/astro-infoportal/src/middleware.ts` (cache-control + CSP frame-ancestors + **secret validation from day one**) | pending |
| 3 | Add `PreviewBanner.astro` + `pages/api/exit-preview.ts` to astro-infoportal | pending |
| 4 | Plumb `isPreview` through `index.astro`, `[...slug].astro`, and the 7 client wrappers in `src/api/umbraco/client.ts` | pending |
| 5 | Wire `PREVIEW_SECRET` (and confirm `UMBRACO_API_KEY`) per env in `.dev.vars` template + `wrangler secret put` for `at22`/`at23`/`tt02`/`prod` | pending |
| 6 | Coordinate Entra app reply-URL whitelist + CMS `BackOfficeHost` per env so the preview iframe loads in the backoffice | pending |
| 7 | Backport secret validation to kinorge middleware (close the pre-existing gap) | pending |

---

## Locked-in decisions

| Decision | Reason |
|---|---|
| Per-app `IDocumentPreviewService`, not extracted to `Portals.Umbraco.Shared.HeadlessPreview` | The content-type → URL mapping is by definition app-specific; the `Kjac.HeadlessPreview` NuGet package is the actual shared substrate. Extracting a sub-csproj for two ~50-line composers is over-engineering. Revisit only if a third portal lands. |
| Validate `?secret=` against `PREVIEW_SECRET` in altinn middleware from day one | The kinorge middleware skips this — anyone hitting `?preview=1` on a public URL gets `preview=true` forwarded to the Delivery API with the Worker's `UMBRACO_API_KEY`, returning drafts. Information disclosure. Don't replicate the bug; backport the fix to kinorge as Task 7. |
| Move `Cache-Control` setting from per-page (`Astro.response.headers.set(...)` + `pageCacheControl(hostname)`) entirely into middleware | Symmetry with kinorge, single place to reason about caching, and middleware is the only layer that sees both preview state and response together. Per-hostname logic from `pageCacheControl` ports cleanly into the middleware. |
| Cookie + query both set preview state; cookie persists across navigation | Editors click Preview once on item A, then navigate to item B inside the iframe — cookie keeps preview alive across links. Matches kinorge. |
| CSP `frame-ancestors` per-env, allowlist per-env CMS hostnames + localhost dev origins | Backoffice preview iframe only works if the frontend lets the CMS embed it. altinn has 4 envs (at22/at23/tt02/prod) so allowlist is per-env. |

---

## Out of scope / explicit non-changes

| Item | Why |
|---|---|
| `Portals.Umbraco.Shared.HeadlessPreview` sub-csproj | See locked-in decision above. |
| Search pages (`sok.astro`, `nn/sok.astro`, `en/search.astro`) | Search results derive from index, not directly from Delivery API per-item; preview semantics don't apply. |
| `/api/*` routes and asset paths | Already short-circuited in `[...slug].astro` (lines 21–34); no preview behavior needed. |
| `oldportal` proxy path (`shouldFetchFromOldPortal`) | Content comes from the legacy portal, not Umbraco. No preview integration needed for legacy proxy paths. |
| Dark-mode preview snapshot tests | astro-infoportal doesn't have a dark-mode toggle (see Task 4 follow-up); not blocking preview. |
| Kinorge feature parity beyond preview | This plan is preview-only. Don't drift into broader frontend reconciliation. |

---

## Pre-existing concerns (revisit but not blocking)

- **`appsettings.Production.json:BackOfficeHost`** is hard-coded to `https://infoportal.at22.dis-core.altinn.cloud` (line near top). That's at22-specific in a file named `Production`. Either rename the section per-env via `appsettings.{Env}.json` overrides or set it via env var in deploy config. Preview iframe URL derives from this in some Umbraco flows.
- **`UMBRACO_API_URL` default fallback** in `apps/astro-infoportal/src/api/umbraco/client.ts:5` falls back to at22 (`infoportal.at22.dis-core.altinn.cloud`) when env is missing. Preview behavior in dev depends on this — confirm the per-env wrangler vars are truly always set, or move to throwing on missing config.
- **No middleware exists today on altinn** — adding one introduces a request-path hot loop on every Worker invocation. Validate the middleware doesn't materially regress p95 latency.

---

## Tasks — detailed

### Task 1 — Add `Kjac.HeadlessPreview` + altinn `IDocumentPreviewService` to `umbraco-infoportal`

**Sub-steps:**
1. Add `<PackageReference Include="Kjac.HeadlessPreview" Version="3.0.0" />` to `apps/umbraco-infoportal/umbraco-infoportal.csproj` (match the version pinned by kinorge — see `apps/umbraco-kinorge/KiNorge.Cms.csproj:11`).
2. Create `apps/umbraco-infoportal/Composers/HeadlessPreviewUrlProvider.cs` (new `Composers/` folder if absent) with:
   - `IComposer` registering `IDocumentPreviewService` as `Unique`.
   - `IDocumentPreviewService` impl reading `HeadlessPreview:FrontendUrl` and `HeadlessPreview:PreviewSecret` from `IConfiguration`.
   - Content-type → path map (this is the app-specific bit). Initial mapping based on uSync `apps/umbraco-infoportal/uSync/v17/ContentTypes/`:
     - `startPage` → `/`
     - `themepage` → `/{slug}` (need to confirm whether altinn slugs are flat or nested — check `[...slug].astro` resolution)
     - `themecontainerpage` → `/{slug}`
     - `sectionpage` → `/{parentSlug}/{slug}` (composite path — verify against actual content tree)
     - `sectionarticlepage` → same composite shape
     - `newsarchive` / `newsarchivepage` → `/aktuelt` (or whatever altinn's news index path is — verify in code)
     - `newsarticlepage` → `/aktuelt/{slug}`
     - Anything else (`innholdsmappe`, `*block*`, `*element*`) → return `Info` "preview not available" message; these are structural, not page-rendered.
   - Return `DocumentPreviewUrlInfo { PreviewUrl = $"{frontendUrl}{path}?preview=true&secret={previewSecret}" }`.
3. Add `HeadlessPreview` section to `appsettings.json` (empty placeholders) and `appsettings.Development.json` (real local values: `FrontendUrl: http://localhost:4321`, generated `PreviewSecret`).
4. `appsettings.Production.json` adds the section with `FrontendUrl` placeholder and `PreviewSecret` to be supplied via env var or Key Vault per env.
5. `dotnet build apps/umbraco-infoportal` — clean.

**Watch-outs:**
- Path resolution for nested content types: `[...slug].astro` uses `Astro.url.pathname` directly as the Delivery API path. The composer needs to produce paths that match what the Astro route actually fetches. Check by walking the content tree in a running CMS and comparing `IContent.Url(culture)` against `Astro.url.pathname` patterns.
- altinn supports multiple cultures (`nb`, `nn`, `en`) — preview URL should respect culture. `IDocumentPreviewService.PreviewUrlInfoAsync(IContent content, string? culture, string? segment)` receives `culture`. Pass through to URL: `/{culture}/{path}` for non-default cultures (kinorge doesn't bother because it's nb-only). Verify against altinn's URL routing — locale prefix is `/en/`, `/nn/`, default-no-prefix for `nb`.
- `IContent.Url()` may return null on draft items — fall back to constructing from `slug` field manually if so (kinorge does this).

**Files changed:**
- `apps/umbraco-infoportal/umbraco-infoportal.csproj` (+ PackageReference)
- `apps/umbraco-infoportal/Composers/HeadlessPreviewUrlProvider.cs` (new)
- `apps/umbraco-infoportal/appsettings.json` (+ HeadlessPreview section)
- `apps/umbraco-infoportal/appsettings.Development.json` (+ HeadlessPreview with local values)
- `apps/umbraco-infoportal/appsettings.Production.json` (+ HeadlessPreview placeholder)

---

### Task 2 — Author `apps/astro-infoportal/src/middleware.ts`

**Sub-steps:**
1. Create `src/middleware.ts` modeled on `apps/astro-kinorge/src/middleware.ts:1–154`. Differences from kinorge:
   - **No coming-soon wall** (kinorge-specific).
   - **No `/admin-tilgang` / `/status`** routes (kinorge-specific).
   - **Validate `?secret=` against `env.PREVIEW_SECRET`**: `isPreview = (url.searchParams.get('preview') !== null && url.searchParams.get('secret') === env.PREVIEW_SECRET) || cookies.has('preview')`. If query has `preview` but secret mismatches, do NOT set the preview cookie and do NOT bypass cache.
   - When `?preview=true&secret=<valid>` matches, **set the `preview` cookie** (HttpOnly, SameSite=Lax, ~30 min TTL) so subsequent navigation inside the iframe stays in preview without needing the secret again.
   - **CSP `frame-ancestors`** lists altinn-specific origins:
     - `https://infoportal.at22.dis-core.altinn.cloud`
     - `https://infoportal.at23.dis-core.altinn.cloud`
     - `https://infoportal.tt02.dis-core.altinn.cloud` (verify hostname)
     - `https://infoportal.prod.dis-core.altinn.cloud`
     - `http://localhost:5000` and `https://localhost:44391` for dev
   - **Cache-Control logic** ports `pageCacheControl(hostname)` from `@constants/cache` (today set per-page in `index.astro:43` and `[...slug].astro`). Read the existing function, mirror its hostname-based branching in middleware. Preview / API / 4xx-5xx skip caching.
2. Confirm middleware reads `import { env } from 'cloudflare:workers'` for `PREVIEW_SECRET` — same import pattern Task 4 standardized.
3. Remove the per-page `Astro.response.headers.set("Cache-Control", pageCacheControl(...))` calls in `index.astro:43` and `[...slug].astro` (find via grep) once middleware owns it. Run `pnpm build` and the Playwright suite from Task 5 to confirm nothing regresses.

**Watch-outs:**
- Astro middleware runs on every request, including 404s and assets. Filter `/api/*`, `/_astro/*`, asset path patterns before doing real work.
- `pageCacheControl(hostname)` may have logic that depends on per-page state (e.g., draft articles cache shorter) — verify by reading the function before lifting it.
- Cloudflare's edge cache keys on the full URL including query string. `?preview=true&secret=...` is naturally uncacheable, but `?preview=1` (no secret) becomes a cache key all on its own — middleware should set `Cache-Control: private, no-store` on the *failed* preview attempt too, otherwise we accumulate junk cache entries.
- `Astro.cookies.set` needs `secure: true` in prod; allow HTTP-only cookie in localhost dev.

**Files changed:**
- `apps/astro-infoportal/src/middleware.ts` (new)
- `apps/astro-infoportal/src/pages/index.astro` (remove inline Cache-Control)
- `apps/astro-infoportal/src/pages/[...slug].astro` (remove inline Cache-Control if present)
- Possibly `apps/astro-infoportal/src/constants/cache.ts` (refactor pageCacheControl signature for middleware consumption)

---

### Task 3 — Add `PreviewBanner.astro` + `pages/api/exit-preview.ts`

**Sub-steps:**
1. Port `apps/astro-kinorge/src/components/shared/PreviewBanner.astro` to `apps/astro-infoportal/src/components/shared/PreviewBanner.astro`. Adjust:
   - Markup uses altinn-components / Designsystemet primitives (kinorge's banner uses bare HTML).
   - Norwegian/Bokmål default copy is fine; consider locale-aware variant if banner content needs translation.
2. Render conditionally in `apps/astro-infoportal/src/layouts/AstroSiteLayout.astro` (the layout used by index.astro and [...slug].astro): `{(Astro.url.searchParams.has('preview') || Astro.cookies.has('preview')) && <PreviewBanner />}`.
3. Port `apps/astro-kinorge/src/pages/api/exit-preview.ts` verbatim to `apps/astro-infoportal/src/pages/api/exit-preview.ts` — clears preview cookie, redirects to referrer.

**Watch-outs:**
- altinn's existing layout already sets `Cache-Control` and may set CSP via meta tags. Reconcile with middleware-set headers; HTTP headers win over `<meta http-equiv>` in modern browsers but order of operations matters for testability.

**Files changed:**
- `apps/astro-infoportal/src/components/shared/PreviewBanner.astro` (new)
- `apps/astro-infoportal/src/pages/api/exit-preview.ts` (new)
- `apps/astro-infoportal/src/layouts/AstroSiteLayout.astro` (conditional `<PreviewBanner />` render)

---

### Task 4 — Plumb `isPreview` through pages and the 7 client wrappers

**Sub-steps:**
1. Extend each function in `apps/astro-infoportal/src/api/umbraco/client.ts` with an optional `preview?: boolean` param. The underlying `@portals/umbraco-client` already accepts it (verified at `packages/umbraco-client/src/client.ts:25,52,76`). Keep existing call sites intact — `preview` is optional, defaults to undefined/false. The 7 functions: `fetchUmbracoContent`, `fetchUmbracoChildren`, `fetchUmbracoChildrenInEditorOrder`, `fetchUmbracoContentList`, `fetchUmbracoAncestors`, `fetchUmbracoStartPage`, `fetchUmbracoRelated`.
2. In `index.astro`: read `isPreview = Astro.url.searchParams.has('preview') || !!Astro.cookies.get('preview')?.value` (after middleware has validated the secret), pass `{ preview: isPreview }` into `fetchUmbracoContent(umbracoPath, locale, { preview: isPreview })`.
3. In `[...slug].astro`: same plumbing for `fetchUmbracoContent` and `fetchUmbracoStartPage`. Note that `[...slug].astro` makes parallel `Promise.allSettled` calls — both should respect preview state.
4. Audit `apps/astro-infoportal/src/transformers/` and `src/api/` for other Delivery API call sites (e.g., menu fetches, related articles). If they read content that an editor would want to preview, plumb `preview` through. Otherwise leave as published.
5. **Decision: `fetchUmbracoStartPage` needs preview support.** When previewing a draft start page, the layout would otherwise still show published nav. Pass `isPreview` to it.

**Watch-outs:**
- The parameter add is non-breaking but the call sites still need explicit forwarding. `~30 callers across src/transformers/ and src/pages/` per Task 7 — most don't need preview, only the ones called from page-rendering code on routes that support preview.
- TypeScript will flag unused parameters if a caller doesn't pass preview but the wrapper signature changes incompatibly. Use optional positional parameter or named-options object — prefer the named-options object for forward compatibility (matches the upstream `@portals/umbraco-client` style).
- `fetchUmbracoStartPage` currently catches all errors and returns null (per Task 7 behavior change). Preserve that. A draft start page that throws should still render with fallback nav.

**Files changed:**
- `apps/astro-infoportal/src/api/umbraco/client.ts` (extend 7 wrappers)
- `apps/astro-infoportal/src/pages/index.astro` (pass preview)
- `apps/astro-infoportal/src/pages/[...slug].astro` (pass preview)
- Other call sites in `src/transformers/` and `src/api/` as audit dictates

---

### Task 5 — Wire env vars / wrangler secrets per env

**Sub-steps:**
1. Update `apps/astro-infoportal/.env.example` (or create if missing — kinorge has one): document `PREVIEW_SECRET`, confirm `UMBRACO_API_KEY` is documented (used by `@portals/umbraco-client` when `preview: true`).
2. Add a developer `.dev.vars` template comment block (gitignored — see Task 4 follow-up). Per-developer setup runs `pnpm dev` against either local CMS or a named Azure dev env.
3. Per-env secret rollout:
   - `wrangler secret put PREVIEW_SECRET --env at22`
   - same for `at23`, `tt02`, `prod`
   - Generate a strong random per env (don't reuse the kinorge value).
4. Confirm `UMBRACO_API_KEY` is already set per env. If not, add it.
5. `appsettings.Production.json` for the CMS must read `HeadlessPreview:PreviewSecret` from a matching source (env var or Key Vault), and the value MUST match what's in the corresponding wrangler env. Mismatch = preview fails silently because secret validation rejects.

**Watch-outs:**
- The CMS `HeadlessPreview:FrontendUrl` per env points at the *frontend* URL, not the CMS. So `at22` CMS → `FrontendUrl: https://info.at22.altinn.info` (or whichever public hostname is the canonical one for that env per `wrangler.jsonc`).
- 4 envs × 2 secrets to set = 8 distinct secrets. Track in deploy runbook.

**Files changed:**
- `apps/astro-infoportal/.env.example` (new or updated)
- Deploy runbook entry for per-env secrets (location TBD — probably `infrastructure/altinn-portaler-{test,prod}/README.md` or a new `infrastructure/PREVIEW_SECRETS.md`)

---

### Task 6 — Coordinate Entra app reply-URL + CMS `BackOfficeHost`

**Sub-steps:**
1. Per-env `BackOfficeHost` in CMS appsettings — pull out of the hard-coded at22 value (see Pre-existing concerns). Set via env var per env.
2. Confirm Entra ID app registration's reply URLs include all environments where preview will be tested (the iframe loads in the editor's authenticated session, so backoffice OIDC must complete).
3. Verify the preview iframe loads in each env after first deploy:
   - Open backoffice on at22 CMS, open a content item, click Preview, confirm the frontend renders inside the iframe with `PreviewBanner` visible.
   - Same on at23, tt02, prod.

**Watch-outs:**
- This is deploy-coordination, not code. Schedule with whoever owns Entra app registration and Container App env config.
- Preview won't work on prod until DNS/Worker route + secrets are all live. Don't promote the feature until end-to-end smoke passes per env.

---

### Task 7 — Backport secret validation to kinorge middleware

**Sub-steps:**
1. Apply the same `secret` validation pattern from Task 2 to `apps/astro-kinorge/src/middleware.ts:93–94`.
2. Confirm `PREVIEW_SECRET` is set in kinorge's `test` and `prod` wrangler envs — generate via `wrangler secret put` if not already there.
3. Confirm CMS `HeadlessPreview:PreviewSecret` matches per env (kinorge already has this in `appsettings.Development.json:30` for local; verify prod has it too).

**Watch-outs:**
- Kinorge's middleware checks `url.searchParams.has('preview') || cookies.has('preview')` — flipping this to require secret-validation introduces a brief window where any in-flight editor preview links break. Coordinate the rollout: deploy CMS first (it generates valid `?secret=` URLs), then deploy frontend with secret enforcement.

---

## Dependency graph

```
Task 1 (CMS provider) ──┐
                         ├──→ Task 6 (env coordination, deploy)
Task 2 (middleware) ────┤
Task 3 (banner + exit) ─┤
Task 4 (page plumbing) ─┘
                         │
Task 5 (env vars/secrets) ─→ Task 6

Task 7 (kinorge backport) — independent, do after Task 2 lands and pattern is proven.
```

Tasks 1–4 are independent code changes; can be done in parallel by different contributors. Tasks 5–6 are deploy-side and unblock end-to-end smoke. Task 7 is a follow-up scoped against this plan's changes, not part of altinn rollout.

---

## Standard verification commands

```bash
cd /Users/bdbrodie/dev/portals/info-altinn-no

# CMS build (Task 1)
cd apps/umbraco-infoportal && dotnet build && cd ../..

# Frontend build (Tasks 2–4)
pnpm --filter astro-infoportal build

# Frontend Playwright smoke (Task 5 baselines from MIGRATION_PLAN.md)
cd apps/astro-infoportal && pnpm test:e2e

# Local end-to-end smoke (mirrors the kinorge verification done on 2026-05-04):
# 1. Boot CMS in Development mode (creates SQLite + uSync schema):
cd apps/umbraco-infoportal && ASPNETCORE_ENVIRONMENT=Development dotnet run --no-launch-profile --urls "http://localhost:5000"
# 2. Boot frontend with .dev.vars pointing UMBRACO_API_URL at localhost:5000 + UMBRACO_API_KEY + PREVIEW_SECRET:
cd apps/astro-infoportal && pnpm dev
# 3. Probe baseline + preview shape (substitute a real content path):
curl -D - -o /dev/null "http://localhost:4321/some-page"                                  # public, s-maxage=...
curl -D - -o /dev/null "http://localhost:4321/some-page?preview=1"                         # cache-control should NOT bypass — secret missing
curl -D - -o /dev/null "http://localhost:4321/some-page?preview=true&secret=<dev-secret>"  # private, no-store; PreviewBanner in body
```

---

## Reference points (current state, 2026-05-04)

- Kinorge proven working as of 2026-05-04 verification (this session): middleware fires, banner renders, exit-preview redirects, Cache-Control flips. Used as pattern reference.
- Kinorge `Kjac.HeadlessPreview` package version: `3.0.0` — pin altinn to same version.
- Kinorge frontend dev URL for preview: `http://localhost:4321/?preview=true&secret=59cfdda7b9140784c3c80149b5348d81` (dev-only secret from `appsettings.Development.json:30`).
- altinn frontend page count to plumb: 2 main routes (`index.astro`, `[...slug].astro`) + audit of any direct fetchers in `src/transformers/`.
- altinn CMS content types in scope (per `apps/umbraco-infoportal/uSync/v17/ContentTypes/`): `startPage`, `themepage`, `themecontainerpage`, `sectionpage`, `sectionarticlepage`, `newsarchive`, `newsarchivepage`, `newsarticlepage`. `*block*` and `*element*` types are structural — return "preview not available" message.

---

## Where to pick up next

Start with Task 1 (CMS) and Task 2 (middleware) in parallel — they don't depend on each other. Task 1 produces preview URLs even before the frontend honors them (verifiable via running the CMS and clicking Preview — it'll generate a URL pointing at a frontend that 404s the preview param, which is a clear "next step" signal). Task 2 produces a frontend that handles the preview shape even before the CMS exists (verifiable via curl-ing a hand-built `?preview=true&secret=...` URL).

Tasks 3–4 land naturally once 2 is in place. Task 5–6 are deploy-side and should not start until Tasks 1–4 are merged + smoke-tested locally end-to-end.

Task 7 (kinorge backport) is independent of the altinn rollout schedule — schedule whenever a kinorge editor isn't actively in a preview session.
