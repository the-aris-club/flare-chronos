# Continuous Deployment

CD runs on a tag push matching `v*.*.*` (`.github/workflows/cd.yml`). It builds two images (`flare-chronos-api`, `flare-chronos-workbench`), pushes them to GHCR, then deploys to the VPS over SSH.

## Required GitHub secrets (environment: `production`)

- `VPS_HOST` — VPS hostname or IP.
- `VPS_USER` — SSH user with docker access.
- `VPS_SSH_KEY` — private key for that user (paste the whole key, including newlines).
- `GITHUB_TOKEN` is provided automatically and is used to push to GHCR.

## Required on the VPS

- Docker + Docker Compose installed.
- Deploy directory: `/opt/flare-chronos/` (owned by the deploy user), containing `docker-compose.yml` and `.env`.
- `/opt/flare-chronos/.env` with the runtime configuration:
  - `AI_SERVICE_JWT_KEY` (required; auth is enabled in production)
  - `AI_SERVICE_CORS_ORIGINS` (Workbench origin, e.g. `http://<host>:3000`)
  - `NEXT_PUBLIC_API_URL` is a build-time value (see GitHub variable below)
  - `TAG` (image tag to run, e.g. `v1.0.0` or `latest`)
- The deploy user must be in the `docker` group.
- The VPS must be able to pull from GHCR: either make the packages public, or run
  `docker login ghcr.io` on the VPS with a token that has `read:packages`.

## GitHub repository variable

- `NEXT_PUBLIC_AI_SERVICE_URL` — public URL the Workbench calls (e.g.
  `http://<host>:8765`). Used as a build arg when building the Workbench image.

## Current production host

- Host alias: `sang` (`node.sang0023.io.vn`), user `sang`.
- Public IP: `163.227.231.25`. API on `:5901`.
- The Workbench is hosted on Vercel (project `flare-chronos-workbench`, root directory
  `apps/workbench`). The VPS Workbench container stays for one release cycle as a
  rollback and receives no traffic. See ADR-0018.
- Other services on this host (Pterodactyl, Portainer, beszel) are untouched.

## Release procedure

1. Merge to `main`.
2. Create a tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. The CD workflow builds, pushes, and deploys the API image. Smoke tests hit `/health` on the API and `/` on the Workbench container. That container is a rollback copy and receives no public traffic.
4. A push to `main` also deploys the Workbench on Vercel through Git integration. See the verification steps below.

## Reverse proxy (nginx)

`/etc/nginx/sites-available/flare-chronos.resonance.io.vn` proxies `/` to the Workbench
(`127.0.0.1:5900`) and `/api/` to the API (`127.0.0.1:5901`) on the VPS. After cutover,
only the `api.flare-chronos.resonance.io.vn` record points at the VPS; the Vercel
Workbench calls the API directly at that host. The `/` proxy remains for one release
cycle as a rollback path.

The API requires `AI_SERVICE_CORS_ORIGINS=https://flare-chronos.resonance.io.vn` on the
VPS so the Vercel origin can call it.

The Workbench reads `data/processed/burning_calendar.json` and
`data/processed/empirical_results.json` at request time. Copies live in
`apps/workbench/data/processed` and are included in the Next.js server trace so the
Vercel function ships them.

## Verification after cutover

Run these checks after the DNS change. Results from the first cutover are in brackets.

1. `vercel domains verify flare-chronos.resonance.io.vn` — expected `configured_correctly`.
2. `curl -sS -o /dev/null -w '%{http_code}' https://flare-chronos.resonance.io.vn/workbench/mekong` — expected `200`. [200]
3. Check the served JavaScript bundle for `api.flare-chronos.resonance.io.vn`. [found]
4. `curl -sS -o /dev/null -w '%{http_code}' https://api.flare-chronos.resonance.io.vn/health` — expected `200`. [200]
5. `curl -sS -o /dev/null -w '%{http_code}' https://api.flare-chronos.resonance.io.vn/api/v1/analysis/use-cases` — expected `401`. [401]
6. From a browser on the frontend origin, fetch the use-cases URL. A `401` response with no CORS error means CORS is correct. [401, no CORS error]

Do not use `/health` on the main domain. That path belongs to the API host now. Re-point uptime monitors to `https://api.flare-chronos.resonance.io.vn/health`.

If a visitor still sees an unstyled page after a host change, their browser cached
old 308 redirects for `/_next/static/*`. Open
`https://flare-chronos.resonance.io.vn/?purgeCache=1` once. The response carries
`Clear-Site-Data: "cache"`, so the browser drops the stale entries. Load the site
again to confirm the styles and scripts load.

## Rollback

To return the frontend to the VPS, edit the DNS record for `flare-chronos.resonance.io.vn` back to `A 163.227.231.25` with proxy on. Then run `docker compose up -d` in `/opt/flare-chronos` to start the Workbench container. To roll back the API only, edit `/opt/flare-chronos/docker-compose.yml` (or set `TAG=vX.Y.Z-1` in `.env`) and run `docker compose up -d`.

## Notes

- Vercel Remote Cache (Turborepo) is **not** used yet. Adopting Turborepo is tracked as a separate decision; when adopted, authenticate via OIDC (recommended) with team `team_n32FmJjpnddxMjQryhJz36wy`.
- The API persists runs in a SQLite file under the `api-data` volume; do not delete that volume without a backup.