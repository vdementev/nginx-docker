# nginx — static / SPA behind a reverse proxy

> **Deprecated.** This image is replaced by
> [`lotuswebagency/nginx`](https://hub.docker.com/r/lotuswebagency/nginx)
> ([source](https://github.com/LotusWebAgency/docker-images-nginx)). The December
> 2026 build is the last one: after it, no tag here gets another base-image,
> package or upstream update, and existing tags stay pullable as they are.
> `dementev/nginx:latest` becomes `lotuswebagency/nginx:latest`; the successor follows nginx mainline, so `1.30` and `1.30.9` become `1.31` and `1.31.11`.
> Migration notes: [Migrating from `dementev/nginx`](https://github.com/LotusWebAgency/docker-images-nginx#migrating-from-dementevnginx).

Tiny Alpine-based nginx image purpose-built for serving static sites
and SPAs **behind a reverse proxy** (HAProxy / Traefik / Angie /
nginx). TLS, HTTP/2, HTTP/3, and public-internet exposure are handled
by the proxy in front; this image just serves files fast and cheap.

`FROM` it, `COPY` your build into `/app`, done.

## Tags

| Tag | Contents |
|---|---|
| `latest` | The newest build: the final one, December 2026. |
| `1.30.9` | The exact nginx version inside the image. |
| `1.30` | The newest patch of that nginx minor. |

Version tags are read out of the image *after* it is built and tested, so a tag
can never claim a version the image does not run.

Multi-arch: `linux/amd64`, `linux/arm64`. SBOM, max-mode build provenance and a
Cosign keyless signature on every published digest.

## Quick start

```dockerfile
FROM dementev/nginx:latest
COPY --from=build /app/dist /app
```

The default vhost already does:

- `try_files $uri $uri/ /index.html` (SPA fallback for client-side routing).
- `/assets/` → `Cache-Control: public, immutable, max-age=31536000`.
- Images, fonts (svg/png/woff/woff2/…) → `Cache-Control: public, max-age=604800`.
- `/index.html` → `Cache-Control: no-store, must-revalidate`.
- Baseline security headers (HSTS, X-Frame-Options, Referrer-Policy,
  Permissions-Policy, X-Content-Type-Options) on **every** response —
  CSP intentionally omitted, set per app.
- Trusts `X-Forwarded-For` from any RFC1918 / loopback / ULA hop, so
  `$remote_addr` and access logs reflect the real client IP.

## What's inside

- **Alpine stable** (`alpine:latest`, currently 3.25) + **nginx 1.30.x**
  (apk-installed, tracks Alpine's package).
- **brotli static** (`nginx-mod-http-brotli`) — serves `.br` siblings.
- **zstd static** (`nginx-mod-http-zstd`) — serves `.zst` siblings.
- Runtime **gzip** as a universal fallback for anything without a
  precompressed sibling.
- **stub_status** on `:8080` for `nginx-prometheus-exporter`, plus
  `/healthz` on the same port for liveness probes.
- No `ca-certificates`, no `tzdata` (nginx never makes outbound TLS
  calls here, and logs are UTC).
- Optional rootless mode: `NGINX_DROP_MASTER=true` runs the master as
  `nginx` instead of root.

## Default behaviour

- **`:80`** — site traffic, with `SO_REUSEPORT`. Serves `/app/`.
- **`:8080`** — internal-only. `stub_status` (RFC1918 + loopback ACL),
  `/healthz` (`ok`). **Never publish this port to the host.**
- **Healthcheck** — `wget http://127.0.0.1:8080/healthz` every 10s.

### Tuned for small footprint and low latency

- 2 workers × 512 connections each (1024 slots — well above any sane
  proxy pool). Override `worker_processes` downstream if you need more.
- `sendfile + tcp_nopush + tcp_nodelay`, `sendfile_max_chunk 2m` to
  keep tail latency predictable. No `aio threads` — page-cache hits
  dominate, threads sit idle.
- `open_file_cache` (2000 entries) — saves an `open()`+`fstat()` per
  request on hot paths.
- Buffered access log (`buffer=32k flush=5s`) — one `write()` per
  ~32 KiB instead of one per request, so the Docker log driver can't
  turn logging into request latency. Logs lag up to 5s.
- `keepalive_requests 10000` — the peer is a proxy holding a small
  persistent pool, not a browser; the default 1000 would force a
  pointless TCP re-handshake every 1000 requests.
- `absolute_redirect off` — redirects stay relative, so the internal
  container hostname can never leak via `Location:`.
- HTTP/1.1 only. HTTP/2 multiplexing buys nothing on a small persistent
  backend pool; HTTP/3 (QUIC/UDP) is pointless on a docker bridge with
  zero packet loss.

## Do not publish `:80` directly

Because `X-Forwarded-For` is trusted from any private range, **do NOT
publish `:80` directly to the public internet**. The trusted-proxy
assumption is what makes that safe — anyone who can reach `:80`
directly could spoof XFF.

## Custom vhost

To replace the default `:80` server block, ship your own
`/etc/nginx/conf.d/default.conf` and replace the inline `server { listen
80 … }` block in `/etc/nginx/nginx.conf` with `include
/etc/nginx/conf.d/*.conf;`. The `set_real_ip_from` /
`real_ip_header X-Forwarded-For` block lives at `http{}` level in the
base config, so any custom server block automatically gets correct
client IPs without per-vhost includes.

## Prometheus scrape

```yaml
services:
  nginx-exporter:
    image: nginx/nginx-prometheus-exporter:1.5.3
    command:
      - --nginx.scrape-uri=http://frontend:8080/stub_status
      - --nginx.scrape-uri=http://admin:8080/stub_status
    expose: ["9113"]
```

## Security and provenance

Every published digest is built by the shared pipeline in
[vdementev/docker-workflows](https://github.com/vdementev/docker-workflows).
Pull requests build, test and scan without publishing; `main` is
branch-protected, so nothing reaches Docker Hub without a green check behind it.
A Trivy gate fails the build on any *fixable* CRITICAL or HIGH finding, and each
published digest carries an SBOM, max-mode SLSA provenance and a keyless Cosign
signature.

Verify what you pulled:

```sh
cosign verify \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/vdementev/docker-workflows/\.github/workflows/build-image\.yml@' \
  --certificate-github-workflow-repository vdementev/nginx-docker \
  dementev/nginx:latest
```

[SECURITY.md](https://github.com/vdementev/nginx-docker/blob/main/SECURITY.md) is the reporting channel and the response
targets; [SUPPORT.md](https://github.com/vdementev/nginx-docker/blob/main/SUPPORT.md) covers tag lifecycle, pinning and
patch cadence.

## Related images

The Lotus Web Agency image family on Docker Hub:

| Image | What it does |
|---|---|
| [`lotuswebagency/php`](https://hub.docker.com/r/lotuswebagency/php) — [source](https://github.com/LotusWebAgency/docker-images-php) | PHP 7.0 to 8.5 compiled from source on Wolfi, hardened and signed |
| [`lotuswebagency/mysql-percona`](https://hub.docker.com/r/lotuswebagency/mysql-percona) — [source](https://github.com/LotusWebAgency/docker-images-mysql-percona) | Percona Server for MySQL 8.4 and 9.7 LTS with XtraBackup, compiled from source with PGO and hardened |
| [`lotuswebagency/nginx-nodejs`](https://hub.docker.com/r/lotuswebagency/nginx-nodejs) — [source](https://github.com/LotusWebAgency/docker-images-nginx-nodejs) | Rootless Node.js runtime behind Nginx, with sanitized logs and optional Loki delivery |
| [`lotuswebagency/angie`](https://hub.docker.com/r/lotuswebagency/angie) — [source](https://github.com/LotusWebAgency/docker-images-angie) | Public-facing reverse proxy and TLS terminator: Angie, the nginx fork, with brotli, zstd and cache-purge |
| [`lotuswebagency/nginx`](https://hub.docker.com/r/lotuswebagency/nginx) — [source](https://github.com/LotusWebAgency/docker-images-nginx) | nginx mainline for static sites and SPAs behind that proxy |
| [`lotuswebagency/adminer`](https://hub.docker.com/r/lotuswebagency/adminer) — [source](https://github.com/LotusWebAgency/docker-images-adminer) | Adminer 6 with ten database drivers and native dumps and restores, for reaching the databases above |
| [`lotuswebagency/deploy`](https://hub.docker.com/r/lotuswebagency/deploy) — [source](https://github.com/LotusWebAgency/docker-images-deploy) | Docker CLI, buildx, compose, ssh, rsync and friends for CI and deploy jobs, with an sshd sidecar mode |
| [`lotuswebagency/postgres`](https://hub.docker.com/r/lotuswebagency/postgres) — [source](https://github.com/LotusWebAgency/docker-images-postgres) | Percona Server for PostgreSQL 19 compiled from source on Wolfi, with pgvector, pg_cron and pg_tde, a drop-in for the official image |

Built by [Lotus Web Agency](https://lotuswebagency.com) and [Vasilii Dementev](https://vasiliidementev.com).

## Maintainer

Built and maintained by [Vasilii Dementev](https://vasiliidementev.com) at
[Lotus Web Agency](https://lotuswebagency.com). These images are not a side
project — they are the base layer under the client and product systems we run,
which is why they are gated, tested and signed rather than pushed by hand.

Issues and pull requests:
[github.com/vdementev/nginx-docker](https://github.com/vdementev/nginx-docker).
Need this kind of infrastructure built or maintained for your own stack?
[lotuswebagency.com](https://lotuswebagency.com).

Packaging in this repository is MIT licensed — see
[LICENSE](https://github.com/vdementev/nginx-docker/blob/main/LICENSE). The software
inside the image keeps its own upstream licenses.
