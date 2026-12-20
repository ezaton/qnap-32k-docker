# MariaDB on Ubuntu 22.04 jammy (QNAP armv7, 32 KB pages)

MariaDB 10.6 image for QNAP NAS devices with ARMv7 CPUs and 32 KB kernel
pages (TS-231P3 / AL314 class).

| Image | Contents |
|-------|----------|
| `etzion/mariadb-ubuntu-armv7` | MariaDB 10.6 (jammy `mariadb-server-10.6`), tag `latest` |

There is **no existing jammy-based MariaDB armv7 image on Docker Hub** — the
official `library/mariadb` publishes no `linux/arm/v7` manifest — hence this
custom build.

## Why ubuntu:22.04

QNAP's 32-bit ARM kernel on these models uses 32 KB pages and can only load
ELF segments aligned to that page size; misaligned binaries die instantly
with **error 139 and no logs**. Ubuntu 22.04 was measured exhaustively for
this constraint: 732 base-image ELFs and the full MariaDB 10.6 dependency
closure (98/98 packages) are 64 KB-aligned — 0 broken. Debian trixie was
measured and rejected (its base image itself ships broken ELFs, including
`libaio1t64` → mariadbd). Full evidence and methodology:
[`../nextcloud-ubuntu/README.md`](../nextcloud-ubuntu/README.md) and the QNAP
FAQ: ["Why do the installed third-party containers not run successfully on
specific 32-bit ARM devices?"](https://www.qnap.com/en/how-to/faq/article/why-do-the-installed-third-party-containers-not-run-successfully-on-specific-32-bit-arm-devices)

## Usage

Environment variables follow the official MariaDB image names:

| Variable | Purpose |
|----------|---------|
| `MARIADB_ROOT_PASSWORD` | root password set on first run (optional) |
| `MARIADB_DATABASE` | database created on first run |
| `MARIADB_USER` / `MARIADB_PASSWORD` | app user + password created on first run |

```yaml
services:
  mariadb:
    image: etzion/mariadb-ubuntu-armv7:latest
    container_name: my-mariadb
    restart: unless-stopped
    environment:
      - MARIADB_ROOT_PASSWORD=changeme-root   # change this!
      - MARIADB_DATABASE=appdb
      - MARIADB_USER=appuser
      - MARIADB_PASSWORD=changeme-app         # change this!
    volumes:
      - /share/CACHEDEV1_DATA/my-mariadb:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mariadb-admin", "ping", "--silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s
```

Runtime notes:

- The root account keeps `unix_socket` auth **in addition to** any
  `MARIADB_ROOT_PASSWORD`, so `mariadb-admin ping` healthchecks work
  passwordless via `$DC exec`.
- On QNAP use the Container Station client:
  `DC=/share/CACHEDEV1_DATA/.qpkg/container-station/bin/system-docker`.
- Persist the data volume — the entrypoint only initializes/bootstraps on
  first run (empty datadir); existing data is reused as-is.

A working NextCloud + MariaDB compose stack lives in
[`../nextcloud-ubuntu/docker-compose.yml`](../nextcloud-ubuntu/docker-compose.yml).

## Security rebuilds

`.github/workflows/build-mariadb-ubuntu.yml` rebuilds and pushes the image
weekly (Monday 04:53 UTC, staggered vs. the NextCloud build at 04:37 UTC)
with `--pull` + a CACHEBUST build-arg, so security-patched MariaDB packages
from jammy / jammy-security / jammy-updates land automatically — no version
pins. Jammy standard security updates run until 04/2027 (Ubuntu Pro ESM to
04/2032). To update a running instance: pull the new image, recreate the
container with the same data volume.

## Manual build

```bash
cd mariadb-ubuntu
REG=etzion ./build-and-push.sh          # builds + pushes etzion/mariadb-ubuntu-armv7:latest
```

Uses the `qnap-armv7` docker-container buildx builder with QEMU; without
`REG` the image is built locally only. CI can also be triggered manually via
`workflow_dispatch`.

## Layout

```
mariadb-ubuntu/
  Dockerfile           ubuntu:22.04 + mariadb-server-10.6 (CACHEBUST arg)
  entrypoint.sh        init, db/user bootstrap, multi-auth root, exec mariadbd
  README.md            this file
  build-and-push.sh    REG=etzion ./build-and-push.sh [IMAGE_NAME] [TAG]
```