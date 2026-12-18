# jrduncans.com

Personal landing page for <https://jrduncans.com>, linking to hosted apps and
profiles elsewhere. It's a single static page served by Cloudflare Workers
static assets; no Worker script runs.

```text
public/index.html   the page (inline CSS, no JavaScript)
public/_headers     security headers applied to every response
public/favicon.*    site icon: favicon.svg is the source; favicon.ico (16-48 px)
public/apple-touch-icon*.png   180 px icon iOS requests from the site root
wrangler.jsonc      Worker name, assets directory, and custom domain
pnpm-workspace.yaml pnpm's supply-chain settings (release age, trust, install scripts)
hk.pkl              checks for the pre-commit hook and CI
```

## Develop

```sh
mise install       # Node.js, pnpm, hk and the linters, at the versions in mise.lock
pnpm install
hk install         # pre-commit hook: file hygiene, secrets, spelling, workflows; pre-push hook: secrets
pnpm run dev       # http://localhost:8787
```

`hk check --all` runs the checks in `hk.pkl`. CI (`.github/workflows/ci.yml`)
runs them and `wrangler deploy --dry-run` on pull requests and pushes to
`main`.

## Deploy

Pushing to `main` deploys through Workers Builds (Cloudflare's GitHub
integration); no Cloudflare API token is stored in GitHub. `pnpm run deploy`
deploys from your machine after `pnpm exec wrangler login`. Workers Builds
installs with the pnpm version in `packageManager` (`package.json`).

The `www.jrduncans.com` → `jrduncans.com` redirect (308, query string kept)
is a Cloudflare Redirect Rule on the zone, not part of this repo.
