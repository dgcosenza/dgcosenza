# FNX Labs Open-Source Container Catalog - Impact & Adoption

Maintained by **Daniel G. Cosenza from FNX Labs**.

This document consolidates machine-verifiable adoption, maintenance, and supply-chain security metrics across the public [FNX Labs Container Image Catalog](https://catalog.fnxlabs.net.ar/). All figures below are derived directly from live public APIs (Docker Hub, GitHub Releases, OpenSSF Best Practices, OpenSSF Scorecard, and [`catalog.fnxlabs.net.ar/catalog.json`](https://catalog.fnxlabs.net.ar/catalog.json)).

## Verified Adoption & Security Snapshot (2026-12-27 UTC)

| Metric | Verified Value | Scope & Source |
| --- | --- | --- |
| Public container repositories | **80** | `dgcosenza/*-docker` on GitHub (MIT packaging) |
| Published OCI container images | **88** | Identical digests on Docker Hub, GHCR & GitLab (`88/88` 3-way verified) |
| Cumulative Docker Hub pulls | **454,794+** | Live Docker Hub API sum across published images *(GHCR & GitLab pulls additional)* |
| Signed GitHub Releases | **1,560+** | Release checksums + Cosign bundles + SPDX/CycloneDX SBOMs + SLSA L3 |
| Daily CI automation | **80 / 80 repos** | Automated daily `--no-cache` multi-arch builds ([live status](https://catalog.fnxlabs.net.ar/catalog.json)) |
| Zero fixable CVEs (all severities) | **80 / 80 (100%)** | Blocking Trivy + Grype (on Syft SPDX SBOM) gates |
| Cryptographic signing & SLSA L3 | **80 / 80 (100%)** | Keyless Sigstore Cosign OIDC + `actions/attest-build-provenance` |
| OpenSSF Best Practices Passing | **80 / 80 (100%)** | Independently listed on `bestpractices.dev` |
| Native rootless runtime | **53 / 80 (66.3%)** | `+19` drop privileges = **72 / 80 (90.0%)** non-root |
| Multi-arch (`amd64` + `arm64`) | **76 / 80 (95.0%)** | Remaining 4 are upstream `amd64`-only |

## Open-Source Scope & Licensing Transparency

Every repository in the catalog uses **MIT-licensed** packaging, automation, and security workflows while preserving upstream licenses and third-party notices (`LICENSE` + `THIRD-PARTY-NOTICES.md` + dual `packaging-MIT` / `upstream-<SPDX>` badges):

- **Open-Source & Source-Available Upstream Images (86 / 88 images · 433,224+ Docker Hub pulls · 95.3%):** Built from official open-source and source-available upstream releases (`MIT`, `Apache-2.0`, `PostgreSQL`, `BSD-2-Clause`, `BSD-3-Clause`, `MPL-2.0`, `EUPL-1.2`, `LGPL-2.1-or-later`, `LGPL-3.0`, `GPL-2.0`, `GPL-3.0`, `AGPL-3.0`, `BUSL-1.1`).
- **License-Compliant Proprietary-Runtime Wrappers (2 / 88 images · 21,570 Docker Hub pulls · 4.7%):** [`mssql-fts-docker`](https://github.com/dgcosenza/mssql-fts-docker) (`Proprietary-EULA`) and [`plex-docker`](https://github.com/dgcosenza/plex-docker) (`Proprietary-ToS`) are explicitly labeled as MIT-licensed packaging wrappers around proprietary vendor runtimes so users and auditors can distinguish them immediately from open-source upstream images (and filterable via the **Pure OSS** filter on [catalog.fnxlabs.net.ar](https://catalog.fnxlabs.net.ar/)).

## Engineering & Supply-Chain Governance Standards

Every published container repository enforces an identical automated verification pipeline before any public tag (`:latest`, `<version>`, `<major>`) is moved:

1. **Cryptographic RootFS Parity:** Pushed per-architecture GHCR manifest `rootfs.diff_ids` are verified against the exact locally scanned image before index assembly.
2. **Atomic Staging & Pre-Promotion Verification:** Multi-arch indexes are staged under immutable `sha-<short>` tags, signed with keyless Sigstore Cosign OIDC, attested with Syft SPDX + CycloneDX SBOMs and GitHub SLSA Build Level 3 provenance, and validated with `cosign verify` prior to promoting moving tags across Docker Hub, GHCR, and GitLab Container Registry.
3. **Zero Fixable Vulnerability Gate:** Both Trivy (`UNKNOWN`-`CRITICAL`, `--ignore-unfixed`) and Grype scanning the generated SPDX SBOM (`--only-fixed --fail-on negligible`) block publication on any fixable finding of any severity.
4. **Static Analysis & Runtime Hardening:** Hadolint, ShellCheck, Zizmor workflow security auditing, Gitleaks full-history scanning, Dive image efficiency (`>= 95%`, `<= 5%` wasted), digest-pinned Debian 13 (`trixie-slim`) or zero-OS `scratch` runtimes, and native multi-arch `HEALTHCHECK` + smoke tests.
5. **Automated Registry Retention & Cleanup:** Weekly cleanup (Sundays `03:00-06:15 UTC`) prunes expired `*-YYYYMMDD` snapshots (`>30d`, min 14 kept per track), `sha-*` tags (`>14d`, min 7 kept), and unreferenced layers/referrers (`>14d`) while keeping floating/series tags, current + 2 previous upstream versions, live multi-arch children, active Cosign/SBOM/SLSA attestations, and GitHub Releases intact ([`RETENTION.md`](https://github.com/dgcosenza/dgcosenza.github.io/blob/main/RETENTION.md)).

## Independently Reproduce These Metrics

```bash
# 1. Live catalog summary (JSON):
curl -fsSL https://catalog.fnxlabs.net.ar/catalog.json | jq '.summary'

# 2. Live Docker Hub pull total across all published images:
curl -fsSL "https://hub.docker.com/v2/repositories/dgcosenza/?page_size=100" \
  | jq '{images: (.results | length), total_pulls: ([.results[].pull_count] | add)}'

# 3. Verify Cosign OIDC signature & SLSA Build L3 provenance for any image:
cosign verify \
  --certificate-identity-regexp='^https://github\.com/dgcosenza/mariadb-docker/\.github/workflows/daily\.yml@refs/heads/main$' \
  --certificate-oidc-issuer='https://token.actions.githubusercontent.com' \
  ghcr.io/dgcosenza/mariadb:latest
gh attestation verify oci://ghcr.io/dgcosenza/mariadb:latest --owner dgcosenza
```

## Per-Image Adoption Breakdown (88 Published OCI Images)

| # | Image | Source Repository | Upstream License | Scope | Latest Version | Docker Hub Pulls |
| --- | --- | --- | --- | --- | --- | ---: |
| 1 | [`dgcosenza/mariadb`](https://hub.docker.com/r/dgcosenza/mariadb) | [`mariadb-docker`](https://github.com/dgcosenza/mariadb-docker) | `GPL-2.0-only` | Open-source | `11.8.10 / 12.3.4` | **18,750** |
| 2 | [`dgcosenza/flame`](https://hub.docker.com/r/dgcosenza/flame) | [`flame-docker`](https://github.com/dgcosenza/flame-docker) | `MIT` | Open-source | `2.1.0` | **14,271** |
| 3 | [`dgcosenza/mssql-fts`](https://hub.docker.com/r/dgcosenza/mssql-fts) | [`mssql-fts-docker`](https://github.com/dgcosenza/mssql-fts-docker) | `Proprietary-EULA` | MIT wrapper (proprietary runtime) | `17.0.5075.4` | **12,506** |
| 4 | [`dgcosenza/ac-wotlk-db-import`](https://hub.docker.com/r/dgcosenza/ac-wotlk-db-import) | [`azerothcore-docker`](https://github.com/dgcosenza/azerothcore-docker) | `GPL-2.0-only` | Open-source | `17.0.0-dev` | **11,825** |
| 5 | [`dgcosenza/fnxvm`](https://hub.docker.com/r/dgcosenza/fnxvm) | [`fnxvm-docker`](https://github.com/dgcosenza/fnxvm-docker) | `MIT` | Open-source | `6.06.5` | **11,660** |
| 6 | [`dgcosenza/fnxnt`](https://hub.docker.com/r/dgcosenza/fnxnt) | [`fnxnt-docker`](https://github.com/dgcosenza/fnxnt-docker) | `Apache-2.0` | Open-source | `1.0.16` | **11,413** |
| 7 | [`dgcosenza/redis`](https://hub.docker.com/r/dgcosenza/redis) | [`redis-docker`](https://github.com/dgcosenza/redis-docker) | `AGPL-3.0-only` | Open-source | `8.12.2` | **10,988** |
| 8 | [`dgcosenza/nextcloud-spreed-signaling`](https://hub.docker.com/r/dgcosenza/nextcloud-spreed-signaling) | [`nextcloud-spreed-signaling-docker`](https://github.com/dgcosenza/nextcloud-spreed-signaling-docker) | `AGPL-3.0-or-later` | Open-source | `2.2.1` | **10,395** |
| 9 | [`dgcosenza/cloudflared`](https://hub.docker.com/r/dgcosenza/cloudflared) | [`cloudflared-docker`](https://github.com/dgcosenza/cloudflared-docker) | `Apache-2.0` | Open-source | `2026.12.2` | **10,290** |
| 10 | [`dgcosenza/nginx`](https://hub.docker.com/r/dgcosenza/nginx) | [`nginx-docker`](https://github.com/dgcosenza/nginx-docker) | `BSD-2-Clause` | Open-source | `1.30.9` | **10,170** |
| 11 | [`dgcosenza/pihole`](https://hub.docker.com/r/dgcosenza/pihole) | [`pihole-docker`](https://github.com/dgcosenza/pihole-docker) | `EUPL-1.2` | Open-source | `2026.12.0` | **9,984** |
| 12 | [`dgcosenza/unbound`](https://hub.docker.com/r/dgcosenza/unbound) | [`unbound-docker`](https://github.com/dgcosenza/unbound-docker) | `BSD-3-Clause` | Open-source | `1.26.3` | **9,893** |
| 13 | [`dgcosenza/synchronet`](https://hub.docker.com/r/dgcosenza/synchronet) | [`synchronet-docker`](https://github.com/dgcosenza/synchronet-docker) | `GPL-2.0-or-later` | Open-source | `3.22a` | **9,724** |
| 14 | [`dgcosenza/minecraft-server`](https://hub.docker.com/r/dgcosenza/minecraft-server) | [`minecraft-server-docker`](https://github.com/dgcosenza/minecraft-server-docker) | `Apache-2.0` | Open-source | `2026.12.1` | **9,591** |
| 15 | [`dgcosenza/ac-wotlk-authserver`](https://hub.docker.com/r/dgcosenza/ac-wotlk-authserver) | [`azerothcore-docker`](https://github.com/dgcosenza/azerothcore-docker) | `GPL-2.0-only` | Open-source | `17.0.0-dev` | **9,241** |
| 16 | [`dgcosenza/ac-wotlk-worldserver`](https://hub.docker.com/r/dgcosenza/ac-wotlk-worldserver) | [`azerothcore-docker`](https://github.com/dgcosenza/azerothcore-docker) | `GPL-2.0-only` | Open-source | `17.0.0-dev` | **9,116** |
| 17 | [`dgcosenza/syncthing`](https://hub.docker.com/r/dgcosenza/syncthing) | [`syncthing-docker`](https://github.com/dgcosenza/syncthing-docker) | `MPL-2.0` | Open-source | `2.2.0` | **9,081** |
| 18 | [`dgcosenza/plex`](https://hub.docker.com/r/dgcosenza/plex) | [`plex-docker`](https://github.com/dgcosenza/plex-docker) | `Proprietary-ToS` | MIT wrapper (proprietary runtime) | `1.43.6.11212` | **9,064** |
| 19 | [`dgcosenza/stirling-pdf`](https://hub.docker.com/r/dgcosenza/stirling-pdf) | [`stirling-pdf-docker`](https://github.com/dgcosenza/stirling-pdf-docker) | `MIT` | Open-source | `3.6.3` | **9,029** |
| 20 | [`dgcosenza/samba`](https://hub.docker.com/r/dgcosenza/samba) | [`samba-docker`](https://github.com/dgcosenza/samba-docker) | `GPL-3.0-or-later` | Open-source | `4.22.11` | **8,884** |
| 21 | [`dgcosenza/nextcloud`](https://hub.docker.com/r/dgcosenza/nextcloud) | [`nextcloud-docker`](https://github.com/dgcosenza/nextcloud-docker) | `AGPL-3.0-or-later` | Open-source | `35.0.4` | **8,606** |
| 22 | [`dgcosenza/gitea`](https://hub.docker.com/r/dgcosenza/gitea) | [`gitea-docker`](https://github.com/dgcosenza/gitea-docker) | `MIT` | Open-source | `28.5.0` | **8,601** |
| 23 | [`dgcosenza/firefox`](https://hub.docker.com/r/dgcosenza/firefox) | [`firefox-docker`](https://github.com/dgcosenza/firefox-docker) | `MPL-2.0` | Open-source | `162.0.2` | **8,496** |
| 24 | [`dgcosenza/phpmyadmin`](https://hub.docker.com/r/dgcosenza/phpmyadmin) | [`phpmyadmin-docker`](https://github.com/dgcosenza/phpmyadmin-docker) | `GPL-2.0-only` | Open-source | `5.2.3` | **8,364** |
| 25 | [`dgcosenza/rustdesk`](https://hub.docker.com/r/dgcosenza/rustdesk) | [`rustdesk-docker`](https://github.com/dgcosenza/rustdesk-docker) | `AGPL-3.0-only` | Open-source | `1.1.16` | **7,490** |
| 26 | [`dgcosenza/zen-browser`](https://hub.docker.com/r/dgcosenza/zen-browser) | [`zen-browser-docker`](https://github.com/dgcosenza/zen-browser-docker) | `MPL-2.0` | Open-source | `1.28b` | **6,851** |
| 27 | [`dgcosenza/healthchecks`](https://hub.docker.com/r/dgcosenza/healthchecks) | [`healthchecks-docker`](https://github.com/dgcosenza/healthchecks-docker) | `BSD-3-Clause` | Open-source | `5.1` | **6,717** |
| 28 | [`dgcosenza/mysql`](https://hub.docker.com/r/dgcosenza/mysql) | [`mysql-docker`](https://github.com/dgcosenza/mysql-docker) | `GPL-2.0-only` | Open-source | `8.4.13` | **6,476** |
| 29 | [`dgcosenza/fail2ban`](https://hub.docker.com/r/dgcosenza/fail2ban) | [`fail2ban-docker`](https://github.com/dgcosenza/fail2ban-docker) | `GPL-2.0-or-later` | Open-source | `1.1.1` | **6,429** |
| 30 | [`dgcosenza/retroarch`](https://hub.docker.com/r/dgcosenza/retroarch) | [`retroarch-docker`](https://github.com/dgcosenza/retroarch-docker) | `GPL-3.0-or-later` | Open-source | `1.20.0` | **6,403** |
| 31 | [`dgcosenza/duckdns`](https://hub.docker.com/r/dgcosenza/duckdns) | [`duckdns-docker`](https://github.com/dgcosenza/duckdns-docker) | `MIT` | Open-source | `1.0.0` | **6,344** |
| 32 | [`dgcosenza/vscode`](https://hub.docker.com/r/dgcosenza/vscode) | [`vscode-docker`](https://github.com/dgcosenza/vscode-docker) | `MIT` | Open-source | `4.151.0` | **6,326** |
| 33 | [`dgcosenza/scummvm`](https://hub.docker.com/r/dgcosenza/scummvm) | [`scummvm-docker`](https://github.com/dgcosenza/scummvm-docker) | `GPL-3.0-or-later` | Open-source | `2.9.0` | **6,295** |
| 34 | [`dgcosenza/filezilla`](https://hub.docker.com/r/dgcosenza/filezilla) | [`filezilla-docker`](https://github.com/dgcosenza/filezilla-docker) | `GPL-2.0-or-later` | Open-source | `3.68.1` | **6,250** |
| 35 | [`dgcosenza/pairdrop`](https://hub.docker.com/r/dgcosenza/pairdrop) | [`pairdrop-docker`](https://github.com/dgcosenza/pairdrop-docker) | `GPL-3.0-only` | Open-source | `1.11.5` | **6,231** |
| 36 | [`dgcosenza/dosbox`](https://hub.docker.com/r/dgcosenza/dosbox) | [`dosbox-docker`](https://github.com/dgcosenza/dosbox-docker) | `GPL-2.0-or-later` | Open-source | `0.74-3` | **6,211** |
| 37 | [`dgcosenza/qbittorrent`](https://hub.docker.com/r/dgcosenza/qbittorrent) | [`qbittorrent-docker`](https://github.com/dgcosenza/qbittorrent-docker) | `GPL-2.0-or-later` | Open-source | `5.1.0` | **6,181** |
| 38 | [`dgcosenza/excalidraw`](https://hub.docker.com/r/dgcosenza/excalidraw) | [`excalidraw-docker`](https://github.com/dgcosenza/excalidraw-docker) | `MIT` | Open-source | `0.18.1` | **6,036** |
| 39 | [`dgcosenza/wireguard`](https://hub.docker.com/r/dgcosenza/wireguard) | [`wireguard-docker`](https://github.com/dgcosenza/wireguard-docker) | `GPL-2.0-only` | Open-source | `1.0.20260223` | **6,011** |
| 40 | [`dgcosenza/smokeping`](https://hub.docker.com/r/dgcosenza/smokeping) | [`smokeping-docker`](https://github.com/dgcosenza/smokeping-docker) | `GPL-2.0-or-later` | Open-source | `2.8.2` | **5,935** |
| 41 | [`dgcosenza/brave`](https://hub.docker.com/r/dgcosenza/brave) | [`brave-docker`](https://github.com/dgcosenza/brave-docker) | `MPL-2.0` | Open-source | `1.101.68` | **5,829** |
| 42 | [`dgcosenza/transmission`](https://hub.docker.com/r/dgcosenza/transmission) | [`transmission-docker`](https://github.com/dgcosenza/transmission-docker) | `GPL-2.0-or-later` | Open-source | `4.1.0` | **5,820** |
| 43 | [`dgcosenza/tautulli`](https://hub.docker.com/r/dgcosenza/tautulli) | [`tautulli-docker`](https://github.com/dgcosenza/tautulli-docker) | `GPL-3.0-only` | Open-source | `2.19.2` | **5,781** |
| 44 | [`dgcosenza/uptime-kuma`](https://hub.docker.com/r/dgcosenza/uptime-kuma) | [`uptime-kuma-docker`](https://github.com/dgcosenza/uptime-kuma-docker) | `MIT` | Open-source | `2.5.13` | **5,571** |
| 45 | [`dgcosenza/rsnapshot`](https://hub.docker.com/r/dgcosenza/rsnapshot) | [`rsnapshot-docker`](https://github.com/dgcosenza/rsnapshot-docker) | `GPL-2.0-or-later` | Open-source | `1.5.1` | **5,420** |
| 46 | [`dgcosenza/oauth2-proxy`](https://hub.docker.com/r/dgcosenza/oauth2-proxy) | [`oauth2-proxy-docker`](https://github.com/dgcosenza/oauth2-proxy-docker) | `MIT` | Open-source | `7.15.6` | **5,345** |
| 47 | [`dgcosenza/homeassistant`](https://hub.docker.com/r/dgcosenza/homeassistant) | [`homeassistant-docker`](https://github.com/dgcosenza/homeassistant-docker) | `Apache-2.0` | Open-source | `2026.12.3` | **3,228** |
| 48 | [`dgcosenza/traefik`](https://hub.docker.com/r/dgcosenza/traefik) | [`traefik-docker`](https://github.com/dgcosenza/traefik-docker) | `MIT` | Open-source | `3.8.3` | **2,935** |
| 49 | [`dgcosenza/netbox`](https://hub.docker.com/r/dgcosenza/netbox) | [`netbox-docker`](https://github.com/dgcosenza/netbox-docker) | `Apache-2.0` | Open-source | `4.7.8` | **2,891** |
| 50 | [`dgcosenza/caddy`](https://hub.docker.com/r/dgcosenza/caddy) | [`caddy-docker`](https://github.com/dgcosenza/caddy-docker) | `Apache-2.0` | Open-source | `2.11.9` | **2,818** |
| 51 | [`dgcosenza/nginx-proxy-manager`](https://hub.docker.com/r/dgcosenza/nginx-proxy-manager) | [`nginx-proxy-manager-docker`](https://github.com/dgcosenza/nginx-proxy-manager-docker) | `MIT` | Open-source | `2.17.1` | **2,700** |
| 52 | [`dgcosenza/apprise-api`](https://hub.docker.com/r/dgcosenza/apprise-api) | [`apprise-api-docker`](https://github.com/dgcosenza/apprise-api-docker) | `MIT` | Open-source | `2.4.0` | **2,663** |
| 53 | [`dgcosenza/atuin`](https://hub.docker.com/r/dgcosenza/atuin) | [`atuin-docker`](https://github.com/dgcosenza/atuin-docker) | `MIT` | Open-source | `18.29.0` | **2,656** |
| 54 | [`dgcosenza/librespeed`](https://hub.docker.com/r/dgcosenza/librespeed) | [`librespeed-docker`](https://github.com/dgcosenza/librespeed-docker) | `LGPL-3.0-only` | Open-source | `1.1.6` | **2,654** |
| 55 | [`dgcosenza/bookstack`](https://hub.docker.com/r/dgcosenza/bookstack) | [`bookstack-docker`](https://github.com/dgcosenza/bookstack-docker) | `MIT` | Open-source | `26.12.1` | **2,635** |
| 56 | [`dgcosenza/dosbox-staging`](https://hub.docker.com/r/dgcosenza/dosbox-staging) | [`dosbox-staging-docker`](https://github.com/dgcosenza/dosbox-staging-docker) | `GPL-2.0-or-later` | Open-source | `0.83.1` | **2,623** |
| 57 | [`dgcosenza/syslog-ng`](https://hub.docker.com/r/dgcosenza/syslog-ng) | [`syslog-ng-docker`](https://github.com/dgcosenza/syslog-ng-docker) | `GPL-2.0-or-later` | Open-source | `4.13.1` | **2,602** |
| 58 | [`dgcosenza/harbor-jobservice`](https://hub.docker.com/r/dgcosenza/harbor-jobservice) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.16.0` | **2,575** |
| 59 | [`dgcosenza/dosbox-x`](https://hub.docker.com/r/dgcosenza/dosbox-x) | [`dosbox-x-docker`](https://github.com/dgcosenza/dosbox-x-docker) | `GPL-2.0-or-later` | Open-source | `2026.12.01` | **2,571** |
| 60 | [`dgcosenza/ffmpeg`](https://hub.docker.com/r/dgcosenza/ffmpeg) | [`ffmpeg-docker`](https://github.com/dgcosenza/ffmpeg-docker) | `GPL-2.0-or-later` | Open-source | `9.1` | **2,564** |
| 61 | [`dgcosenza/freshrss`](https://hub.docker.com/r/dgcosenza/freshrss) | [`freshrss-docker`](https://github.com/dgcosenza/freshrss-docker) | `AGPL-3.0-or-later` | Open-source | `1.31.1` | **2,563** |
| 62 | [`dgcosenza/harbor-core`](https://hub.docker.com/r/dgcosenza/harbor-core) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.16.0` | **2,558** |
| 63 | [`dgcosenza/harbor-portal`](https://hub.docker.com/r/dgcosenza/harbor-portal) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.16.0` | **2,553** |
| 64 | [`dgcosenza/valkey`](https://hub.docker.com/r/dgcosenza/valkey) | [`valkey-docker`](https://github.com/dgcosenza/valkey-docker) | `BSD-3-Clause` | Open-source | `9.2.2` | **2,521** |
| 65 | [`dgcosenza/harbor-registry`](https://hub.docker.com/r/dgcosenza/harbor-registry) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.16.0` | **2,384** |
| 66 | [`dgcosenza/harbor-trivy`](https://hub.docker.com/r/dgcosenza/harbor-trivy) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.16.0` | **2,333** |
| 67 | [`dgcosenza/harbor-registryctl`](https://hub.docker.com/r/dgcosenza/harbor-registryctl) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.16.0` | **2,292** |
| 68 | [`dgcosenza/postgresql`](https://hub.docker.com/r/dgcosenza/postgresql) | [`postgresql-docker`](https://github.com/dgcosenza/postgresql-docker) | `PostgreSQL` | Open-source | `18.7` | **2,286** |
| 69 | [`dgcosenza/harbor-exporter`](https://hub.docker.com/r/dgcosenza/harbor-exporter) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.16.0` | **2,218** |
| 70 | [`dgcosenza/jellyfin`](https://hub.docker.com/r/dgcosenza/jellyfin) | [`jellyfin-docker`](https://github.com/dgcosenza/jellyfin-docker) | `GPL-2.0-only` | Open-source | `12.4` | **2,136** |
| 71 | [`dgcosenza/binfmt`](https://hub.docker.com/r/dgcosenza/binfmt) | [`binfmt-docker`](https://github.com/dgcosenza/binfmt-docker) | `MIT AND GPL-2.0-only` | Open-source | `v11.1.4` | **1,783** |
| 72 | [`dgcosenza/ignis`](https://hub.docker.com/r/dgcosenza/ignis) | [`ignis-docker`](https://github.com/dgcosenza/ignis-docker) | `MIT` | Open-source | `1.3.0` | **1,774** |
| 73 | [`dgcosenza/hugo`](https://hub.docker.com/r/dgcosenza/hugo) | [`hugo-docker`](https://github.com/dgcosenza/hugo-docker) | `Apache-2.0` | Open-source | `0.173.2` | **624** |
| 74 | [`dgcosenza/vhs`](https://hub.docker.com/r/dgcosenza/vhs) | [`vhs-docker`](https://github.com/dgcosenza/vhs-docker) | `MIT` | Open-source | `2.0.1` | **497** |
| 75 | [`dgcosenza/carbon`](https://hub.docker.com/r/dgcosenza/carbon) | [`carbon-docker`](https://github.com/dgcosenza/carbon-docker) | `MIT` | Open-source | `4.9.10` | **358** |
| 76 | [`dgcosenza/wormhole`](https://hub.docker.com/r/dgcosenza/wormhole) | [`wormhole-docker`](https://github.com/dgcosenza/wormhole-docker) | `MIT` | Open-source | `0.25.0` | **261** |
| 77 | [`dgcosenza/arcane`](https://hub.docker.com/r/dgcosenza/arcane) | [`arcane-docker`](https://github.com/dgcosenza/arcane-docker) | `BSD-3-Clause` | Open-source | `3.5.0` | **176** |
| 78 | [`dgcosenza/grafana`](https://hub.docker.com/r/dgcosenza/grafana) | [`grafana-docker`](https://github.com/dgcosenza/grafana-docker) | `AGPL-3.0` | Open-source | `13.4.1` | **176** |
| 79 | [`dgcosenza/prometheus`](https://hub.docker.com/r/dgcosenza/prometheus) | [`prometheus-docker`](https://github.com/dgcosenza/prometheus-docker) | `Apache-2.0` | Open-source | `3.17.0` | **160** |
| 80 | [`dgcosenza/cockpit`](https://hub.docker.com/r/dgcosenza/cockpit) | [`cockpit-docker`](https://github.com/dgcosenza/cockpit-docker) | `LGPL-2.1-or-later` | Open-source | `375` | **142** |
| 81 | [`dgcosenza/korvus`](https://hub.docker.com/r/dgcosenza/korvus) | [`korvus-docker`](https://github.com/dgcosenza/korvus-docker) | `MIT` | Open-source | `1.0.0` | **137** |
| 82 | [`dgcosenza/zola`](https://hub.docker.com/r/dgcosenza/zola) | [`zola-docker`](https://github.com/dgcosenza/zola-docker) | `EUPL-1.2` | Open-source | `0.23.6` | **136** |
| 83 | [`dgcosenza/frp`](https://hub.docker.com/r/dgcosenza/frp) | [`frp-docker`](https://github.com/dgcosenza/frp-docker) | `Apache-2.0` | Open-source | `0.72.1` | **130** |
| 84 | [`dgcosenza/headscale`](https://hub.docker.com/r/dgcosenza/headscale) | [`headscale-docker`](https://github.com/dgcosenza/headscale-docker) | `BSD-3-Clause` | Open-source | `0.29.9` | **129** |
| 85 | [`dgcosenza/rathole`](https://hub.docker.com/r/dgcosenza/rathole) | [`rathole-docker`](https://github.com/dgcosenza/rathole-docker) | `Apache-2.0` | Open-source | `0.5.0` | **127** |
| 86 | [`dgcosenza/zerotier`](https://hub.docker.com/r/dgcosenza/zerotier) | [`zerotier-docker`](https://github.com/dgcosenza/zerotier-docker) | `BUSL-1.1` | Source-available | `1.16.2` | **127** |
| 87 | [`dgcosenza/tailscale`](https://hub.docker.com/r/dgcosenza/tailscale) | [`tailscale-docker`](https://github.com/dgcosenza/tailscale-docker) | `BSD-3-Clause` | Open-source | `1.106.7` | **121** |
| 88 | [`dgcosenza/casaos`](https://hub.docker.com/r/dgcosenza/casaos) | [`casaos-docker`](https://github.com/dgcosenza/casaos-docker) | `Apache-2.0` | Open-source | `0.4.15` | **83** |
| | **Total (88 OCI images)** | **80 repositories** | | **85 OSS · 1 BUSL · 2 wrappers** | **1,560+ signed releases** | **454,794+** |

## Catalog Architecture - FNX Labs 88 OCI Images

The FNX Labs catalog expanded to **80 repositories / 88 published OCI images**, adding `prometheus-docker` (`dgcosenza/prometheus` - source-built rootless Prometheus monitoring server, TSDB, and `promtool` in Go), `grafana-docker` (`dgcosenza/grafana` - hardened rootless Grafana OSS observability platform), `cockpit-docker` (`dgcosenza/cockpit` - source-built rootless Cockpit Web Service `cockpit-ws` bastion), `arcane-docker` (`dgcosenza/arcane` - hardened rootless Arcane Docker management UI), and `casaos-docker` (`dgcosenza/casaos` - source-built rootless CasaOS personal cloud suite in Go), while upgrading `ignis-docker` (`dgcosenza/ignis`) to `v1.3.0` with native OpenSSL Argon2id password hashing, persistent SQLite auth state, hardened Dashboard Login (`HttpOnly` cookie sessions, server-side revocation, brute-force rate limiting, CSRF validation, and fail-closed API/WebSocket gating), and 10 Midnight themes alongside the core open-source infrastructure repositories under identical zero-fixable-CVE, Cosign, SBOM, SLSA L3, and 3-registry parity standards:

- **Observability, Infrastructure UIs & Personal Cloud:** `prometheus-docker` (Prometheus TSDB & `promtool`), `grafana-docker` (Grafana OSS observability), `cockpit-docker` (Cockpit `cockpit-ws` bastion), `arcane-docker` (Arcane Docker management UI), `casaos-docker` (CasaOS personal cloud suite), `korvus-docker` (Korvus Kubernetes orphaned resource scanner & Prometheus exporter), `atuin-docker`, `syslog-ng-docker`, `apprise-api-docker`, `librespeed-docker`
- **Mesh VPNs, Tunneling & Encrypted Transfer:** `tailscale-docker` (Tailscale mesh VPN), `headscale-docker` (self-hosted Tailscale control server), `zerotier-docker` (ZeroTier One mesh VPN), `frp-docker` (Fast Reverse Proxy `frps`+`frpc`), `rathole-docker` (Rust reverse proxy), `wireguard-docker` (WireGuard VPN), `wormhole-docker` (Magic Wormhole PAKE-encrypted transfer), `pairdrop-docker` (local P2P file sharing)
- **Developer Media & Code Presentations:** `carbon-docker` (`carbon.now.sh` source-code image generator), `vhs-docker` (Charmbracelet VHS terminal recorder)
- **Dashboards & Startpages:** `ignis-docker` (`v1.3.0` categorized application dashboard with native OpenSSL Argon2id, persistent SQLite auth, hardened Dashboard Login, 10 Midnight themes, and 100% Flame drop-in compatibility)
- **Static Site Generation & Build Tooling:** `hugo-docker` (`+withdeploy` + Dart Sass), `zola-docker` (Rust static site generator), `binfmt-docker` (`scratch`, static QEMU user-mode emulators)
- **Databases & Caching:** `postgresql-docker`, `valkey-docker`
- **Reverse Proxies & Edge:** `caddy-docker`, `traefik-docker`, `nginx-proxy-manager-docker`
- **Documentation & Infrastructure Management:** `netbox-docker`, `bookstack-docker`, `freshrss-docker`
- **Media & Automation:** `ffmpeg-docker`, `jellyfin-docker`, `homeassistant-docker`
- **Cloud-Native Registry Stack (7 OCI images):** `harbor-docker` (`harbor-core`, `harbor-portal`, `harbor-jobservice`, `harbor-registry`, `harbor-registryctl`, `harbor-trivy`, `harbor-exporter`)

## Open-Source Standalone Projects & Web Tools Suite

Alongside the container catalog, FNX Labs maintains free, MIT-licensed open-source applications (voluntary donations only, never sold as software) and a 10-subdomain zero-cost production web tools suite:

- [**Cupo**](https://github.com/dgcosenza/cupo) (`MIT`): Free open-source AI agent quota, rate-limit, and token usage monitor for macOS (Swift), Windows 11, Linux, and FreeBSD (Rust + Tauri v2).
- [**Ignis**](https://github.com/dgcosenza/ignis) (`MIT`, `v1.3.0`): Self-hosted startpage and categorized application dashboard forked from `Flame-Revamped`, with native OpenSSL Argon2id + persistent SQLite auth state, hardened optional Dashboard Login (`HttpOnly` cookie sessions, rate limiting, CSRF protection, and fail-closed API/WebSocket gating), 10 Midnight themes, and 100% Flame drop-in compatibility.
- [**Korvus**](https://github.com/dgcosenza/korvus) (`MIT`, [OpenSSF Best Practices Passing #18821](https://www.bestpractices.dev/projects/18821)): Hardened, high-performance Kubernetes orphaned resource scanner, `kubectl` plugin, and Prometheus exporter forked from `yonahd/kor`.
- **FNX Labs 10-Subdomain Web Tools Suite** (`MIT`): Unified Cloudflare Workers, Static Assets, D1, and Cron suite serving 10 dedicated custom domains with strict CSP and HSTS preload ([`check.fnxlabs.net.ar`](https://check.fnxlabs.net.ar/), [`status.fnxlabs.net.ar`](https://status.fnxlabs.net.ar/), [`ignis-demo.fnxlabs.net.ar`](https://ignis-demo.fnxlabs.net.ar/), [`audit.fnxlabs.net.ar`](https://audit.fnxlabs.net.ar/), [`compose.fnxlabs.net.ar`](https://compose.fnxlabs.net.ar/), [`korvus.fnxlabs.net.ar`](https://korvus.fnxlabs.net.ar/), [`cupo.fnxlabs.net.ar`](https://cupo.fnxlabs.net.ar/), [`roadmap.fnxlabs.net.ar`](https://roadmap.fnxlabs.net.ar/), [`links.fnxlabs.net.ar`](https://links.fnxlabs.net.ar/), and [`retro.danielcosenza.com`](https://retro.danielcosenza.com/)).

## License

This impact report and all catalog packaging/governance workflows are licensed under the [MIT License](https://github.com/dgcosenza/dgcosenza/blob/main/LICENSE) - copyright **Daniel G. Cosenza from FNX Labs**.
