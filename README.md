# Caddy + Cloudflare DNS Certificate Validation

Uses Github actions to automatically build and publish a container when either
Caddy or the [Cloudflare](https://github.com/caddy-dns/cloudflare) Caddy DNS
plugin publishes a new version. Built from source with `xcaddy` for
`linux/amd64` and `linux/arm64`.

## Usage

```bash
docker pull ghcr.io/callumau/caddy-cloudflaredns:latest
```

| Tag | Contents |
| --- | --- |
| `latest` | newest Caddy with the newest plugin |
| `<caddy>` e.g. `2.11.9` | that Caddy version, rebuilt if the plugin changes |
| `<caddy>-cf<plugin>` e.g. `2.11.9-cf0.2.4` | exact caddy + plugin pair, never reused, safe to pin |

## Verifying

Every image is signed keylessly with cosign and published with SBOM and build
provenance attestations:

```bash
cosign verify ghcr.io/callumau/caddy-cloudflaredns:latest \
  --certificate-identity-regexp \
    '^https://github.com/callumau/caddy-cloudflaredns/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

```bash
docker buildx imagetools inspect \
  ghcr.io/callumau/caddy-cloudflaredns:latest --format '{{ json .SBOM }}'
```

## Configuration

Caddyfile requirements can be found on the original Cloudflare Caddy DNS plugin repo: [https://github.com/caddy-dns/cloudflare](https://github.com/caddy-dns/cloudflare?tab=readme-ov-file#configuration)
