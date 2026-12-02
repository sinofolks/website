# ReDraw website

Public website source and release distribution for [ReDraw](https://www.sinofolks.com/redraw/), a native Mac drawing app.

The current product copy describes one **MCP + Library + Animate Lifetime** license: existing valid MCP + Library keys also unlock Animate without another purchase or price change. Basic drawing, document saving, personal My Library, bundled Library browsing and static PNG/PDF export stay free. Animate preview, timing edits and MP4/GIF export join MCP and bundled Library insertion in the same paid entitlement. The existing US$9.99 price, 3-Mac limit, product IDs and checkout gates remain unchanged.

The website runs on the existing Cloudflare Worker route. Installers are distributed through [GitHub Releases](https://github.com/sinofolks/website/releases). No R2 subscription or bucket is required. This repository contains website code and public media; the native application's source is maintained separately.

## Local development

Use Node.js 22 or newer.

```sh
npm ci
npm run check
npm run dev
```

Open the local URL printed by Wrangler at `/redraw/`. Generated output goes to `dist/`; dependencies, local credentials, and generated output are ignored by Git.

## Download and update flow

- The website and support pages stay at `https://www.sinofolks.com/redraw/`.
- Sparkle reads `https://www.sinofolks.com/redraw/updates/appcast.xml`.
- Approved `/redraw/downloads/FILENAME` requests redirect to the corresponding published asset in `sinofolks/website`.
- `src/release-manifest.mjs` is an explicit allowlist of verified production installers. Unknown paths, unverified assets, and test builds are not advertised.

Public website downloads and automatic updates are **temporarily paused as of 2026-12-02**. `src/site-config.mjs` keeps `distribution.status: 'test'` and retains the approved `releaseVersion: '0.4.11'`. Download routes return 404, the Sparkle feed is valid but has no releases, and website download/release-page links are hidden. GitHub release records and assets remain intact; installed apps and license services are unaffected.

To resume distribution after authorization, change only `distribution.status` back to `'ready'`, keeping the approved version and manifest, then run `npm run deploy` and verify both localized pages, download redirects, and the populated Sparkle feed. Public license purchases remain closed until merchant verification and live purchase acceptance are complete. Publishing website source alone does not deploy it. See [RELEASING.md](RELEASING.md) for the release process.

## Deployment

```sh
npm run deploy:dry-run
```

After reviewing the release and authorizing deployment, an authenticated maintainer can run `npm run deploy`. Preserve the existing `/redraw/*` route and avoid changing unrelated paths or DNS. The optional `REDRAW_API` binding is independent of downloads and Sparkle; verify it exists before deployment or deliberately remove that unused binding.

Public assets and bundled font notices are documented in [ASSETS.txt](ASSETS.txt). This repository does not grant a license to redistribute ReDraw artwork or branding beyond applicable asset licenses.
