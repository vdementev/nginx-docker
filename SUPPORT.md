# Support and lifecycle

**This image is deprecated.** It is replaced by
[`lotuswebagency/nginx`](https://hub.docker.com/r/lotuswebagency/nginx)
([source](https://github.com/LotusWebAgency/docker-images-nginx)). The December
2026 build is the last one. Every tag below stays pullable, but none of them
gets another rebuild: no base-image patches, no package updates, no upstream
releases. Move to `lotuswebagency/nginx`; it follows nginx mainline, so `1.30` becomes `1.31`. The
[migration notes](https://github.com/LotusWebAgency/docker-images-nginx#migrating-from-dementevnginx)
list what differs.

## Tags

| Tag | Contents |
|---|---|
| `latest` | The newest build. Frozen at the December 2026 build. |
| `1.30.9` | The exact nginx version inside the image. |
| `1.30` | The newest patch release of that nginx minor. |

Version tags are read out of the image after it is built and tested, so a tag
can never claim a version the image does not actually run.

Architectures: `linux/amd64`, `linux/arm64`.

## What "supported" means

Nothing is supported here any more. The tags are kept pullable so existing deployments keep working, with the CVE and base-image state of the final build. Fixes, new upstream versions and support go to the successor.

## Pinning

Pin the digest, not the tag:

```dockerfile
FROM dementev/nginx:1.30@sha256:...
```

That gives you a byte-identical base until you choose to move, while the tag in
front of it still tells you what it is. Renovate and Dependabot both understand
this form and will open a pull request when the digest changes.

## Patch cadence

None. The December 2026 build is the last one, and the weekly rebuild is removed.

## Getting help

Support and issues go to the successor:
[github.com/LotusWebAgency/docker-images-nginx/issues](https://github.com/LotusWebAgency/docker-images-nginx/issues).
Security reports go through [SECURITY.md](SECURITY.md).
