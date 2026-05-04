# Monorepo Migration Plan

Migrate `ki-norge-no` into `info-altinn-no` as a monorepo, share what makes sense, keep each portal independently deployable.

Source repo (read-only reference): `/Users/bdbrodie/dev/portals/ki-norge-no/`
Target repo (this one): `/Users/bdbrodie/dev/portals/info-altinn-no/`

---

## Status

| # | Task | State |
|---|---|---|
| 1 | Convert ki-cms programmatic schema to uSync export | done |
| 2 | Reshape info-altinn into a pnpm workspace | done |
| 3 | Drop ki-norge code into apps/astro-kinorge and apps/umbraco-kinorge | done |
| 4 | Reconcile astro-kinorge tooling with astro-infoportal | done |
| 5 | Add Playwright tests to astro-infoportal | done |
| 6 | Configure Entra ID backoffice auth on umbraco-kinorge | done |
| 7 | Extract packages/umbraco-client | done |
| 8 | Extract packages/ui with shared Astro components | pending |
| 9 | Extract Portals.Umbraco.Shared .NET class library | pending |
| 10 | Migrate umbraco-infoportal from SQLite to Azure SQL | pending |
| 11 | Migrate umbraco-kinorge from SQLite to Azure SQL | pending |

---

## Current repo layout

```
info-altinn-no/
├── apps/
│   ├── astro-infoportal/    Altinn frontend  — Astro 6.1.9, @astrojs/cloudflare, Biome, Storybook
│   ├── astro-kinorge/       KI frontend       — Astro 6.1.9, @astrojs/cloudflare, Biome, Playwright
│   ├── umbraco-infoportal/  Altinn CMS        — .NET 10, Umbraco 17.3.4, uSync 17.0.4, Elasticsearch, Entra ID
│   └── umbraco-kinorge/     KI CMS            — .NET 10, Umbraco 17.3.5, uSync 17.0.4, headless preview, no search
├── Adapters/
│   └── Infoportal.Adapters.Elasticsearch/    .NET class library — Altinn-only currently
├── infrastructure/          Bicep/Terraform — altinn-portaler-prod, altinn-portaler-test, elastic-cloud-org, modules
├── syncroot/                K8s/Kustomize for Elasticsearch — at22, at23, tt02, prod, base
├── docker-compose.yml       umbraco-infoportal local dev
├── package.json             workspace root, packageManager pnpm@9.15.4
├── pnpm-workspace.yaml      packages: ['apps/*']
├── pnpm-lock.yaml           generated
├── .github/workflows/       docker-publish.yaml (builds apps/umbraco-infoportal/Dockerfile)
└── .gitignore               ignores: .claude/, CLAUDE.md, appsettings.Development.json
```

---

## Naming convention (locked)

`{stack}-{portal}` everywhere:

- `astro-infoportal` = Altinn frontend
- `umbraco-infoportal` = Altinn CMS
- `astro-kinorge` = KI frontend
- `umbraco-kinorge` = KI CMS

---

## Locked-in decisions

| Decision | Reason |
|---|---|
| Two CMS instances, not one | Independent deployment is hard requirement; one instance = shared blast radius |
| Two frontends, not one | Block libraries diverge too much (~45 vs ~12 types); shared packages is the right granularity |
| Cloudflare Workers for both frontends | Drop Deno+Docker for astro-kinorge; unify deploy story |
| Entra ID on both CMSes | Replaces ki-cms's seed-user (`admin@ki.norge.no`) as prod auth |
| Azure SQL for both CMSes | Replaces SQLite + Litestream entirely; alintn-cms is the canary, kinorge follows |
| uSync for schema on both | Already done for ki-cms in Task 1; matches altinn-cms |
| pnpm workspace | ki was already pnpm; altinn moves from npm |
| Biome (no ESLint/Prettier) | Altinn already uses it; ki had no linter |
| Playwright on both | ki has serious test coverage (a11y, visual, workflow); altinn had none |
| Astro 6.1.9 | Match altinn; bump ki from 5.16.12 |
| Designsystemet 1.13.3 | Match altinn; bump ki from 1.11.0 |
| Schema management = uSync (no programmatic) | ContentTypeComposer retired in Task 1; uSync is source of truth |

---

## Conscious non-changes (do NOT touch in Phase 0–3 scope)

| Item | Why |
|---|---|
| Litestream pattern | Obsolete once Azure SQL replaces SQLite — drop, don't extract |
| `umbraco-infoportal.csproj` filename / `<RootNamespace>umbraco_infoportal</RootNamespace>` | Renaming touches every C# `using` statement |
| `umbraco-kinorge/KiNorge.Cms.csproj` filename / namespaces | Same — leave alone |
| `astro-infoportal` package.json `name` | Cloudflare Worker identifier; renaming forces deploy-side rename |
| `Adapters/Infoportal.Adapters.Elasticsearch/` location at repo root | Revisit during Task 9 when extracting `Portals.Umbraco.Shared` |
| `apps/umbraco-kinorge/Composers/ContentSeeder.cs.disabled` | Parked; revisit when shared dev DB is in place — likely delete |
| `apps/umbraco-kinorge/uSync/v17/Languages/en-us.config` | Should be `nb-no` eventually; not blocking |
| ki-norge-no's `scripts/`, `CLAUDE.md`, `tests/` (top-level), `docs/`, `dokumentasjon/`, `Sikkerhet/`, `design/`, `Gameplan` | Not copied into monorepo; revisit per-item if useful |

---

## Pre-existing concerns (revisit but not blocking)

- **`apps/umbraco-infoportal/appsettings.Development.json` is tracked.** Predates the monorepo work. Same risk as the kinorge counterpart we untracked in commit `0c8f807`. Decide: leave / `git rm --cached` / scrub from history (force-push needed if pushed).

---

## Tasks 4–11 — detailed

### Task 4 — Reconcile astro-kinorge tooling with astro-infoportal — DONE

**Done:**
- Astro 5.16.12 → 6.1.9, @astrojs/react 4 → 5, react 19.2.3 → 19.2.5.
- `@astrojs/node` → `@astrojs/cloudflare ^13.2.1`. `astro.config.mjs` mirrors astro-infoportal (route excludes, Vite client fix, manualChunks).
- Deleted `deno.json`, `deno.lock`, `Dockerfile`, `.dockerignore`, `wrangler.toml`.
- New `wrangler.jsonc` with `test` (`test-ki.norge.no`) and `prod` (`ki.norge.no`) env slots; Worker names `astro-kinorge-test` / `astro-kinorge-prod`.
- package.json renamed `ki-norge-frontend` → `astro-kinorge`. Scripts: `build`, `dev`, `preview`, `clean`, `wrangler`, `test:e2e*`. Added Biome, wrangler, typescript devDeps.
- `biome.json` copied from astro-infoportal.
- Designsystemet 1.11.0 → 1.13.3.
- Env access in `middleware.ts`, `lib/umbraco.ts`, `pages/api/purge-cache.ts` migrated from `process.env || import.meta.env` to `import { env } from 'cloudflare:workers'`. `pages/api/health.ts` keeps `import.meta.env` for build-time vars (`BUILD_SHA`, `BUILD_DATE`).
- `playwright.config.cjs` webServer command `deno task dev` → `pnpm dev`.
- `.gitignore` adds `.dev.vars`, `playwright-report/`, `test-results/`.
- Visual snapshots regenerated — 66/66 passed across chromium, firefox, webkit, chromium-dark, mobile-chrome, mobile-safari (dark-mode tests skipped, see follow-up).

**Follow-ups (not Task 4 scope):**
- Dark-mode visual tests in `tests/visual.spec.ts` (`Dark mode > homepage in dark mode`, `header in dark mode`) fail because no app code reads `localStorage.theme` and toggles `data-ds-color-mode`. Pre-existing app/test gap.
- `wrangler.jsonc` test-env URLs use the prod CMS as a placeholder — there is no separate test CMS yet. Update when one exists.
- Per-env secrets must be set via `wrangler secret put` before deploy: `CLOUDFLARE_PURGE_TOKEN`, `PURGE_SECRET`, `UMBRACO_API_KEY`, `ADMIN_SECRET`, `CLOUDFLARE_ZONE_ID`.
- Local dev needs `apps/astro-kinorge/.dev.vars` (gitignored). Template: `UMBRACO_URL`, `UMBRACO_PUBLIC_URL`, `LAUNCH_MODE`.
- DNS / Worker route setup for `ki.norge.no` and `test-ki.norge.no` is a deploy-side change — coordinate with whoever owns the ki domain.

---

### Task 5 — Add Playwright tests to astro-infoportal — DONE

**Done:**
- `apps/astro-infoportal/playwright.config.cjs` mirrors astro-kinorge's. Projects: `chromium`, `firefox`, `webkit`, `mobile-chrome`, `mobile-safari` (no `chromium-dark`; altinn has no confirmed dark-mode toggle and kinorge's dark-mode tests are still broken). webServer = `pnpm dev`, baseURL `http://localhost:4321` (overridable via `PLAYWRIGHT_BASE_URL`). Dev server auto-points at at22 Umbraco when no `.dev.vars` is set, so the suite runs without local config but does require network access to `infoportal.at22.dis-core.altinn.cloud`.
- devDeps added: `@playwright/test 1.44.0`, `@axe-core/playwright ^4.10.0`, `@types/node ^22.10.7`.
- Scripts added: `test:e2e`, `test:e2e:ui`, `test:e2e:update` (same shape as astro-kinorge).
- Specs authored under `apps/astro-infoportal/tests/`:
  - `routes.spec.ts` — smoke test for `/`, `/sok`, `/en`, `/en/search`, `/nn`, `/nn/sok`, `/__does_not_exist__`. (No `public/llm.txt` to drive route discovery the way kinorge does — hardcoded list instead.)
  - `accessibility.spec.ts` — axe scans on `/`, `/sok`, `/en`, `/nn`; landmark presence check; alt-text check; `#main-content` SkipLink check (rendered by `SiteLayout.tsx`); keyboard tab-order check.
  - `functional.spec.ts` — title check, locale-root rendering for nb/nn/en, header logo → home, responsive viewport renders.
  - `visual.spec.ts` — full-page snapshots: `/` light, `/sok`, `/en`, `/` at 375px, `/` at 768px. Standalone header/footer snapshots dropped (see Watch-outs).
  - `workflow.spec.ts` — **not authored**. Kinorge's version probes its seeded SQLite CMS directly; altinn-frontend tests should not reach into the CMS. CMS-side workflow testing is a separate concern (umbraco-infoportal).
- Visual baselines generated for chromium-darwin under `tests/visual.spec.ts-snapshots/` (5 PNGs). `tests/` and snapshots are committed; root `.gitignore` already covers `playwright-report/` + `test-results/`.

**Suite status (18 passed / 4 failed):**
- All 4 failures are real, pre-existing a11y violations in altinn UI surfaced by axe — not test bugs:
  - `svg-img-alt` (serious): SVG icon inside `.search-input-button` has `role="img"` but no aria-label/title.
  - `listitem` / list-structure rule: `<ul>` elements containing non-`<li>` children.
- Suite exits 1 on these; CI integration must decide whether to (a) fix the underlying UI, (b) `test.fixme` pending fixes, or (c) gate CI on a subset of specs.

**Follow-ups (not Task 5 scope):**
- Pre-existing a11y debt: address `svg-img-alt` on search-input button and `<ul>` structure violations in altinn UI. Investigate via `pnpm test:e2e tests/accessibility.spec.ts` and the axe output.
- Footer hydration quirk: `<footer>` renders with `visibility: hidden` initially via altinn-components' Layout. Tests use DOM-presence (`.count() >= 1`) instead of `toBeVisible()` to work around it. Worth investigating whether this is intentional in altinn-components.
- Standalone header/footer visual snapshots dropped — Playwright failed to scroll the footer locator into view (same hydration quirk). Full-page screenshots cover both regions.
- CI integration deferred. Recommended approach: a single `playwright.yml` workflow that runs both `apps/astro-infoportal` and `apps/astro-kinorge` with `PLAYWRIGHT_BASE_URL` pointing at deployed test environments, so snapshots stay platform-consistent (chromium-linux on CI). Committing `chromium-darwin` baselines locally + skipping visual specs in CI is the alternative.
- Storybook is already in astro-infoportal; Playwright is additive, not a replacement.
- If test config diverges minimally between the two apps, consider `packages/test-config/` (defer to Task 7/8 follow-up).

---

### Task 6 — Configure Entra ID backoffice auth on umbraco-kinorge — DONE

**Done:**
- Mirrored altinn's `CustomAuthentication/` folder under `apps/umbraco-kinorge/CustomAuthentication/` — three files, namespace `KiNorge.Cms.CustomAuthentication`:
  - `MicrosoftEntraIdBackOfficeExternalLoginComposer.cs` — auto-disables when any of ClientId/ClientSecret/Authority/CallbackPath is missing (matches altinn's behavior, so the build is safe even before the ki Entra app registration exists). Honors explicit `MicrosoftEntraId:Enabled`.
  - `ConfigureMicrosoftEntraIdAuthenticationOptions.cs` — OIDC scheme config (scopes openid/profile/email, name claim, role claim type, secure cookies). Verbatim port from altinn.
  - `MicrosoftEntraIdBackOfficeExternalLoginProviderOptions.cs` — auto-link + role mapping. Mapping reduced to `umbraco-admin → admin` with `writer` fallback. Altinn's editor role aliases (`umbraco-editor-startogdrive`, `umbraco-editor-nyheter`) are altinn-specific and not carried over.
- `KiNorge.Cms.csproj` adds `Microsoft.AspNetCore.Authentication.OpenIdConnect 10.0.0` (matches altinn version).
- `appsettings.json`:
  - Adds `Umbraco:CMS:Global:ReservedPaths` including `~/signin-entra` (kinorge had no `ReservedPaths` set previously).
  - Adds `MicrosoftEntraId` section with empty ClientId/ClientSecret/Authority + default `CallbackPath: /signin-entra`. Empty values → composer no-ops, so local dev keeps using the seed admin path until the ki Entra app exists.
- `appsettings.Production.json` adds `MicrosoftEntraId` section with `Authority` placeholder `https://login.microsoftonline.com/<KI_TENANT_ID>/v2.0` and `CallbackPath /signin-entra`. ClientId/ClientSecret to be supplied via env vars or Key Vault at deploy time.
- `dotnet build` clean (only pre-existing CS0618 in `Program.cs:92`, unrelated).

**Follow-ups (not Task 6 scope, deploy/coordination work):**
- **Entra app registration in ki tenant.** ki and altinn use different tenants — a new Entra application registration is needed in `Digitaliseringsdirektoratet ai-dev` (tenant `cd0026d8...`) per ki's CLAUDE.md. Coordinate with whoever owns the ki Entra tenant. Reply-URL must be `https://ki.norge.no/signin-entra` (and any test-env equivalents).
- **Production secret delivery.** kinorge's `Program.cs` does not yet wire Azure Key Vault (altinn does, in lines 18–39). For Task 6 this is fine — secrets can be supplied via container env vars (`MicrosoftEntraId__ClientId`, `MicrosoftEntraId__ClientSecret`). Key Vault wiring will land with Task 9 when `Portals.Umbraco.Shared` extracts the altinn pattern.
- **Backoffice host config.** `appsettings.Production.json` does not set `Umbraco:CMS:Security:BackOfficeHost` (altinn does). If the backoffice runs on a non-canonical host, OIDC redirects can break — set this when the prod URL is finalized.
- **Role taxonomy.** Current mapping handles only `umbraco-admin` (everything else falls through to `writer`). Once ki defines its editor roles in the Entra app, extend the `roles.Contains(...)` chain in `MicrosoftEntraIdBackOfficeExternalLoginProviderOptions.OnExternalLogin`.
- **Seed admin retirement.** `appsettings.Development.json` still has `Unattended:InstallUnattended: true` with `admin@ki.norge.no / KiNorge2025!`. Intentional — keep for fresh dev DB bootstrap. Production has no unattended block, so this is dev-only by construction. Rotate the password (and the `Imaging.HMACSecretKey` in the committed `appsettings.json`) — both predate the monorepo and were exposed in the source repo.
- **`AdminProtectionHandler` keeps protecting `admin@ki.norge.no`** from deletion in the backoffice. With Entra ID active in prod, this is belt-and-braces (the seed admin won't normally be a login path). Leave as-is.
- **App role claim mapping.** The OIDC config maps `RoleClaimType` to the legacy WS-Federation URI; Entra v2 emits `roles` as a top-level claim. If app roles don't surface, swap to `options.ClaimActions.MapJsonKey(ClaimTypes.Role, "roles")` (commented stub in altinn's options file). Verify after first login.

**Files changed:**
- `apps/umbraco-kinorge/CustomAuthentication/MicrosoftEntraIdBackOfficeExternalLoginComposer.cs` (new)
- `apps/umbraco-kinorge/CustomAuthentication/ConfigureMicrosoftEntraIdAuthenticationOptions.cs` (new)
- `apps/umbraco-kinorge/CustomAuthentication/MicrosoftEntraIdBackOfficeExternalLoginProviderOptions.cs` (new)
- `apps/umbraco-kinorge/KiNorge.Cms.csproj` (added OpenIdConnect 10.0.0)
- `apps/umbraco-kinorge/appsettings.json` (ReservedPaths + MicrosoftEntraId placeholder)
- `apps/umbraco-kinorge/appsettings.Production.json` (MicrosoftEntraId section)

---

### Task 7 — Extract `packages/umbraco-client` — DONE

**Done:**
- `pnpm-workspace.yaml` adds `'packages/*'`. Workspace symlinks resolve in both apps' `node_modules/@portals/umbraco-client`.
- New `packages/umbraco-client/` (private workspace package, `@portals/umbraco-client`, `type: module`, exports `./src/index.ts` directly — no build step). Tsconfig with DOM lib for standalone type-check.
- Package surface (intersection only — app-specific mappers stay in apps):
  - **Types** (`src/types.ts`): `UmbracoItem`, `UmbracoCollectionResponse<T>`, `UmbracoMedia`, `UmbracoBlock`, `UmbracoRoute`, `FetchOptions`, `RichTextNode`.
  - **Client factory** (`src/client.ts`): `createDeliveryApiClient({ baseUrl, apiKey?, defaultCulture?, apiPath? })` returns `{ fetchItem, fetchCollection, buildItemUrl, buildCollectionUrl }`. `fetchCollection` accepts `{ fetch, filter (string | string[]), sort, skip, take, search, fields, preview, culture }` — covers every URL shape both apps build today.
  - **RichText converter** (`src/rich-text.ts`): `richTextToHtml`, `nodeToPlainText`, `isRichTextRoot` — verbatim from kinorge, lifted out as a pure function.
  - **Media + plain-text helpers** (`src/media.ts`): `mapMedia`, `getMediaUrl(media, publicBaseUrl)` (caller binds the public URL), `getPlainText(blocks, maxLength?)`.
- Package is fetch-only / framework-free — no `node:*` APIs, so Cloudflare Workers don't need `nodejs_compat`.
- `apps/astro-infoportal/src/api/umbraco/client.ts` (171 → 100 lines): all 7 exported functions (`fetchUmbracoContent`, `fetchUmbracoChildren`, `fetchUmbracoChildrenInEditorOrder`, `fetchUmbracoContentList`, `fetchUmbracoAncestors`, `fetchUmbracoStartPage`, `fetchUmbracoRelated`) keep identical signatures — this matters because there are ~30 consumers across `src/transformers/` and `src/pages/`. URL building, header building, culture mapping all delegate to the package.
- `apps/astro-kinorge/src/lib/umbraco.ts` (1418 → 1163 lines, ~250 lines deleted): inline `RichTextNode`/`richTextToHtml`/`nodeToPlainText`/`renderAttributes`/`escapeHtml` removed; inline `UmbracoItem`/`UmbracoResponse`/`UmbracoBlock`/`UmbracoMedia`/`FetchOptions` types removed; inline `mapMedia` removed; inline `fetchCollection<T>` HTTP wrapper replaced with the package's `client.fetchCollection`; `searchContent` URL building replaced with `client.fetchCollection({ search, take, preview })`; `getMediaUrl` now thinly wraps the package version with the bound `UMBRACO_PUBLIC_URL`; `getPlainText` re-exports the package version. All consumer-facing exports preserved (`getArtikkel`, `getCase`, `getOmOss`, `getForside`, `searchContent`, types like `Artikkel`/`UmbracoBlock`/`VeiledningKort` etc.). The `mapItem<T>` switch and all `mapArtikkelBlocks`/`mapAccordionSections`/`mapTipItems`/`mapEventItems`/`mapVeiledningKort`/`mapVerktoyKort`/`mapMerkelapper`/`mapKategori` mappers stay in the app — they encode the ki content-type taxonomy.
- Verification: `pnpm --filter astro-infoportal build` and `pnpm --filter astro-kinorge build` both clean; `tsc --noEmit` clean against the package source.

**Behavior changes (small, intentional):**
- `fetchUmbracoStartPage` now returns `null` on any thrown error (network or HTTP). Original returned `null` only on `!res.ok` and let network errors propagate. Practical effect identical for callers (they handle `null` either way) and slightly more resilient.

**Follow-ups (not Task 7 scope):**
- **Generic block-list extractor.** Both apps' block mappers all share a `(value as any)?.items → map` pattern (see kinorge `mapAccordionSections`/`mapTipItems`/`mapEventItems`/`mapVeiledningKort`/`mapVerktoyKort`). A small `mapBlockList<T>(value, mapper)` helper in the package would let those collapse to one-liners, but the gain is small and the type ergonomics are tricky. Defer until a third app or a third pattern shows up.
- **Altinn could adopt the RichText converter and the typed `UmbracoItem` interface** in its transformers (currently they walk untyped JSON). Optional — significant blast radius for marginal type safety gain.
- **Per-app block-type interfaces and mappers** still live in each app (~120 + 290 lines in kinorge). Right call per the locked-in decisions: the two block taxonomies diverge too much (~45 vs ~12 types). Task 8 (`packages/ui`) is where shared *components* land, with each app injecting its own block registry into a `BlocksRenderer` base.
- **`searchContent` fallback path** in kinorge still calls the local `fetchCollection<T>` wrapper; it doesn't need to change but is worth revisiting once the search story is unified between portals.
- **Package versioning:** package is `0.0.0` and consumed via `workspace:*`. No publishing intent; pin a real version only if/when the package goes external.

**Files changed:**
- `pnpm-workspace.yaml` (added `packages/*`)
- `packages/umbraco-client/package.json` (new)
- `packages/umbraco-client/tsconfig.json` (new)
- `packages/umbraco-client/src/{index,types,client,rich-text,media}.ts` (new)
- `apps/astro-infoportal/package.json` (added `@portals/umbraco-client: workspace:*`)
- `apps/astro-infoportal/src/api/umbraco/client.ts` (rewrite on top of factory)
- `apps/astro-kinorge/package.json` (added `@portals/umbraco-client: workspace:*`)
- `apps/astro-kinorge/src/lib/umbraco.ts` (~250 lines removed; uses shared package)
- `pnpm-lock.yaml` (workspace link)

---

### Task 8 — Extract `packages/ui`

**Goal:** shared Astro components. Low-friction wins first.

**Sub-steps:**
1. **Create** `packages/ui/` as Astro component package (`name: "@portals/ui"`).
2. **First imports — clear duplicates:**
   - `AkselIcon.astro` (deduplicate the 339KB `aksel-icons.ts` static map — currently in both apps)
   - `ContactCard.astro` (both have a "Vil du vite mer?" CTA, slightly different code)
   - SearchForm primitives (input + form layout; not the full search dialog)
3. **Pattern, not implementation, for blocks:** export a `BlocksRenderer` *base* that each app extends with its own block registry. Don't try to share the blocks themselves.
4. **Update consumers** in both apps to import from `@portals/ui`.
5. **Verify** both apps build and visual snapshots still pass.

**Watch-outs:**
- `.astro` components in workspace packages: pnpm symlinks usually work, but Astro's bundler can be picky. May need `vite.optimizeDeps` or similar.
- React islands in `.astro` files — both apps already use `client:load`. Make sure shared package re-exports work for both.
- Don't try to share the entire layout system in this task. Hero, header/footer, grid system can come later if useful.

---

### Task 9 — Extract `Portals.Umbraco.Shared` .NET class library

**Goal:** shared .NET code for both CMSes — Entra ID composer, Azure SQL config, Azure Blob media, headless preview, instance guard. Litestream pattern is dropped (obsolete once on Azure SQL).

**Sub-steps:**
1. **Create** `dotnet/Portals.Umbraco.Shared/` directory with `Portals.Umbraco.Shared.csproj` (.NET 10 class library).
2. **Move from umbraco-infoportal:**
   - `MicrosoftEntraIdBackOfficeExternalLoginComposer.cs` (after Task 6 has it duplicated in both apps)
   - Azure SQL connection-string + Key Vault wiring
   - Azure Blob media filesystem composer
3. **Move from umbraco-kinorge:**
   - `HeadlessPreviewUrlProvider.cs`
   - `Composers/SandkasseSingleInstanceHandler.cs` — single-instance guard pattern (may be unnecessary on Azure SQL; evaluate)
4. **Add ProjectReference** in both csprojs:
   - `apps/umbraco-infoportal/umbraco-infoportal.csproj`
   - `apps/umbraco-kinorge/KiNorge.Cms.csproj`
5. **Decide on Adapters:** `Adapters/Infoportal.Adapters.Elasticsearch/` is currently at repo root and Altinn-only. Either move under `dotnet/` for consistency, or keep at root. **Recommendation:** move to `dotnet/Infoportal.Adapters.Elasticsearch/` so all .NET libraries are colocated.
6. **Build verification:** both CMSes build; backoffice login works locally.

**Watch-outs:**
- Composer registration order matters — verify the shared composers don't conflict with app-specific ones.
- Azure SQL config will be brand-new in this lib (neither app has it yet); design with Task 10 in mind.
- ProjectReference paths will be `..\..\dotnet\Portals.Umbraco.Shared\Portals.Umbraco.Shared.csproj` from each app's csproj.

---

### Task 10 — Migrate umbraco-infoportal from SQLite to Azure SQL

**Goal:** altinn-cms validates the Azure SQL path, then ki-cms follows.

**Sub-steps:**
1. **Provision** Azure SQL Server + database. Use `infrastructure/altinn-portaler-test` for the test environment first. Coordinate with whoever owns Azure infra.
2. **Add NuGet:** `Microsoft.Data.SqlClient` (replaces or complements `SQLitePCLRaw.bundle_e_sqlite3` — Umbraco's SqlServer provider lives in `Umbraco.Cms.Persistence.SqlServer` which may be transitively required).
3. **Update appsettings:** swap `umbracoDbDSN_ProviderName` from `Microsoft.Data.Sqlite` to `Microsoft.Data.SqlClient`. Connection string via Key Vault (`info-altinn` already uses Azure Key Vault in Production).
4. **First-boot:** Umbraco runs migrations to create SQL Server schema. Verify on test environment.
5. **Content migration:** if existing SQLite content matters, export/import via uSync (schema is already in source control; content is the question). Or accept fresh start in a non-prod environment first.
6. **Update deploy:** docker-compose can stay with SQLite for local dev OR also point at a dev Azure SQL. Decide per-developer.
7. **Roll out test → prod.**

**Watch-outs:**
- Umbraco SQLite schema ≠ SQL Server schema in subtle ways (collation, datetime precision). Migrations should handle this but watch logs.
- Azure SQL needs firewall rules / managed identity for the Container App to connect.
- Long-running step. Plan for a maintenance window for prod cutover.

---

### Task 11 — Migrate umbraco-kinorge from SQLite to Azure SQL

**Goal:** mirror Task 10 for ki-cms once altinn has validated the path.

**Sub-steps:** same as Task 10, applied to `apps/umbraco-kinorge` with ki's Azure SQL resource.

**Decisions:**
- Same SQL Server instance with separate databases? Or separate instances? Recommendation: separate databases on a shared instance (cost-effective, still independent).
- Drop `apps/umbraco-kinorge/litestream.yml` and `entrypoint.sh` (Litestream-related boot logic) once on Azure SQL.

---

## Dependency graph

```
Task 1 (done) ─┐
Task 2 (done) ─┼─→ Task 3 (done) ─┬─→ Task 4 ─┬─→ Task 7 ─┬─→ (frontend reuse complete)
                                  │           │           │
                                  │           └─→ Task 8 ─┘
                                  │
                                  ├─→ Task 5  (independent of 4 but works best after)
                                  │
                                  └─→ Task 6 ─→ Task 9 ─┬─→ Task 10 ─→ Task 11
                                                       │
                                                       └─→ (CMS reuse complete)
```

---

## Standard verification commands

```bash
cd /Users/bdbrodie/dev/portals/info-altinn-no

# Workspace install
pnpm install

# Frontend builds
pnpm --filter astro-infoportal build
pnpm --filter astro-kinorge build

# CMS builds (dotnet, not pnpm)
cd apps/umbraco-infoportal && dotnet build && cd ../..
cd apps/umbraco-kinorge && dotnet build && cd ../..

# Container build (umbraco-infoportal)
docker compose build

# Tests
cd apps/astro-kinorge && npx playwright test
cd apps/astro-infoportal && pnpm test:e2e   # after Task 5
```

---

## Reference points (current state)

- Workspace marker commit (post-Task-3): `0c8f807` (after appsettings.Development.json scrub-amend)
- uSync version pinned across both CMSes: `17.0.4`
- Astro: both on `6.1.9`
- .NET / Umbraco: both on `.NET 10`, Umbraco `17.3.4` (altinn) / `17.3.5` (ki)
- Designsystemet: both on `1.13.3`
- pnpm pinned: `9.15.4` (in root `package.json` `packageManager` field)
- ki Cloudflare Worker names: `astro-kinorge-test`, `astro-kinorge-prod` (in `apps/astro-kinorge/wrangler.jsonc`)
- altinn Cloudflare Worker names: `astro-infoportal-at22`, `astro-infoportal-at23`, `astro-infoportal-tt02`, `astro-infoportal-prod` (in `apps/astro-infoportal/wrangler.jsonc`)
- ki Azure resources (per `ki-norge-no/CLAUDE.md`): subscription `Altinn-Portaler-Test (fdc58270...)`, tenant `Digitaliseringsdirektoratet ai-dev (cd0026d8...)`, RG `ki-norge`, registry `kinorgeacr.azurecr.io`, env `ki-norge-no-env`

---

## Where to pick up next

With Tasks 4–7 done, frontend reuse has its first shared package and the .NET extraction path (Task 9) is also unblocked. Recommended next:
- **Task 8** (`packages/ui` extraction) — share the obvious wins (`AkselIcon.astro` + the 339KB icon map currently duplicated in both apps, `ContactCard.astro`, search primitives). Now the easiest big win since the workspace + package pattern is proven by Task 7.
- **Task 9** (`Portals.Umbraco.Shared` extraction) — the Entra composer trio now exists in both apps and is ripe to deduplicate. Also lets Task 10's Azure SQL wiring land in the shared library from the start.
- Coordinate the Task 6 follow-ups (ki Entra app registration, secret delivery, `BackOfficeHost` in prod) with whoever owns the ki tenant — these are deploy-side, not code-side.
- Address Task 5 follow-ups (a11y debt, CI integration) opportunistically.
