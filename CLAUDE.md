# CLAUDE.md — CMS site

A client website built on the CMS (`trainpaths/cms`): this repo is an **instance**. It owns only what is specific to
the client (config, blocks, page templates, overrides, theme); the admin, editor, public site and API come from the
CMS, pinned to one version. Created from the GitHub template `trainpaths/cms-starter`.

## Read first
- `node_modules/@trainpaths/cms/docs/INSTANCE_GUIDE.md` — how instances work: `cms.config.json`, blocks, templates,
  overrides (and which are stable), theme, site config helpers, images, upgrading
- `node_modules/@trainpaths/cms/CLAUDE.md` — CMS package internals (when an override or block needs them)

## Layout
```
cms.config.json        instance config (pages, site config fields/groups, publicAuth, hidden blocks; site.lang +
                       theme.colors are also read by cms() at build time); "$schema" →
                       node_modules/@trainpaths/cms/cms.config.schema.json. site.lang: one tag ("en") or
                       { "default": "en-US", "localization": ["de-CH", ...] } (INSTANCE_GUIDE → Languages); the
                       template ships en + de-CH, it-CH, fr-CH (drop what a client doesn't need, with its src/locales file)
src/blocks/<name>/     site blocks (example: cta); Edit/Settings/index import @trainpaths/cms/editor, View @trainpaths/cms/site;
                       visitor text `translatable: true` + edited via useBlockText
src/templates/<name>.vue   template pages (example: legal = owner blocks + firm/contact/VAT/register from Configuration)
                       posts (Admin → Posts: hero, text, tags) need no code: the CMS's post layout (PostContent) and
                       `posts` block (seeded page "news"); restyle them with an override (INSTANCE_GUIDE → Posts)
src/overrides/<Name>.vue   replace CMS components (SiteHeader, SiteFooter, PageContent, PostContent... stable ones:
                       INSTANCE_GUIDE → Overrides); nb-ui: src/overrides/ui/
src/locales/<code>.json    UI strings merged over the CMS's (block titles, site config labels, template strings)
src/style.css          @import '@trainpaths/cms/style.css' + tokens outside the palette (palette: cms.config.json
                       theme.colors, the editor's only colour swatches)
src/main.ts, src/entry-client.ts, src/entry-server.ts   entry stubs (import ./style.css, call the CMS entries)
index.html, public.html    admin shell / public page template (keep the <!--app-*--> placeholders)
vite.config.ts         plugins: [cms()]
Dockerfile             build → renderer + frontend images; api = ghcr.io/trainpaths/cms-api:${CMS_VERSION} + cms.config.json
compose.yaml           production stack: postgres + seaweedfs (internal `backend` network) + api + renderer + frontend;
                       only frontend publishes a port (127.0.0.1); backups bind mount (BACKUP_DIR, default ./backups)
                       chowned by `backups-init`; every service no-new-privileges + cap_drop ALL (INSTANCE_GUIDE →
                       Running and deploying)
compose.override.yaml  dev only (auto-loaded): api on 127.0.0.1:API_PORT for the Vite proxy; production skips it
                       (`COMPOSE_FILE=compose.yaml` in the server's .env, or `docker compose -f compose.yaml`)
e2e/                   Playwright smoke tests against the compose stack
scripts/check-cms-version.mjs   package tag = Dockerfile CMS_VERSION
scripts/bump-cms.mjs   bump CMS package tag + Dockerfile CMS_VERSION + nb-ui peer together
```

## Commands
```bash
cp .env.example .env     # set API_JWT_KEY, S3_SECRET_KEY (openssl rand -hex 32), BOOTSTRAP_SUPERADMIN_* (first admin)
pnpm install
pnpm docker:up           # whole site in docker → http://localhost:5173, admin at /admin/login; docker:down stops
pnpm dev                 # postgres + seaweedfs + api in docker, then Vite (hot reload, dev SSR); dev:web = Vite only
pnpm build               # vue-tsc + client + SSR bundles
pnpm lint                # ESLint
pnpm check-version       # @trainpaths/cms tag == Dockerfile CMS_VERSION
pnpm bump-cms [X.Y.Z]    # upgrade the CMS (default: latest release), see below
pnpm test:e2e            # smoke tests (stack running; PLAYWRIGHT_BASE_URL, default http://localhost:5173)
```
Changing `cms.config.json` → rebuild/restart the api (`docker compose up -d --build api`), and the frontend for
`site.lang`/`theme`; a new
block/template/override file → restart Vite (`pnpm dev:web`).

## Upgrading the CMS
1. Read the GitHub releases of `trainpaths/cms` between the current and the target version (`!` = breaking).
2. `pnpm bump-cms [X.Y.Z]` (no version = latest): sets `@trainpaths/cms` (`#vX.Y.Z`),
   `ARG CMS_VERSION` in the `Dockerfile` and `@trainpaths/nb-ui` (= the CMS's peer at that tag), checks the tag and
   the `cms-api` image exist, runs `pnpm install` + `check-version` (`--no-install` to skip), prints release links.
3. `pnpm build`; fix type errors in blocks/templates/overrides.
4. Back up the database before deploying (the API migrates it on start, no downgrade).

CI does step 2 on every PR into `main` (`bump` job in `.github/workflows/ci.yml`): when a newer CMS release exists,
it pushes `chore(dep): bump CMS to vX.Y.Z` to the PR branch, then tests that commit in the same run (a
`GITHUB_TOKEN` push triggers no new run, so the check shows on the previous commit). `git pull` before pushing
again; still read the release notes (linked in the run's notice).

## Code style
Tabs (`.prettierrc`: no semicolons, single quotes, 120 chars, one attribute per line), `<script
setup lang="ts">`, Tailwind only (spacing unit 1px: `p-16` = 16px), container-query variants (`@md:`) in blocks.

## Git
Feature branches off `main` → PR into `main`. **Conventional Commits**, short single line: `<type>(<scope>): <desc>`
(types `feat`, `fix`, `refactor`, `style`, `docs`, `test`, `chore`; scopes `blocks`, `templates`, `theme`, `config`,
`infra`, `dep`).
