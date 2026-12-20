# qnap-32k-docker

**Docker images that actually run on QNAP's 32-bit ARM NAS** — the TS-x31P /
TS-x31X / TS-x31KX / TS-x31XU / TS-x31XeU / TS-x35 models whose kernels use
**32 KB memory pages**, where most published armv7 containers die on startup
with segmentation faults.

![Docker](https://img.shields.io/badge/Docker-ARMv7-2496ED?logo=docker)
![QNAP](https://img.shields.io/badge/QNAP-32--bit%20ARM-00A3E0)
![License](https://img.shields.io/badge/License-GPL--2.0-blue.svg)

## 🎯 Purpose

QNAP moved these devices to a **32 KB kernel page size** — their own FAQ:
["Why do the installed third-party containers not run successfully on specific
32-bit ARM devices?"](https://www.qnap.com/en/how-to/faq/article/why-do-the-installed-third-party-containers-not-run-successfully-on-specific-32-bit-arm-devices)
documents that the change "could limit the container's access to memory" and
causes third-party containers to crash. Almost every published armv7 image is
linked for standard 4 KB pages, so on these NAS containers segfault instantly —
often with **error 139 and no logs at all**.

This repository collects **verified, rebuildable images** for those devices,
plus the measurement work that establishes which base OSes can work at all:

- ✅ **NextCloud 35 + MariaDB 10.6 on Ubuntu 22.04 jammy** — the recommended, actively maintained stack, with automated weekly security rebuilds
- 🧊 **n8n** — frozen legacy variant (inherited from the upstream fork; root `Dockerfile`)
- 🔜 more apps to come — the same method (measure the base, fix the alignment, automate rebuilds) applies to every addition

## 🎯 Problem Solved

Official n8n images (and many other services) crash on ARMv7 processors with 32KB pagesize because native modules like `better-sqlite3` and `sqlite3` are precompiled for the standard 4KB page size.

**Common symptoms:**
- Segmentation fault (error 139)
- Bus error
- n8n exits immediately after starting

**Solution:** images in this repo are built or relinked so every ELF segment
satisfies the 32 KB kernel's alignment rule (see [Under the hood](#-under-the-hood--why-most-images-fail-here) below).

## 📦 What's in this repo

| Directory | Docker Hub image | Base | Status |
|-----------|-----------------|------|--------|
| `nextcloud-ubuntu/` | `etzion/nextcloud-ubuntu-armv7` — NextCloud 35.x + PHP 8.3-FPM + nginx | ubuntu:22.04 | ✅ **Recommended** — actively maintained |
| `mariadb-ubuntu/` | `etzion/mariadb-ubuntu-armv7` — MariaDB 10.6 | ubuntu:22.04 | ✅ **Recommended** — actively maintained |
| root `Dockerfile` | `etzion/n8n-armv7` — n8n, native modules recompiled for 32K | node:20-bookworm | 🧊 Legacy (inherited from the upstream fork; base bumped after bullseye EOL) |

> The former Alpine 3.17 directories (`nextcloud/`, `mariadb/`) were removed
> from this repo — Alpine 3.17 is EOL. Their images (`etzion/nextcloud-armv7`,
> `etzion/nextcloud-base-armv7`, `etzion/mariadb-armv7`) remain published on
> Docker Hub for existing deployments, but are no longer built or maintained.

Deployment guides: [`nextcloud-ubuntu/qnap-deploy.md`](nextcloud-ubuntu/qnap-deploy.md)
(QNAP Container Station specifics & troubleshooting) and
[`nextcloud-ubuntu/docker-compose.yml`](nextcloud-ubuntu/docker-compose.yml)
(NextCloud + MariaDB stack). The n8n quick start below documents the legacy
`etzion/n8n-armv7` image.

[`scripts/occ`](scripts/occ) is a small wrapper for running NextCloud's `occ`
admin command from the QNAP SSH shell — copy it next to your compose file
(`chmod +x occ`) and run e.g. `./occ status`, `./occ files:scan --all`. It
finds the running NextCloud container automatically and drops to `www-data`
inside it. See [`qnap-deploy.md`](nextcloud-ubuntu/qnap-deploy.md) for details.

## 📋 Compatible Hardware

| Component | Specification |
|-----------|---------------|
| **CPU** | Alpine AL314 Quad-core ARM Cortex-A15 @ 1.70GHz |
| **Architecture** | ARMv7 (32-bit) with 32KB pagesize |
| **RAM** | 4GB minimum |
| **Tested Models** | QNAP TS-231P3 (NextCloud stack, kernel 4.2.8), TS-431P3 (n8n) |
| **Firmware** | QTS 5.2.5+ |

## 🚀 Quick Start

### Option 1: Docker Hub (Recommended)

```bash
# SSH into your QNAP NAS
ssh admin@YOUR_NAS_IP

# Create data directory
mkdir -p /share/Container/n8ndata
chown -R 1000:1000 /share/Container/n8ndata

# Download docker-compose.yml
cd /share/Container
mkdir n8n-docker && cd n8n-docker
wget https://raw.githubusercontent.com/ezaton/qnap-32k-docker/main/docker-compose.yml

# Edit WEBHOOK_URL with your IP
nano docker-compose.yml

# Deploy
docker-compose up -d

# View logs
docker logs -f n8n
```

Access at `http://YOUR_NAS_IP:5678`

### Option 2: Manual Pull

```bash
docker pull etzion/n8n-armv7:latest
docker run -d \\
  --name n8n \\
  --restart unless-stopped \\
  --network host \\
  -e N8N_PORT=5678 \\
  -e GENERIC_TIMEZONE=Europe/Madrid \\
  -v /share/Container/n8ndata:/home/node/.n8n \\
  etzion/n8n-armv7:latest
```

## 📄 docker-compose.yml

```yaml
services:
  n8n:
    image: etzion/n8n-armv7:latest
    container_name: n8n
    restart: unless-stopped
    network_mode: host
    environment:
      - NODE_ENV=production
      - N8N_PORT=5678
      - N8N_HOST=0.0.0.0
      - GENERIC_TIMEZONE=Europe/Madrid
      - TZ=Europe/Madrid
      - WEBHOOK_URL=http://10.8.0.1:5678  # Adjust to your NAS IP
      - N8N_DIAGNOSTICS_ENABLED=false
      - N8N_PERSONALIZATION_ENABLED=false
      - LD_PRELOAD=
      # Optional: Basic authentication
      # - N8N_BASIC_AUTH_ACTIVE=true
      # - N8N_BASIC_AUTH_USER=admin
      # - N8N_BASIC_AUTH_PASSWORD=changeme
    volumes:
      - /share/Container/n8ndata:/home/node/.n8n
```

### With MariaDB (external database, recommended for production)

The SQLite default is fine for single-user setups, but for multi-user or
high-workflow-volume use, run n8n against an external **MariaDB**. The compose
file in this repo (`docker-compose.yml`) already includes both services and
both use host networking.

> ⚠️ **Do not use the official `mariadb` image on these NAS.** It publishes
> no `linux/arm/v7` manifest (only amd64/arm64/ppc64le/s390x) and its
> `-alpine` variants no longer exist — on ARMv7 it fails to pull or dies
> instantly with **error 139 and no logs**. Use `etzion/mariadb-ubuntu-armv7`
> instead: MariaDB 10.6 on Ubuntu 22.04 jammy (measured clean for 32 KB-page
> kernels). Build/push it with `mariadb-ubuntu/build-and-push.sh` or let the
> CI pipeline (`build-mariadb-ubuntu.yml`) do it.

```yaml
services:
  mariadb:
    image: etzion/mariadb-ubuntu-armv7:latest   # jammy build (official mariadb has no armv7)
    container_name: n8n-mariadb
    restart: unless-stopped
    network_mode: host
    environment:
      - MARIADB_ROOT_PASSWORD=changeme-root   # change this!
      - MARIADB_DATABASE=n8n
      - MARIADB_USER=n8n
      - MARIADB_PASSWORD=changeme-n8n         # change this!
    volumes:
      - /share/Container/n8n-mariadb:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mariadb-admin", "ping", "--silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  n8n:
    image: etzion/n8n-armv7:latest
    container_name: n8n
    restart: unless-stopped
    network_mode: host
    depends_on:
      mariadb:
        condition: service_healthy
    environment:
      - NODE_ENV=production
      - N8N_PORT=5678
      - N8N_HOST=0.0.0.0
      - GENERIC_TIMEZONE=Europe/Madrid
      - TZ=Europe/Madrid
      - WEBHOOK_URL=http://10.8.0.1:5678  # Adjust to your NAS IP
      - LD_PRELOAD=                       # CRITICAL: disables jemalloc on ARM
      # --- External database (MariaDB) ---
      - DB_TYPE=mysqldb
      - DB_MYSQL_HOST=127.0.0.1           # host network -> MariaDB on localhost
      - DB_MYSQL_PORT=3306
      - DB_MYSQL_USER=n8n
      - DB_MYSQL_PASSWORD=changeme-n8n    # must match MARIADB_PASSWORD above
      - DB_MYSQL_DATABASE=n8n
    volumes:
      - /share/Container/n8ndata:/home/node/.n8n
```

Deploy it:

```bash
mkdir -p /share/Container/n8ndata /share/Container/n8n-mariadb
cd /share/Container/n8n-docker
docker-compose up -d
docker logs -f n8n
```

> n8n creates its tables automatically on first start. Your credentials are
> then stored in MariaDB instead of the SQLite file in `/home/node/.n8n`.

### Test Environment (Port 5679)

```yaml
services:
  n8n-test:
    image: etzion/n8n-armv7:latest
    container_name: n8n-test-2026
    restart: unless-stopped
    network_mode: host
    environment:
      - NODE_ENV=production
      - N8N_PORT=5679
      - N8N_HOST=0.0.0.0
      - GENERIC_TIMEZONE=Europe/Madrid
      - TZ=Europe/Madrid
      - WEBHOOK_URL=http://10.8.0.1:5679
      - N8N_DIAGNOSTICS_ENABLED=false
      - N8N_PERSONALIZATION_ENABLED=false
      - LD_PRELOAD=
    volumes:
      - /share/Container/n8ntest2026:/home/node/.n8n
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
```

## 🐳 NextCloud on Ubuntu 22.04 jammy (recommended)

Earlier Alpine-3.17-based NextCloud/MariaDB images worked on these NAS, but
Alpine 3.17 is EOL and those builds were removed from the repo. The jammy-
based images — in `nextcloud-ubuntu/` and `mariadb-ubuntu/` — are the
recommended stack:

- ubuntu:22.04 was measured exhaustively for the 32 KB-page kernel constraint:
  732 base-image ELFs and 218/218 packages across the MariaDB 10.6 + PHP 8.3 +
  nginx closures are 64 KB-aligned (0 broken). (Debian trixie was measured and
  REJECTED — see [Under the hood](#-under-the-hood--why-most-images-fail-here).)
- Security updates until **April 2027** (Ubuntu Pro ESM until April 2032,
  free for <= 5 machines).
- MariaDB 10.6, nginx 1.18 and PHP 8.3 (ondrej PPA) are prebuilt armhf
  packages → images build in minutes (no QEMU compilation), and the weekly CI
  rebuild picks up apt security updates automatically.

| Image | Base | Contents |
|-------|------|----------|
| `etzion/nextcloud-ubuntu-armv7` | ubuntu:22.04 | NextCloud 35.x + PHP 8.3-FPM + nginx |
| `etzion/mariadb-ubuntu-armv7` | ubuntu:22.04 | MariaDB 10.6 |

Details, compose example and build scripts: [`nextcloud-ubuntu/`](nextcloud-ubuntu/).
CI: `.github/workflows/build-nextcloud-ubuntu.yml` and
`.github/workflows/build-mariadb-ubuntu.yml` — two **independent** pipelines
(path-filtered pushes, manual dispatch, staggered weekly crons Monday
04:37 / 04:53 UTC), each with its own security rebuild — plus
`.github/workflows/check-updates-ubuntu.yml` (NextCloud auto version bump,
Monday 03:51 UTC — ahead of the 04:37 build so the bump lands same-day).
The crons fire from `main`, the default branch.

## 🔬 Under the hood — why most images fail here

### The 32 KB page rule

QNAP's kernel on these models uses 32 KB pages. It can only map an ELF segment
when `(p_offset − p_vaddr) % 32768 == 0`; when that fails, glibc prints
`ELF load command address/offset not page-aligned` and the process dies with
SIGSEGV (**error 139**) — often before a single log line is written. Binaries
linked with 64 KB alignment (the armv7 default on Alpine ≤ 3.17, or anything
relinked with `-Wl,-z,max-page-size=32768/65536`) satisfy the rule; 4 KB-linked
binaries mostly don't.

### Base-OS selection — measured, not guessed

Every candidate base image **and its full dependency closure** was scanned ELF
by ELF on the NAS:

| Base | Verdict |
|------|---------|
| Alpine ≤ 3.17 | ✅ works (64 KB-aligned) — but EOL → frozen legacy variants |
| Alpine ≥ 3.18 | ❌ segfaults instantly |
| Debian bookworm / trixie | ❌ rejected — trixie's base image itself ships 6 broken ELFs (`find`, `xargs`, `libacl.so.1`, `libbsd`, `libdb-5.3`, `libgmp`); 23/196 packages in the NextCloud/MariaDB closure are broken, incl. fatal ones (`libacl1` → php-fpm, `libargon2-1` → php, `libaio1t64` → mariadbd); no fixed versions in trixie-updates/security |
| Ubuntu 24.04 | ❌ 4 KB-linked → crashes |
| **Ubuntu 22.04 jammy** | ✅ **selected** — 732 base ELFs, 0 broken; 218/218 closure packages clean; frozen toolchain = predictable; security updates to 04/2027 (ESM to 04/2032) |

### Pitfalls hit and fixed along the way

| Problem | Fix |
|---------|-----|
| Go binaries (gosu) panic on this kernel: `unaligned 64-bit atomic operation` | replaced gosu with **setpriv** (C, util-linux) in the entrypoint |
| nginx infinite rewrite loop → HTTP 500 storm / "missing objects" (theme CSS is a PHP route, not a file) | declare the PHP location block **before** the static-asset regex blocks — exactly as the official nextcloud/docker nginx.conf warns |
| Upload limit 2048M overflows `PHP_INT_MAX` on 32-bit PHP | capped `upload_max_filesize`/`post_max_size` at **1024M** |
| `config.php` lost when the container is recreated | persisted via a compose **config volume** + install guard in the entrypoint |
| `https` PPA source silently skipped (certificate hostname mismatch) | bundled the ondrej PPA keyring + `http://` source |
| Overview checks failing: `.mjs` served as octet-stream; `/ocs-provider/` 404; `.well-known/caldav` dead; data directory exposed | jammy `mime.types` has no `mjs` → `types { text/javascript mjs; }`; `location /` needs `$uri/` + an `index` directive (ocs-provider resolves via its own index.php); well-known must redirect to `/remote.php/dav/`; nginx ignores `.htaccess` → block `/data` explicitly (all four from the official nextcloud/docker nginx.conf) |
| php-fpm clears the environment → `getenv("PATH")` empty (Overview "PHP getenv" check) | `env[PATH] = ...` in the fpm pool config |
| php-fpm refuses to start: `value is NULL for a ZEND_INI_PARSER_ENTRY` / `syntax error, unexpected '('` | php-fpm's pool config only accepts `;` comments — a `#` line inside `php-fpm-nc.conf` kills FPM initialization; the Dockerfile now runs `php-fpm8.3 -y ... -t` at build time as a gate |
| Overview flags missing PHP modules (apcu, gmp, imagick) | installed from the ondrej PPA (armhf builds verified) |

### How updates arrive (CI)

- Two independent pipelines — `build-nextcloud-ubuntu.yml` /
  `build-mariadb-ubuntu.yml`: path-filtered pushes, manual dispatch, and
  staggered weekly crons run with `--pull` + `CACHEBUST`, so apt security
  updates flow into the images automatically, with no version pins to maintain.
- `check-updates-ubuntu.yml`: weekly NextCloud version bump within the same
  major version, committed to the Dockerfile.
- The entrypoint runs `occ upgrade` on container start whenever the image ships
  newer NextCloud code than the installed instance.

## 🛠️ Build from Source

### Prerequisites (Linux Mint/Ubuntu/Debian)

```bash
# Install QEMU for cross-compilation
sudo apt-get update
sudo apt-get install -y qemu-user-static binfmt-support

# Configure Docker Buildx
docker buildx create --name multiarch --use --driver docker-container
docker buildx inspect --bootstrap
```

### Clone and Build

```bash
# Clone repository
git clone https://github.com/ezaton/qnap-32k-docker.git
cd qnap-32k-docker

# Build (takes 15-25 minutes on i5-7500)
docker buildx build \\
  --platform linux/arm/v7 \\
  -t etzion/n8n-armv7:latest \\
  --load .

# Verify image
docker images | grep n8n
```

### Export to TAR (for NAS transfer)

```bash
# Export
docker save etzion/n8n-armv7:latest -o n8n-qnap.tar

# Transfer to NAS
scp n8n-qnap.tar admin@YOUR_NAS_IP:/share/Public/

# On NAS: Load image
ssh admin@YOUR_NAS_IP
docker load -i /share/Public/n8n-qnap.tar
docker images | grep n8n
```

## 📦 Deploy on QNAP

### Method 1: Docker Compose (CLI)

```bash
cd /share/Container/n8n-docker
docker-compose up -d
docker logs -f n8n
```

### Method 2: Container Station (GUI)

1. Open **Container Station**
2. **Create** → **Create Application**
3. Paste contents of `docker-compose.yml`
4. Adjust paths and variables if needed
5. **Validate** → **Create**

## 🔧 Configuration

### Important Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `N8N_PORT` | `5678` | Web interface port |
| `WEBHOOK_URL` | `http://10.8.0.1:5678` | Base URL for webhooks (adjust to your IP) |
| `GENERIC_TIMEZONE` | `Europe/Madrid` | Timezone |
| `LD_PRELOAD` | (empty) | **CRITICAL**: Disables jemalloc to prevent crashes |
| `N8N_BASIC_AUTH_ACTIVE` | `false` | Enable basic authentication |

### QNAP Reverse Proxy

If using QNAP's reverse proxy:

1. **Control Panel** → **Applications** → **Proxy Server**
2. **Create**:
   - Name: `n8n`
   - Source: `localhost:5678`
   - Hostname: `n8n-nas.yourdomain.com`
   - HTTPS: Enable if you have a certificate

## ⚠️ Known Issues (Solved)

| Issue | Solution Applied |
|-------|------------------|
| **Error 139 (Segmentation fault)** | ✅ Recompilation with `LDFLAGS=-Wl,-z,max-page-size=32768` + `LD_PRELOAD=` |
| **ModuleNotFoundError: distutils** | ✅ No longer applies (using Debian Bullseye with Python 3) |
| **mdns module fails in QEMU** | ✅ Explicitly removed before `npm rebuild` |
| **Insufficient RAM during build** | ✅ Cross-compilation from external PC (16GB RAM) |
| **Python Task Runner warnings** | ℹ️ Normal - n8n looks for internal Python (doesn't affect JS functionality) |

## 🐛 Troubleshooting

### Error 139 (Segmentation Fault)

**Symptom:**
```
Segmentation fault (core dumped)
Error: Process completed with exit code 139
```

**Solution:** This image already includes the fix. If you still see this error:
- Verify you're using this custom image (not official n8n)
- Check `LD_PRELOAD=` is set (empty value)

### Python Task Runner Warnings

**Symptom:**
```
Failed to start Python task runner in internal mode because Python 3 is missing
Task runner connection attempt failed with status code 403
```

**Is it critical?** No. Only affects workflows that need to execute Python code.

**Solution:**
- **Option 1:** Ignore - most workflows use JavaScript only
- **Option 2:** Configure external Task Runner ([official guide](https://docs.n8n.io/code/python-in-n8n/))

### n8n Won't Start / Restarts Continuously

**Check logs:**
```bash
docker logs n8n
```

**Common fixes:**

1. **Incorrect permissions:**
   ```bash
   chown -R 1000:1000 /share/Container/n8ndata
   ```

2. **Port already in use:**
   ```bash
   netstat -tulpn | grep 5678
   docker ps -a | grep 5678
   ```

3. **Insufficient RAM:**
   ```bash
   # Stop other containers or limit RAM
   docker-compose down
   # Edit docker-compose.yml and add memory limits
   ```

### Can't Access from Outside LAN

**For VPN access:**
- Update `WEBHOOK_URL` to your VPN IP (e.g., `10.8.0.1:5678`)

**For external access:**
- Option 1: Cloudflare Tunnel ([guide](https://docs.n8n.io/hosting/installation/server-setups/cloudflare-tunnel/))
- Option 2: QNAP Reverse Proxy + DuckDNS

### Verify 32k Compilation

```bash
docker exec -it n8n /bin/bash -c "readelf -l /usr/local/lib/node_modules/n8n/node_modules/better-sqlite3/build/Release/better_sqlite3.node | grep LOAD"
```

Should show `Align` value of `0x8000` (32768 in hexadecimal).

## 🔄 Update to New n8n Version

```bash
# On your Linux Mint/Ubuntu
cd qnap-32k-docker
git pull

# Build new version
docker buildx build \\
  --platform linux/arm/v7 \\
  -t etzion/n8n-armv7:$(date +%Y%m%d) \\
  -t etzion/n8n-armv7:latest \\
  --push .

# On NAS
docker-compose pull
docker-compose up -d
docker logs -f n8n
```

## 📊 Performance

**Test Hardware:** QNAP TS-431P3 (Alpine AL314, 4GB RAM)

- **Boot time:** ~15-20 seconds
- **RAM usage:** 200-400MB (idle, no active workflows)
- **Build time:** 15-25 minutes (from i5-7500 with 16GB RAM)

## 🤝 Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/improvement`
3. Commit: `git commit -am 'Add improvement'`
4. Push: `git push origin feature/improvement`
5. Open a Pull Request

## 📚 References

- [QNAP FAQ — third-party containers on 32-bit ARM devices](https://www.qnap.com/en/how-to/faq/article/why-do-the-installed-third-party-containers-not-run-successfully-on-specific-32-bit-arm-devices)
- [laroy-sh/qnap-32k-containers](https://github.com/laroy-sh/qnap-32k-containers) — community 32K-compatibility table (verified on QTS 5.2.9 / kernel 4.2.8)
- [NextCloud Docker reference](https://github.com/nextcloud/docker)
- [Official n8n Documentation](https://docs.n8n.io/)
- [n8n on GitHub](https://github.com/n8n-io/n8n)
- [QNAP Forum](https://forum.qnap.com/)
- Docker Hub: [etzion/nextcloud-ubuntu-armv7](https://hub.docker.com/r/etzion/nextcloud-ubuntu-armv7), [etzion/mariadb-ubuntu-armv7](https://hub.docker.com/r/etzion/mariadb-ubuntu-armv7), [etzion/n8n-armv7](https://hub.docker.com/r/etzion/n8n-armv7)

## 📄 License

**GPL-2.0** (see [LICENSE](LICENSE)). Bundled software keeps its own licenses:
n8n (Sustainable Use License / fair-code), NextCloud (AGPL), MariaDB (GPL),
PHP/nginx (various open-source licenses). The n8n variant derives from
[javiocu/n8n-qnap-armv7](https://github.com/javiocu/n8n-qnap-armv7) (MIT).

## 🙏 Credits

The n8n variant is based on [javiocu/n8n-qnap-armv7](https://github.com/javiocu/n8n-qnap-armv7).
The jammy NextCloud/MariaDB stack, the base-OS measurements and the CI
pipelines are our own work.

**Tested on:**
- QNAP TS-231P3 — Cortex-A15 (ARMv7 32-bit), kernel 4.2.8, QTS 5.x — running NextCloud 35.0.3 + MariaDB 10.6 (jammy images) in production
- QNAP TS-431P3 — Alpine AL314 (ARMv7 32-bit), QTS 5.2.5.3145, 4GB RAM — n8n variant

---

⭐ **If this project helped you, give it a star on GitHub!**

💬 **Having issues?** Open an issue with detailed logs and system info.

🔗 **Docker Hub:** [etzion/nextcloud-ubuntu-armv7](https://hub.docker.com/r/etzion/nextcloud-ubuntu-armv7) · [etzion/mariadb-ubuntu-armv7](https://hub.docker.com/r/etzion/mariadb-ubuntu-armv7) · [etzion/n8n-armv7](https://hub.docker.com/r/etzion/n8n-armv7)

---

**Made with ❤️ for QNAP users who want privacy-focused services on their NAS — without the 32K page-size headaches**
