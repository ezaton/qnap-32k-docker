# QNAP deployment details for the jammy NextCloud image

Everything here is specific to running the Ubuntu 22.04 (jammy) images from
this repo on a QNAP with Container Station (TS-231P3 / AL314 / armv7).

Images:

- `etzion/nextcloud-ubuntu-armv7` — NextCloud 35 + PHP 8.3-FPM + nginx
- `etzion/mariadb-ubuntu-armv7` — MariaDB 10.6

## The two docker daemons

| Daemon | Socket | Bridge | Notes |
|--------|--------|--------|-------|
| `system-docker` (Container Station) | `/var/run/system-docker.sock` | `docker0` 10.0.5.0/24 | the one to use |
| user-docker | `/var/run/docker.sock` | `lxcbr0` 10.0.3.0/24, TLS 2376 | not needed here |

Use this client for `system-docker`:

```bash
DC=/share/CACHEDEV1_DATA/.qpkg/container-station/bin/system-docker
```

## Recommended: docker-compose (NextCloud + MariaDB)

A ready-to-use compose file lives in this directory
([`docker-compose.yml`](./docker-compose.yml)). It is the supported
multi-user deployment:

```bash
DC=/share/CACHEDEV1_DATA/.qpkg/container-station/bin/system-docker
mkdir -p /share/CACHEDEV1_DATA/nextcloud_data \
         /share/CACHEDEV1_DATA/nextcloud-mariadb \
         /share/CACHEDEV1_DATA/nextcloud_config
$DC pull etzion/mariadb-ubuntu-armv7:latest
$DC pull etzion/nextcloud-ubuntu-armv7:latest
$DC compose -f /path/to/nextcloud-ubuntu/docker-compose.yml up -d
```

Two QNAP specifics baked into the compose file:

- publish on **8080:80** — QNAP's built-in Web Server owns port 80;
- `TZ=Asia/Jerusalem` — `Israel` is not a valid tzdata ID.

**Persist the config volume.** `config.php` holds the DB credentials plus the
instance passwordsalt/secret. Losing it on a container recreate is not
automatically recoverable: the entrypoint detects an already-installed
database with a missing `config.php` and fails loudly rather than
reinstalling.

## Plain `docker run` (SQLite, single user)

For a throwaway/single-user instance without a database container:

```bash
DC=/share/CACHEDEV1_DATA/.qpkg/container-station/bin/system-docker
$DC run -d --name nc \
  -p 8080:80 \
  -v /share/CACHEDEV1_DATA/nextcloud_data:/var/www/nextcloud/data \
  -e NEXTCLOUD_ADMIN_USER=admin \
  -e NEXTCLOUD_ADMIN_PASSWORD=changeme \
  -e NEXTCLOUD_TRUSTED_DOMAINS=nc.home.local \
  etzion/nextcloud-ubuntu-armv7:latest
```

For MariaDB instead of SQLite, pass `DB_TYPE=mysql` plus
`MYSQL_HOST` / `MYSQL_DATABASE` / `MYSQL_USER` / `MYSQL_PASSWORD` (see the
compose file for the exact wiring; on `system-docker` networks the compose
service name resolves as a hostname).

## HTTPS (reverse proxy / QNAP web server)

Put nginx in front (QNAP's Web Server, or an `nginx-proxy` container) and add:

```bash
-e NEXTCLOUD_TRUSTED_DOMAINS=nc.yourdomain.com \
-e OVERWRITEPROTOCOL=https
```

Then point your proxy at `http://192.168.0.12:8080`.

## cron / background jobs

The entrypoint starts a **background-job scheduler loop**: every 5 minutes it
runs `cron.php` as `www-data` inside the container. Design notes:

* **Sequential by construction** — the loop sleeps first and runs one job pass
  at a time; a slow pass (PHP `max_execution_time=600` caps it at 10 min) just
  delays the next one, no overlapping runs.
* **Self-guarding** — `cron.php` itself skips when an upgrade is pending or the
  instance is in maintenance mode (see `core/Service/CronService.php`), and the
  loop skips entirely until `config/config.php` exists (first-run wizard).
* **Mode flip is automatic** — Nextcloud stores the mode in *appconfig*
  (`backgroundjobs_mode`, default `ajax`). The first CLI run of `cron.php`
  flips it to `cron` on its own; no manual `occ config:system:set` is needed
  (that key doesn't exist in system config anyway). Verify with:
  ```bash
  ./occ config:app:get core backgroundjobs_mode   # → cron
  ./occ config:app:get core lastcron              # → unix timestamp
  ```
* **Failures** are appended to `/var/log/nextcloud-cron.log` inside the
  container (`$DC exec <nc-container> cat /var/log/nextcloud-cron.log`);
  successes are silent.
* A cron *package* was deliberately **not** installed: it would add binaries
  that need re-verifying for the 32 KB-page alignment gate, and the default
  `www-data` shell is `nologin`. The sleep-loop reuses the proven `setpriv`
  identity drop the image already uses.

(Note: `gosu` is unusable on this kernel — the Go runtime panics with
`unaligned 64-bit atomic operation` — so use `setpriv`, as the image does.)

## occ from the NAS shell (scripts/occ wrapper)

`scripts/occ` in this repo is a small POSIX-sh wrapper that runs NextCloud's
`occ` admin command inside the running container — no `docker exec` ceremony:

```bash
# deploy: copy next to the compose file on the NAS
scp scripts/occ admin@<nas>:/share/CACHEDEV1_DATA/Container/<compose-dir>/occ
chmod +x occ

cd /share/CACHEDEV1_DATA/Container/<compose-dir>
./occ status
./occ config:app:get core backgroundjobs_mode
./occ config:system:get trusted_domains
./occ files:scan --all
./occ user:add --password-from-env alice
```

How it works:

* **Container auto-detection** — finds the running container by image
  (`nextcloud-ubuntu-armv7`), so it works whether the compose file sets
  `container_name: nextcloud` or leaves the project-default name
  (e.g. `n8n-docker-nextcloud-1`). Override with `NC_CONTAINER=<name>`.
* **system-docker discovery** — uses
  `/share/CACHEDEV1_DATA/.qpkg/container-station/bin/system-docker`, falling
  back to `system-docker`/`docker` on `PATH`. Override with `SYSTEM_DOCKER=<path>`.
* **Runs as `www-data`** via `setpriv` (same identity drop the entrypoint
  uses), with the working directory set to `/var/www/nextcloud` — `occ`
  resolves the plain filename relative to cwd, so it can be launched from any
  directory on the NAS.
* **TTY passthrough** — interactive commands (e.g. `user:add` prompts) get a
  TTY when stdin/stdout are terminals; silent when piped or run from scripts.

## Troubleshooting

* **Container won't start / error 139** — the jammy base was measured
  exhaustively clean for the 32 KB-page kernel (732 base ELFs + 218/218
  closure packages, 0 broken), so this should not happen. If it does, check
  in order:
  1. **Wrong-architecture image.** Verify the pulled image is really 32-bit
     ARM:
     ```bash
     $DC image inspect etzion/nextcloud-ubuntu-armv7 --format '{{.Architecture}}'  # must print: arm
     ```
     If it prints `amd64`, rebuild with `--platform linux/arm/v7`.
  2. **Official images.** `library/mariadb` has no `linux/arm/v7` manifest,
     and Alpine ≥ 3.18 / Debian bookworm / Ubuntu 24.04 binaries are 4 KB-aligned
     and segfault — stick to the `-ubuntu-armv7` images from this repo.
  3. **Check what the kernel actually saw:**
     ```bash
     dmesg | grep -iE 'segfault|traps' | tail
     $DC inspect <container> --format '{{.State.ExitCode}} {{.State.Error}}'
     ```
* **Entrypoint diagnostics** — the entrypoint prints a `[nc-entrypoint]`
  marker per phase, so a failed start shows where it stopped:
  ```bash
  $DC logs nc
  ```
* **"Untrusted domain" warning page** — add every hostname/IP you browse with
  to `NEXTCLOUD_TRUSTED_DOMAINS` (comma-separated, no scheme, no port), then
  recreate the container — the entrypoint reapplies the list on every start.
* **php-fpm not starting** — check `/var/log/php-fpm-error.log` inside the
  container; confirm `www-data` owns `/var/www/nextcloud`. Restart:
  ```bash
  $DC restart nc
  ```
* **Permission errors writing data** — the entrypoint `chown`s the data dir on
  startup; if a volume is owned by another user, fix the host dir ownership to
  match the container `www-data`.
* **Slow on armv7** — the TS-231P3 is a modest CPU; keep the data volume on
  fast storage and don't over-size `memory_limit`.

## Updating

Security updates arrive via the weekly CI rebuilds
(`.github/workflows/build-nextcloud-ubuntu.yml` and
`build-mariadb-ubuntu.yml`); NextCloud version bumps come from
`check-updates-ubuntu.yml`. To update a running instance:

```bash
$DC pull etzion/nextcloud-ubuntu-armv7:latest
$DC stop nc && $DC rm nc
$DC run -d --name nc ... <same flags/volumes as before> ...
```

The entrypoint detects the version diff between the image and the installed
instance and runs `occ upgrade` automatically on start (data and config
volumes unchanged). Jammy standard security updates run until 04/2027
(Ubuntu Pro ESM to 04/2032).