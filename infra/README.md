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
| `forge_deploy.sh` | The deploy script — identical to the one in Forge's *Deploy Script* box | Keep the two in step by hand (it isn't on the server, so `snapshot.sh` can't check it) |
| `nginx.conf` | The vhost (`/etc/nginx/sites-available/darkroom.jerome-arfouche.ca`) | By hand; `./snapshot.sh` flags drift |
| `forge-conf/` | Forge-generated includes, read-only reference (see below) | Refreshed by `./snapshot.sh` — except `before/ssl_redirect.conf` (hand-edited to `include snippets/http-redirect.conf`) and `before/redirect.conf` (hand-edited to the certbot certificate paths), which are `check` files: Forge may regenerate them, re-apply if `./snapshot.sh` shows DRIFT |
| `env.example` | Names of the variables in the server-side `.env` | — |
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
`forge_deploy.sh` is the old Forge script, kept until Forge is removed.

## nginx

`nginx.conf` is self-contained apart from the shared `snippets/bot-mitigation.conf` and the
`darkroom_api` rate-limit zone (commented out), both from `~/Code/util/infra/nginx/`. It serves
`/home/forge/darkroom.jerome-arfouche.ca/dist`, with `gzip_static`, `expires 1y; immutable` for
`/assets/`, `no-cache` for `index.html`, and an SPA fallback to `/index.html`.

Unlike the other apps it has no Forge `site.conf` include, so the vhost carries what that file would
provide: TLS 1.2/1.3 only with the same ciphers and `dhparams.pem`, `X-Frame-Options`, `X-Content-Type-Options`
and `Referrer-Policy` headers. Locations that set their own `Cache-Control` inherit them through
`add_header_inherit merge`, set droplet-wide in `~/Code/util/infra/nginx/conf.d/security-headers.conf`. Dotfiles are already dropped by the shared
`snippets/bot-mitigation.conf` (a second `location` for them would fail `nginx -t` as a duplicate). HSTS comes
from the same shared `security-headers.conf`.

`forge-conf/` holds what Forge generated for this site:

- `before/redirect.conf` (`www.darkroom…` → apex, 301) and `before/ssl_redirect.conf` (port 80 → https, 301), included at the top of the vhost.
- `server/letsencrypt_challenge.conf` — serves ACME challenges from `/home/forge/.letsencrypt`. The vhost has its own copy of this location, so this one is redundant.
- `server/redirect_rules.conf` — a Forge "redirect" rule sending everything to `https://jerome-arfouche.ca/darkroom` (301). **It is not included by the vhost, so it has no effect today.** If the app is ever moved under the portfolio domain, this is the rule that was prepared for it.

## TLS (certbot)

The certificate covers `darkroom.jerome-arfouche.ca` and `www.darkroom.jerome-arfouche.ca` (the `www` server in
`forge-conf/before/redirect.conf` uses it too). Certbot renews through the webroot `/home/forge/.letsencrypt`, served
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

Forge's renewal job for this site (`/etc/cron.d/letsencrypt-renew-2808880`, script `/root/.letsencrypt-renew/2794764`)
is removed after cutover; it would otherwise rewrite the vhost's certificate paths.

## Leaving Forge — what needs a new owner

- **Deploy trigger** — replace the curl in `ci.yml` with SSH as `forge` running the deploy script and its exit status. The script already needs no sudo and no reload.
- **vhost includes** — inline the two `before/` redirect files and drop the `# FORGE …` include lines.
- **Atomic deploys** (optional) — build into a new directory and swap, as the release-based apps do.
