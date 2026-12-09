# infra — darkroom.jerome-arfouche.ca

Production runs on the shared DigitalOcean droplet described in
`~/Code/util/infra/` (OS, nginx globals, backups, restore). This directory is
everything specific to this app. Facts as of 2026-10-23.

## Where it lives

| | |
|---|---|
| Domain | `darkroom.jerome-arfouche.ca` (port 80 → 301 to https) |
| Stack | Static Vite build served by nginx; no PHP, no Node process, no database |
| Site root | `/home/forge/darkroom-timer/current` -> `releases/<id>/` (contents of `dist/`). The old checkout `/home/forge/darkroom.jerome-arfouche.ca/` is unused after the cutover and can be deleted |
| TLS | Let's Encrypt via certbot (webroot `/home/forge/.letsencrypt`), renewed by `certbot.timer`; certificate in `/etc/letsencrypt/live/darkroom.jerome-arfouche.ca/` |
| Runs as | `forge` |

No daemons, cron jobs or persistent volume content.

## Files here

| File | Purpose | Applied how |
|---|---|---|
| `nginx.conf` | The vhost (`/etc/nginx/sites-available/darkroom.jerome-arfouche.ca`) | By hand; `./snapshot.sh` flags drift |
| `manifest`, `snapshot.sh` | What to compare with the server, and the script | `./snapshot.sh` |

## Deploy

1. Push to `master` -> `checks` (lint, build), which uploads `dist/` as the `release` artifact -> the `deploy` job
   (environment `production`) pipes it over SSH to `forge@<host>` running the forced command `deploy darkroom`
   (`~/Code/util/infra/deploy/`, key `DEPLOY_SSH_KEY`, host key pinned in `DEPLOY_KNOWN_HOSTS`, host in the
   variable `DEPLOY_HOST`).
2. `deploy` unpacks into `/home/forge/darkroom-timer/releases/<timestamp>/`, swaps `current`, runs the local health
   check and rolls back if it fails. 4 releases are kept. Nothing is built on the server and nothing needs a reload.
3. Rollback: `ssh` with the same key and the command `rollback`, or redeploy an older commit.

`deploy.conf` is the server's `/etc/deploy/apps/darkroom.conf` (`./snapshot.sh` checks it).

## nginx

`nginx.conf` is self-contained (it also holds the `www` → apex redirect and the port 80 → https redirect) apart from the shared `snippets/bot-mitigation.conf` and the
`darkroom_api` rate-limit zone (commented out), both from `~/Code/util/infra/nginx/`. It serves
`/home/forge/darkroom-timer/current`, with `gzip_static`, `expires 1y; immutable` for
`/assets/`, `no-cache` for `index.html`, and an SPA fallback to `/index.html`.

The vhost carries its own TLS and headers (no includes from Forge): TLS 1.2/1.3 only with the same ciphers and `dhparams.pem`, `X-Frame-Options`, `X-Content-Type-Options`
and `Referrer-Policy` headers. Locations that set their own `Cache-Control` inherit them through
`add_header_inherit merge`, set droplet-wide in `~/Code/util/infra/nginx/conf.d/security-headers.conf`. Dotfiles are already dropped by the shared
`snippets/bot-mitigation.conf` (a second `location` for them would fail `nginx -t` as a duplicate). HSTS comes
from the same shared `security-headers.conf`.

## TLS (certbot)

The certificate covers `darkroom.jerome-arfouche.ca` and `www.darkroom.jerome-arfouche.ca` (the `www` server in
`nginx.conf` uses it too). Certbot renews through the webroot `/home/forge/.letsencrypt`, served
by the `^~ /.well-known/acme-challenge/` location (`root`, so tokens live under `.well-known/acme-challenge/`), and
reloads nginx through a deploy hook. HSTS is on for this host, so a lapsed certificate locks visitors out: watch
`certbot renew --dry-run` and an SSL-expiry monitor.

Setup (as root, once; the `nginx.conf` here must be installed first, see the runbook in the PR that added this):

```bash
certbot certonly --webroot -w /home/forge/.letsencrypt \
  -d darkroom.jerome-arfouche.ca -d www.darkroom.jerome-arfouche.ca \
  --deploy-hook 'systemctl reload nginx' -m <email> --agree-tos
certbot renew --dry-run
```
