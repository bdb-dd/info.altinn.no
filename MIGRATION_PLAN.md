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
| 4 | Reconcile astro-kinorge tooling with astro-infoportal | pending |
| 5 | Add Playwright tests to astro-infoportal | pending |
| 6 | Configure Entra ID backoffice auth on umbraco-kinorge | pending |
| 7 | Extract packages/umbraco-client | pending |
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
│   ├── astro-kinorge/       KI frontend       — Astro 5.16.12, @astrojs/node, Deno, Playwright (not yet reconciled)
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
| `ki-norge-frontend` package.json `name` (in astro-kinorge) | Same Cloudflare-name concern; will rename in Task 4 if needed |
| `Adapters/Infoportal.Adapters.Elasticsearch/` location at repo root | Revisit during Task 9 when extracting `Portals.Umbraco.Shared` |
| `apps/umbraco-kinorge/Composers/ContentSeeder.cs.disabled` | Parked; revisit when shared dev DB is in place — likely delete |
| `apps/umbraco-kinorge/uSync/v17/Languages/en-us.config` | Should be `nb-no` eventually; not blocking |
| ki-norge-no's `scripts/`, `CLAUDE.md`, `tests/` (top-level), `docs/`, `dokumentasjon/`, `Sikkerhet/`, `design/`, `Gameplan` | Not copied into monorepo; revisit per-item if useful |

---

## Pre-existing concerns (revisit but not blocking)

- **`apps/umbraco-infoportal/appsettings.Development.json` is tracked.** Predates the monorepo work. Same risk as the kinorge counterpart we untracked in commit `0c8f807`. Decide: leave / `git rm --cached` / scrub from history (force-push needed if pushed).

---

## Tasks 4–11 — detailed

### Task 4 — Reconcile astro-kinorge tooling with astro-infoportal

**Goal:** make astro-kinorge build, run, and deploy on the same toolchain as astro-infoportal.

**Sub-steps:**
1. **Bump Astro** in `apps/astro-kinorge/package.json`: `astro` 5.16.12 → 6.1.9. Run codemods if Astro publishes any; spot-check breaking changes (route handling, content collections, integration API).
2. **Swap adapter:** remove `@astrojs/node`, add `@astrojs/cloudflare ^13.2.1`. Update `astro.config.mjs` to import `@astrojs/cloudflare` and configure for Workers.
3. **Drop Deno entirely:** delete `deno.json`, `deno.lock`. Remove any `deno task ...` references.
4. **Drop the Docker path:** delete `apps/astro-kinorge/Dockerfile` and `apps/astro-kinorge/.dockerignore` (Cloudflare Workers, no container).
5. **Convert `wrangler.toml` → `wrangler.jsonc`** with multi-env slots. Mirror `apps/astro-infoportal/wrangler.jsonc` structure (env slots: at22, at23, tt02, prod for altinn — for ki, define ki-prod and any test envs that exist; keep current Cloudflare Worker name `ki-norge-frontend` unless renaming is intended).
6. **Add scripts** to `apps/astro-kinorge/package.json` matching astro-infoportal: `build`, `dev`, `preview`, `clean`, `wrangler`. Drop `astro` from dependencies and put it in devDependencies if astro-infoportal does the same (check first).
7. **Add Biome** to astro-kinorge: copy `apps/astro-infoportal/biome.json` to `apps/astro-kinorge/biome.json`, add `@biomejs/biome` devDependency.
8. **Align Designsystemet:** bump `@digdir/designsystemet-css` and `@digdir/designsystemet-react` from 1.11.0 → 1.13.3. Resolve any visual regressions.
9. **Verify build:** `pnpm install`, `pnpm --filter ki-norge-frontend build` (or new name if renamed), confirm Cloudflare-targeted output in `dist/`.
10. **Deploy story:** confirm a new Cloudflare Worker (or env in existing worker) for ki-prod. Decide DNS/routing later — not blocking for code merge.

**Watch-outs:**
- Astro 5 → 6 is a major bump. Test all routes locally before merging. Especially: dynamic routes (`artikler/[slug]`, `veiledning/[guide]/[step]`), API routes (`api/health`, `api/purge-cache`), middleware behavior.
- Cloudflare adapter has no `node:*` API access without compat flags. Audit `src/middleware.ts` and any `lib/` code for Node-only APIs.
- ki currently deploys to Azure Container Apps via Docker. Cloudflare migration is a real deploy change — coordinate with whoever owns the ki domain (Kenneth Helland for `norge.no` per ki-norge-no/CLAUDE.md).
- Visual snapshot baselines (`tests/visual.spec.ts-snapshots/`) may need regeneration after the bump.

**Verification command:**
```bash
pnpm --filter ki-norge-frontend build
# expect: dist/_worker.js (Cloudflare format), no dist/server/entry.mjs (Node format)
```

---

### Task 5 — Add Playwright tests to astro-infoportal

**Goal:** parity test harness across both frontends.

**Sub-steps:**
1. Copy `apps/astro-kinorge/playwright.config.cjs` to `apps/astro-infoportal/playwright.config.cjs`. Adapt baseURL, browser projects.
2. Author specs for altinn pages following kinorge's structure (`accessibility.spec.ts`, `functional.spec.ts`, `routes.spec.ts`, `visual.spec.ts`, `workflow.spec.ts`). Routes will differ — Altinn has news, themes, sections, advisor pages.
3. Generate visual snapshot baseline (`npx playwright test --update-snapshots`).
4. Add Playwright devDependencies (`@playwright/test`, `@axe-core/playwright`) to `apps/astro-infoportal/package.json`.
5. Add test scripts: `test:e2e`, `test:e2e:ui`, `test:e2e:update`.
6. Wire into CI (`.github/workflows/`) — separate workflow for tests is cleanest.

**Watch-outs:**
- Visual snapshots are platform-sensitive (chromium-darwin vs chromium-linux differ). Decide whether snapshots are committed per-platform or generated in CI.
- Storybook is already in astro-infoportal; Playwright is additional, not a replacement.

**Consider extracting:** if test config diverges minimally, move to `packages/test-config/` (out of scope for Task 5 — this is a Task 7/8 follow-up).

---

### Task 6 — Configure Entra ID backoffice auth on umbraco-kinorge

**Goal:** harmonize backoffice auth across CMSes; retire ki-cms's seed-user pattern.

**Sub-steps:**
1. **Read** `apps/umbraco-infoportal/Composers/MicrosoftEntraIdBackOfficeExternalLoginComposer.cs` (or wherever it lives) and the related App_Plugins config.
2. **Create** `apps/umbraco-kinorge/Composers/MicrosoftEntraIdBackOfficeExternalLoginComposer.cs` mirroring it.
3. **Add NuGet package:** `Microsoft.AspNetCore.Authentication.OpenIdConnect 10.0.0` (already in altinn-cms.csproj).
4. **Configure appsettings:** add `MicrosoftEntraId` section to `apps/umbraco-kinorge/appsettings.json` and `appsettings.Production.json` — client ID, authority. Secrets via Key Vault, not files.
5. **Coordinate with ki Entra tenant:** ki and altinn use *different* tenants. New Entra app registration needed in ki's tenant (`Digitaliseringsdirektoratet ai-dev` per ki CLAUDE.md, tenant `cd0026d8...`). Coordinate with whoever owns the ki Entra tenant.
6. **Test login** locally with development overrides; verify backoffice access via Entra.
7. **Retire seed user:** keep unattended install logic (still useful for fresh dev DB) but mark `admin@ki.norge.no / KiNorge2025!` as dev-only — not the prod auth path. Rotate the password if the docs/CLAUDE.md leaked it.

**Watch-outs:**
- ki tenant ≠ altinn tenant. Don't reuse client IDs / secrets.
- Backoffice auth lockout if misconfigured. Test on local before pushing to Production.
- The existing seed admin password is in `ki-norge-no/CLAUDE.md` (gitignored in monorepo) — should be considered compromised if that file ever leaked.

---

### Task 7 — Extract `packages/umbraco-client`

**Goal:** shared TypeScript client for Umbraco Delivery API. Each app keeps its own block-type definitions.

**Sub-steps:**
1. **Update workspace:** edit `pnpm-workspace.yaml` to add `'packages/*'`.
2. **Create** `packages/umbraco-client/` with package.json (`name: "@portals/umbraco-client"`, `private: true`), tsconfig, src.
3. **Identify shared API:** read `apps/astro-infoportal/src/api/umbraco/client.ts` (lean) and `apps/astro-kinorge/src/lib/umbraco.ts` (~46KB, comprehensive). Extract:
   - Delivery API HTTP client (URL config, API key header, preview-mode handling)
   - Common types: `UmbracoContent`, `UmbracoBlock`, `UmbracoMediaItem`, generic `mapItem<T>()`
   - Generic mapper conventions
4. **Keep app-specific:** each app's block-type definitions and their specific mappers stay in the app.
5. **Update consumers:** `apps/astro-infoportal/src/api/umbraco/client.ts` and `apps/astro-kinorge/src/lib/umbraco.ts` import from `@portals/umbraco-client` instead of duplicating.
6. **Build verification:** both apps build with the package.

**Watch-outs:**
- The two existing implementations diverge in style. Don't force one app's conventions on the other — extract the *intersection* and let app-specific mappers stay app-local.
- Cloudflare Workers + workspace package: bundling needs `nodejs_compat` flag if package uses any node:* APIs. Default to fetch-only.
- ki's `lib/umbraco.ts` is 46KB and has all block interfaces inline — those stay in app, only the HTTP/mapper plumbing moves.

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
pnpm --filter ki-norge-frontend build   # name may change in Task 4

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
- Astro versions: altinn `6.1.9`, ki `5.16.12` (target after Task 4: `6.1.9` for both)
- .NET / Umbraco: both on `.NET 10`, Umbraco `17.3.4` (altinn) / `17.3.5` (ki)
- Designsystemet: altinn `1.13.3`, ki `1.11.0` (target after Task 4: `1.13.3`)
- pnpm pinned: `9.15.4` (in root `package.json` `packageManager` field)
- ki Cloudflare Worker name (current): `ki-norge-frontend` (in `apps/astro-kinorge/wrangler.toml`)
- altinn Cloudflare Worker names: `astro-infoportal`, `astro-infoportal-at22`, `astro-infoportal-at23`, `astro-infoportal-tt02`, `astro-infoportal-prod` (in `apps/astro-infoportal/wrangler.jsonc`)
- ki Azure resources (per `ki-norge-no/CLAUDE.md`): subscription `Altinn-Portaler-Test (fdc58270...)`, tenant `Digitaliseringsdirektoratet ai-dev (cd0026d8...)`, RG `ki-norge`, registry `kinorgeacr.azurecr.io`, env `ki-norge-no-env`

---

## Where to pick up next

Recommend starting with **Task 4** (reconcile astro-kinorge tooling) — it unblocks Tasks 7 and 8 and is the highest-friction remaining frontend work. Task 6 (Entra ID on umbraco-kinorge) is independently shippable and can run in parallel if a second engineer / context is available.
