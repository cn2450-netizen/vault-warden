# Vaultwarden on Debian 13

Docker Compose deployment of [Vaultwarden](https://github.com/dani-garcia/vaultwarden) (an
unofficial, self-hosted Bitwarden-compatible server) on the same Debian 13 host as the
[Plex](https://github.com/cn2450-netizen/plex) and
[Immich](https://github.com/cn2450-netizen/immich) deployments — see those repos for the
base OS setup, Docker install, and NFS mount reliability fixes this deployment also relies
on. No GPU involved here; this README covers what's specific to Vaultwarden.

All IPs/domains below are placeholders:
- `<DOCKER_HOST_IP>` — the Debian VM running Vaultwarden (and Plex/Immich)
- `<NAS_IP>` — the TrueNAS box hosting the data
- `vault.example.com` — your actual domain, proxied through your own reverse proxy

## Directory convention

- `/opt/vaultwarden` — compose file, local SQLite DB + RSA keys
- `/mnt/vaultwarden` — NFS-backed `attachments/`/`sends/` only — see
  [`nas/dataset-and-export.md`](nas/dataset-and-export.md) for why this mount carries
  comparatively little data in practice.

## Why the database stays local

Same reasoning as Plex's config and Immich's Postgres: SQLite over NFS risks file-locking
issues and corruption. Vaultwarden's actual vault contents (passwords, notes, TOTP seeds)
live as rows in that database, not as separate files — so keeping it local isn't a partial
half-measure, it covers the overwhelming majority of what the app stores. Only file-based
extras (attachments, Sends) go on the NAS.

## TLS is not optional here

Unlike Plex/Immich, Bitwarden-compatible clients (browser extensions, mobile apps, desktop
apps) **require HTTPS** to connect to a self-hosted server (except localhost). This
deployment does not include a reverse proxy — it's designed to sit behind an existing one
(in this case, an nginx-proxy-manager instance already running elsewhere on the network) that
handles TLS termination and forwards plain HTTP to Vaultwarden's exposed port.

If you don't already have a reverse proxy, the ecosystem's own docs
(https://github.com/dani-garcia/vaultwarden/wiki/Enabling-HTTPS) cover adding one directly
in front of a Vaultwarden deployment (Caddy is the simplest option for automatic cert
management).

## NAS-side configuration

See [`nas/dataset-and-export.md`](nas/dataset-and-export.md).

## Mounting the NFS share

```bash
mkdir -p /mnt/vaultwarden
```

Add the line from [`fstab.example`](fstab.example) (with your real NAS IP) to `/etc/fstab`,
then `systemctl daemon-reload && mount -a`. If the shared `trigger-nfs-mounts.service`
boot-race fix from the `plex` repo is already set up on this host, just add `/mnt/vaultwarden`
to its `ExecStart` line (see [`systemd/`](systemd/) here for the updated version) rather than
installing it twice.

```bash
mkdir -p /mnt/vaultwarden/attachments /mnt/vaultwarden/sends
chown <docker-host-user>:<docker-host-user> /mnt/vaultwarden
```

## Admin token

Vaultwarden's `/admin` panel authenticates with a single token, not an email/password. Don't
store it in plaintext — Vaultwarden itself warns about this on startup if you do.

**Generate the Argon2id hash using the standalone `argon2` CLI**, not Vaultwarden's own
`vaultwarden hash` subcommand — that one requires an interactive TTY for masked password
entry, which doesn't work over a scripted/automated deployment (`docker exec -i` piping a
password to it fails with `Os { code: 6, ... "No such device or address" }`, since it's
trying to open `/dev/tty` directly).

```bash
apt install -y argon2

# generate a random salt, then hash your chosen plaintext token with the same
# parameters Vaultwarden's own "bitwarden" preset uses (64MiB memory, 3 iterations,
# 4 threads):
SALT=$(openssl rand -hex 16)
echo -n 'your-plaintext-admin-token' | argon2 "$SALT" -id -v 13 -m 16 -t 3 -p 4 -e
```

That outputs a PHC-format string like:
```
$argon2id$v=19$m=65536,t=3,p=4$<salt-base64>$<hash-base64>
```

**Gotcha when putting this in `.env`:** Docker Compose reads a `.env` file sitting next to
`docker-compose.yml` for *its own* variable substitution pass, separately from passing values
into the container via `env_file:`. Bare `$word` sequences (not just `${word}`) are valid
Compose interpolation syntax, so a raw Argon2 hash's `$` signs get misinterpreted as variable
references — Compose logs a wall of `"the ... variable is not set"` warnings and the value
that actually reaches the container ends up mangled/blank. **Escape every `$` as `$$`** in the
`.env` file itself (see [`.env.example`](.env.example)); Docker un-escapes it back to a single
`$` before the container ever sees it. Verify with:

```bash
docker exec vaultwarden printenv ADMIN_TOKEN
# should print the real single-$ hash, not a blank/mangled value, with no compose warnings
```

The plaintext token you hashed is what you actually type into `/admin` to log in — the hash
is only what's stored.

## Email (SMTP)

Used for signup verification, invite emails, password hint requests, and new-device alerts.
This deployment uses Gmail as the relay, which requires an **App Password** (not your normal
Gmail password) — Google requires this for any third-party SMTP client once 2-Step
Verification is enabled (and 2-Step Verification itself is required to generate one):

1. Enable 2-Step Verification: `myaccount.google.com/security`
2. Generate an App Password: `myaccount.google.com/apppasswords` — name it, select "Mail",
   copy the 16-character result (shown once)
3. Set `SMTP_USERNAME`/`SMTP_FROM` to your Gmail address and `SMTP_PASSWORD` to that app
   password in `.env` (see [`.env.example`](.env.example))

**Test it actually works** before relying on it: log into `/admin` → **Diagnostics** page →
use the built-in "Test email" tool to send a real message through the configured SMTP
settings. Startup logs won't show SMTP errors — Vaultwarden doesn't validate credentials
until it actually tries to send.

## Invite-only setup

`SIGNUPS_ALLOWED=true` only long enough to create the first (your own) account through the
normal signup page — verify login works, then set it to `false` and redeploy. This removes
the public "Create Account" link, but does **not** block you from adding more people:
Vaultwarden's admin panel can still invite specific people by email even with signups
disabled, governed by a separate `INVITATIONS_ALLOWED` setting (defaults to `true`, not set
explicitly in this deployment). To invite someone:

1. `/admin` → **Users** → enter their email → **Invite**
2. They receive an email (via the SMTP config above) with a link to set their own account
   and master password
3. Their account shows as active in the admin Users list once they complete it

This gives genuine invite-only behavior — nobody can self-register by finding the URL, but
you can still add people deliberately.

## Deploy

```bash
mkdir -p /opt/vaultwarden/data
cp docker-compose.yml /opt/vaultwarden/
cp .env.example /opt/vaultwarden/.env   # then fill in real values per the sections above
chmod 600 /opt/vaultwarden/.env

cd /opt/vaultwarden
docker compose up -d
```

Verify:
```bash
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080         # main app
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/admin   # admin panel
```
Both should return `200`. Point your reverse proxy's target at `<DOCKER_HOST_IP>:8080`.

**Reverse proxy WebSocket support:** `WEBSOCKET_ENABLED=true` on the container side only
covers half of this — Vaultwarden uses WebSockets for real-time sync across devices, and most
reverse proxies don't forward WebSocket upgrade requests by default. Whatever's terminating
TLS in front of this needs its own WebSocket-support setting enabled for that proxy host
(e.g. nginx-proxy-manager has an explicit "Websockets Support" toggle per proxy host), or
sync silently falls back to polling instead of failing loudly.

## Migrating from another password manager

Bitwarden's import tool (web vault → **Tools → Import Data**, not the browser extension —
the importer only lives in the full web UI) has purpose-built importers for a long list of
other password managers, not just a generic CSV mapping. Worth checking the format dropdown
for your specific source before assuming you need to hand-convert a CSV — e.g. migrating from
Passbolt, its export tool can produce either a Bitwarden-formatted CSV directly, or a KDBX
file (KeePass format, also natively supported by Bitwarden's importer) if CSV export isn't
available in your Passbolt version (cleartext CSV export was removed by default in Passbolt
5.10+). KDBX has one lossy quirk worth knowing about beforehand: it only supports one note
field per entry, so if a source entry has both a separate Description and a Note, the
Description gets dropped in favor of the Note during export.
