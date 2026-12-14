# FNX Labs Open-Source Container Catalog — Impact & Adoption

Maintained by **Daniel G. Cosenza from FNX Labs**.

This document consolidates machine-verifiable adoption, maintenance, and supply-chain security metrics across the public [FNX Labs Container Image Catalog](https://dgcosenza.github.io/). All figures below are derived directly from live public APIs (Docker Hub, GitHub Releases, OpenSSF Best Practices, OpenSSF Scorecard, and [`dgcosenza.github.io/catalog.json`](https://dgcosenza.github.io/catalog.json)).

## Verified Adoption & Security Snapshot (2026-12-14 UTC)

| Metric | Verified Value | Scope & Source |
| --- | --- | --- |
| Public container repositories | **62** | `dgcosenza/*-docker` on GitHub (MIT packaging) |
| Published OCI container images | **70** | Identical digests on Docker Hub, GHCR & GitLab (`70/70` 3-way verified) |
| Cumulative Docker Hub pulls | **270,366** | Live Docker Hub API sum across all 70 images *(GHCR & GitLab pulls additional)* |
| Signed GitHub Releases | **767** | Release checksums + Cosign bundles + SPDX/CycloneDX SBOMs + SLSA L3 |
| Daily CI pass rate | **62 / 62 (100%)** | Automated daily `--no-cache` multi-arch builds |
| Zero fixable CVEs (all severities) | **62 / 62 (100%)** | Blocking Trivy + Grype (on Syft SPDX SBOM) gates |
| Cryptographic signing & SLSA L3 | **62 / 62 (100%)** | Keyless Sigstore Cosign OIDC + `actions/attest-build-provenance` |
| OpenSSF Best Practices Passing | **62 / 62 (100%)** | Independently listed on `bestpractices.dev` |
| Multi-arch (`amd64` + `arm64`) | **58 / 62 (93.5%)** | Remaining 4 are upstream `amd64`-only |

## Open-Source Scope & Licensing Transparency

Every repository in the catalog uses **MIT-licensed** packaging, automation, and security workflows while preserving upstream licenses and third-party notices (`LICENSE` + `THIRD-PARTY-NOTICES.md` + dual `packaging-MIT` / `upstream-<SPDX>` badges):

- **Pure Open-Source Upstream Images (68 / 70 images · 255,501 Docker Hub pulls · 94.5%):** Built from official open-source upstream releases (`MIT`, `Apache-2.0`, `PostgreSQL`, `BSD-2-Clause`, `BSD-3-Clause`, `MPL-2.0`, `EUPL-1.2`, `LGPL-3.0`, `GPL-2.0`, `GPL-3.0`, `AGPL-3.0`).
- **License-Compliant Proprietary-Runtime Wrappers (2 / 70 images · 14,865 Docker Hub pulls · 5.5%):** [`mssql-fts-docker`](https://github.com/dgcosenza/mssql-fts-docker) (`Proprietary-EULA`) and [`plex-docker`](https://github.com/dgcosenza/plex-docker) (`Proprietary-ToS`) are explicitly labeled as MIT-licensed packaging wrappers around proprietary vendor runtimes so users and auditors can distinguish them immediately from open-source upstream images (and filterable via the **Pure OSS** filter on [dgcosenza.github.io](https://dgcosenza.github.io/)).

## Engineering & Supply-Chain Governance Standards

Every published container repository enforces an identical automated verification pipeline before any public tag (`:latest`, `<version>`, `<major>`) is moved:

1. **Cryptographic RootFS Parity:** Pushed per-architecture GHCR manifest `rootfs.diff_ids` are verified against the exact locally scanned image before index assembly.
2. **Atomic Staging & Pre-Promotion Verification:** Multi-arch indexes are staged under immutable `sha-<short>` tags, signed with keyless Sigstore Cosign OIDC, attested with Syft SPDX + CycloneDX SBOMs and GitHub SLSA Build Level 3 provenance, and validated with `cosign verify` prior to promoting moving tags across Docker Hub, GHCR, and GitLab Container Registry.
3. **Zero Fixable Vulnerability Gate:** Both Trivy (`UNKNOWN`–`CRITICAL`, `--ignore-unfixed`) and Grype scanning the generated SPDX SBOM (`--only-fixed --fail-on negligible`) block publication on any fixable finding of any severity.
4. **Static Analysis & Runtime Hardening:** Hadolint, ShellCheck, Zizmor workflow security auditing, Gitleaks full-history scanning, Dive image efficiency (`>= 95%`, `<= 5%` wasted), digest-pinned Debian 13 (`trixie-slim`) base layers, and native multi-arch `HEALTHCHECK` + smoke tests.

## Independently Reproduce These Metrics

```bash
# 1. Live catalog summary (JSON):
curl -fsSL https://dgcosenza.github.io/catalog.json | jq '.summary'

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

## Per-Image Adoption Breakdown (70 Published OCI Images)

| # | Image | Source Repository | Upstream License | Scope | Latest Version | Docker Hub Pulls |
| --- | --- | --- | --- | --- | --- | ---: |
| 1 | [`dgcosenza/mariadb`](https://hub.docker.com/r/dgcosenza/mariadb) | [`mariadb-docker`](https://github.com/dgcosenza/mariadb-docker) | `GPL-2.0-only` | Open-source | `11.8.10 / 12.3.4` | **13,578** |
| 2 | [`dgcosenza/flame`](https://hub.docker.com/r/dgcosenza/flame) | [`flame-docker`](https://github.com/dgcosenza/flame-docker) | `MIT` | Open-source | `2.1.0` | **11,023** |
| 3 | [`dgcosenza/fnxnt`](https://hub.docker.com/r/dgcosenza/fnxnt) | [`fnxnt-docker`](https://github.com/dgcosenza/fnxnt-docker) | `Apache-2.0` | Open-source | `1.0.16` | **8,877** |
| 4 | [`dgcosenza/ac-wotlk-db-import`](https://hub.docker.com/r/dgcosenza/ac-wotlk-db-import) | [`azerothcore-docker`](https://github.com/dgcosenza/azerothcore-docker) | `GPL-2.0-only` | Open-source | `17.0.0-dev` | **8,723** |
| 5 | [`dgcosenza/mssql-fts`](https://hub.docker.com/r/dgcosenza/mssql-fts) | [`mssql-fts-docker`](https://github.com/dgcosenza/mssql-fts-docker) | `Proprietary-EULA` | MIT wrapper (proprietary runtime) | `17.0.5075.4` | **8,247** |
| 6 | [`dgcosenza/cloudflared`](https://hub.docker.com/r/dgcosenza/cloudflared) | [`cloudflared-docker`](https://github.com/dgcosenza/cloudflared-docker) | `Apache-2.0` | Open-source | `2026.12.0` | **8,037** |
| 7 | [`dgcosenza/redis`](https://hub.docker.com/r/dgcosenza/redis) | [`redis-docker`](https://github.com/dgcosenza/redis-docker) | `AGPL-3.0-only` | Open-source | `8.12.2` | **7,850** |
| 8 | [`dgcosenza/fnxvm`](https://hub.docker.com/r/dgcosenza/fnxvm) | [`fnxvm-docker`](https://github.com/dgcosenza/fnxvm-docker) | `MIT` | Open-source | `6.06.5` | **7,726** |
| 9 | [`dgcosenza/nextcloud-spreed-signaling`](https://hub.docker.com/r/dgcosenza/nextcloud-spreed-signaling) | [`nextcloud-spreed-signaling-docker`](https://github.com/dgcosenza/nextcloud-spreed-signaling-docker) | `AGPL-3.0-or-later` | Open-source | `2.2.0` | **7,676** |
| 10 | [`dgcosenza/nginx`](https://hub.docker.com/r/dgcosenza/nginx) | [`nginx-docker`](https://github.com/dgcosenza/nginx-docker) | `BSD-2-Clause` | Open-source | `1.30.9` | **7,636** |
| 11 | [`dgcosenza/pihole`](https://hub.docker.com/r/dgcosenza/pihole) | [`pihole-docker`](https://github.com/dgcosenza/pihole-docker) | `EUPL-1.2` | Open-source | `2026.11.0` | **7,454** |
| 12 | [`dgcosenza/synchronet`](https://hub.docker.com/r/dgcosenza/synchronet) | [`synchronet-docker`](https://github.com/dgcosenza/synchronet-docker) | `GPL-2.0-or-later` | Open-source | `3.22a` | **7,072** |
| 13 | [`dgcosenza/minecraft-server`](https://hub.docker.com/r/dgcosenza/minecraft-server) | [`minecraft-server-docker`](https://github.com/dgcosenza/minecraft-server-docker) | `Apache-2.0` | Open-source | `2026.12.0` | **6,753** |
| 14 | [`dgcosenza/unbound`](https://hub.docker.com/r/dgcosenza/unbound) | [`unbound-docker`](https://github.com/dgcosenza/unbound-docker) | `BSD-3-Clause` | Open-source | `1.26.3` | **6,750** |
| 15 | [`dgcosenza/ac-wotlk-worldserver`](https://hub.docker.com/r/dgcosenza/ac-wotlk-worldserver) | [`azerothcore-docker`](https://github.com/dgcosenza/azerothcore-docker) | `GPL-2.0-only` | Open-source | `17.0.0-dev` | **6,663** |
| 16 | [`dgcosenza/plex`](https://hub.docker.com/r/dgcosenza/plex) | [`plex-docker`](https://github.com/dgcosenza/plex-docker) | `Proprietary-ToS` | MIT wrapper (proprietary runtime) | `1.43.6.11212` | **6,618** |
| 17 | [`dgcosenza/syncthing`](https://hub.docker.com/r/dgcosenza/syncthing) | [`syncthing-docker`](https://github.com/dgcosenza/syncthing-docker) | `MPL-2.0` | Open-source | `2.2.0` | **6,604** |
| 18 | [`dgcosenza/stirling-pdf`](https://hub.docker.com/r/dgcosenza/stirling-pdf) | [`stirling-pdf-docker`](https://github.com/dgcosenza/stirling-pdf-docker) | `MIT` | Open-source | `3.6.0` | **6,542** |
| 19 | [`dgcosenza/samba`](https://hub.docker.com/r/dgcosenza/samba) | [`samba-docker`](https://github.com/dgcosenza/samba-docker) | `GPL-3.0-or-later` | Open-source | `4.22.11` | **6,541** |
| 20 | [`dgcosenza/firefox`](https://hub.docker.com/r/dgcosenza/firefox) | [`firefox-docker`](https://github.com/dgcosenza/firefox-docker) | `MPL-2.0` | Open-source | `162.0` | **6,447** |
| 21 | [`dgcosenza/ac-wotlk-authserver`](https://hub.docker.com/r/dgcosenza/ac-wotlk-authserver) | [`azerothcore-docker`](https://github.com/dgcosenza/azerothcore-docker) | `GPL-2.0-only` | Open-source | `17.0.0-dev` | **6,362** |
| 22 | [`dgcosenza/nextcloud`](https://hub.docker.com/r/dgcosenza/nextcloud) | [`nextcloud-docker`](https://github.com/dgcosenza/nextcloud-docker) | `AGPL-3.0-or-later` | Open-source | `35.0.4` | **6,205** |
| 23 | [`dgcosenza/gitea`](https://hub.docker.com/r/dgcosenza/gitea) | [`gitea-docker`](https://github.com/dgcosenza/gitea-docker) | `MIT` | Open-source | `28.4.0` | **6,174** |
| 24 | [`dgcosenza/phpmyadmin`](https://hub.docker.com/r/dgcosenza/phpmyadmin) | [`phpmyadmin-docker`](https://github.com/dgcosenza/phpmyadmin-docker) | `GPL-2.0-only` | Open-source | `5.2.3` | **5,881** |
| 25 | [`dgcosenza/mysql`](https://hub.docker.com/r/dgcosenza/mysql) | [`mysql-docker`](https://github.com/dgcosenza/mysql-docker) | `GPL-2.0-only` | Open-source | `8.4.13` | **4,728** |
| 26 | [`dgcosenza/rustdesk`](https://hub.docker.com/r/dgcosenza/rustdesk) | [`rustdesk-docker`](https://github.com/dgcosenza/rustdesk-docker) | `AGPL-3.0-only` | Open-source | `1.1.16` | **4,680** |
| 27 | [`dgcosenza/duckdns`](https://hub.docker.com/r/dgcosenza/duckdns) | [`duckdns-docker`](https://github.com/dgcosenza/duckdns-docker) | `MIT` | Open-source | `1.0.0` | **4,166** |
| 28 | [`dgcosenza/healthchecks`](https://hub.docker.com/r/dgcosenza/healthchecks) | [`healthchecks-docker`](https://github.com/dgcosenza/healthchecks-docker) | `BSD-3-Clause` | Open-source | `5.0.3` | **4,165** |
| 29 | [`dgcosenza/fail2ban`](https://hub.docker.com/r/dgcosenza/fail2ban) | [`fail2ban-docker`](https://github.com/dgcosenza/fail2ban-docker) | `GPL-2.0-or-later` | Open-source | `1.1.1` | **4,139** |
| 30 | [`dgcosenza/vscode`](https://hub.docker.com/r/dgcosenza/vscode) | [`vscode-docker`](https://github.com/dgcosenza/vscode-docker) | `MIT` | Open-source | `4.150.0` | **4,092** |
| 31 | [`dgcosenza/zen-browser`](https://hub.docker.com/r/dgcosenza/zen-browser) | [`zen-browser-docker`](https://github.com/dgcosenza/zen-browser-docker) | `MPL-2.0` | Open-source | `1.26b` | **4,058** |
| 32 | [`dgcosenza/retroarch`](https://hub.docker.com/r/dgcosenza/retroarch) | [`retroarch-docker`](https://github.com/dgcosenza/retroarch-docker) | `GPL-3.0-or-later` | Open-source | `1.20.0` | **4,051** |
| 33 | [`dgcosenza/excalidraw`](https://hub.docker.com/r/dgcosenza/excalidraw) | [`excalidraw-docker`](https://github.com/dgcosenza/excalidraw-docker) | `MIT` | Open-source | `0.18.1` | **3,940** |
| 34 | [`dgcosenza/qbittorrent`](https://hub.docker.com/r/dgcosenza/qbittorrent) | [`qbittorrent-docker`](https://github.com/dgcosenza/qbittorrent-docker) | `GPL-2.0-or-later` | Open-source | `5.1.0` | **3,905** |
| 35 | [`dgcosenza/wireguard`](https://hub.docker.com/r/dgcosenza/wireguard) | [`wireguard-docker`](https://github.com/dgcosenza/wireguard-docker) | `GPL-2.0-only` | Open-source | `1.0.20260223` | **3,768** |
| 36 | [`dgcosenza/filezilla`](https://hub.docker.com/r/dgcosenza/filezilla) | [`filezilla-docker`](https://github.com/dgcosenza/filezilla-docker) | `GPL-2.0-or-later` | Open-source | `3.68.1` | **3,751** |
| 37 | [`dgcosenza/pairdrop`](https://hub.docker.com/r/dgcosenza/pairdrop) | [`pairdrop-docker`](https://github.com/dgcosenza/pairdrop-docker) | `GPL-3.0-only` | Open-source | `1.11.3` | **3,668** |
| 38 | [`dgcosenza/smokeping`](https://hub.docker.com/r/dgcosenza/smokeping) | [`smokeping-docker`](https://github.com/dgcosenza/smokeping-docker) | `GPL-2.0-or-later` | Open-source | `2.8.2` | **3,650** |
| 39 | [`dgcosenza/scummvm`](https://hub.docker.com/r/dgcosenza/scummvm) | [`scummvm-docker`](https://github.com/dgcosenza/scummvm-docker) | `GPL-3.0-or-later` | Open-source | `2.9.0` | **3,646** |
| 40 | [`dgcosenza/transmission`](https://hub.docker.com/r/dgcosenza/transmission) | [`transmission-docker`](https://github.com/dgcosenza/transmission-docker) | `GPL-2.0-or-later` | Open-source | `4.1.0` | **3,624** |
| 41 | [`dgcosenza/tautulli`](https://hub.docker.com/r/dgcosenza/tautulli) | [`tautulli-docker`](https://github.com/dgcosenza/tautulli-docker) | `GPL-3.0-only` | Open-source | `2.19.2` | **3,599** |
| 42 | [`dgcosenza/uptime-kuma`](https://hub.docker.com/r/dgcosenza/uptime-kuma) | [`uptime-kuma-docker`](https://github.com/dgcosenza/uptime-kuma-docker) | `MIT` | Open-source | `2.5.13` | **3,553** |
| 43 | [`dgcosenza/dosbox`](https://hub.docker.com/r/dgcosenza/dosbox) | [`dosbox-docker`](https://github.com/dgcosenza/dosbox-docker) | `GPL-2.0-or-later` | Open-source | `0.74-3` | **3,538** |
| 44 | [`dgcosenza/rsnapshot`](https://hub.docker.com/r/dgcosenza/rsnapshot) | [`rsnapshot-docker`](https://github.com/dgcosenza/rsnapshot-docker) | `GPL-2.0-or-later` | Open-source | `1.5.1` | **3,413** |
| 45 | [`dgcosenza/oauth2-proxy`](https://hub.docker.com/r/dgcosenza/oauth2-proxy) | [`oauth2-proxy-docker`](https://github.com/dgcosenza/oauth2-proxy-docker) | `MIT` | Open-source | `7.15.6` | **3,209** |
| 46 | [`dgcosenza/brave`](https://hub.docker.com/r/dgcosenza/brave) | [`brave-docker`](https://github.com/dgcosenza/brave-docker) | `MPL-2.0` | Open-source | `1.101.63` | **3,055** |
| 47 | [`dgcosenza/homeassistant`](https://hub.docker.com/r/dgcosenza/homeassistant) | [`homeassistant-docker`](https://github.com/dgcosenza/homeassistant-docker) | `Apache-2.0` | Open-source | `2026.12.2` | **812** |
| 48 | [`dgcosenza/dosbox-x`](https://hub.docker.com/r/dgcosenza/dosbox-x) | [`dosbox-x-docker`](https://github.com/dgcosenza/dosbox-x-docker) | `GPL-2.0-or-later` | Open-source | `2026.12.01` | **461** |
| 49 | [`dgcosenza/dosbox-staging`](https://hub.docker.com/r/dgcosenza/dosbox-staging) | [`dosbox-staging-docker`](https://github.com/dgcosenza/dosbox-staging-docker) | `GPL-2.0-or-later` | Open-source | `0.83.1` | **377** |
| 50 | [`dgcosenza/apprise-api`](https://hub.docker.com/r/dgcosenza/apprise-api) | [`apprise-api-docker`](https://github.com/dgcosenza/apprise-api-docker) | `MIT` | Open-source | `2.4.0` | **292** |
| 51 | [`dgcosenza/jellyfin`](https://hub.docker.com/r/dgcosenza/jellyfin) | [`jellyfin-docker`](https://github.com/dgcosenza/jellyfin-docker) | `GPL-2.0-only` | Open-source | `12.4` | **154** |
| 52 | [`dgcosenza/ffmpeg`](https://hub.docker.com/r/dgcosenza/ffmpeg) | [`ffmpeg-docker`](https://github.com/dgcosenza/ffmpeg-docker) | `GPL-2.0-or-later` | Open-source | `9.1` | **153** |
| 53 | [`dgcosenza/nginx-proxy-manager`](https://hub.docker.com/r/dgcosenza/nginx-proxy-manager) | [`nginx-proxy-manager-docker`](https://github.com/dgcosenza/nginx-proxy-manager-docker) | `MIT` | Open-source | `2.17.1` | **152** |
| 54 | [`dgcosenza/postgresql`](https://hub.docker.com/r/dgcosenza/postgresql) | [`postgresql-docker`](https://github.com/dgcosenza/postgresql-docker) | `PostgreSQL` | Open-source | `18.7` | **141** |
| 55 | [`dgcosenza/bookstack`](https://hub.docker.com/r/dgcosenza/bookstack) | [`bookstack-docker`](https://github.com/dgcosenza/bookstack-docker) | `MIT` | Open-source | `26.12` | **137** |
| 56 | [`dgcosenza/netbox`](https://hub.docker.com/r/dgcosenza/netbox) | [`netbox-docker`](https://github.com/dgcosenza/netbox-docker) | `Apache-2.0` | Open-source | `4.7.7` | **137** |
| 57 | [`dgcosenza/harbor-core`](https://hub.docker.com/r/dgcosenza/harbor-core) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.15.5` | **136** |
| 58 | [`dgcosenza/traefik`](https://hub.docker.com/r/dgcosenza/traefik) | [`traefik-docker`](https://github.com/dgcosenza/traefik-docker) | `MIT` | Open-source | `3.8.2` | **135** |
| 59 | [`dgcosenza/freshrss`](https://hub.docker.com/r/dgcosenza/freshrss) | [`freshrss-docker`](https://github.com/dgcosenza/freshrss-docker) | `AGPL-3.0-or-later` | Open-source | `1.31.0` | **133** |
| 60 | [`dgcosenza/librespeed`](https://hub.docker.com/r/dgcosenza/librespeed) | [`librespeed-docker`](https://github.com/dgcosenza/librespeed-docker) | `LGPL-3.0-only` | Open-source | `1.1.6` | **131** |
| 61 | [`dgcosenza/atuin`](https://hub.docker.com/r/dgcosenza/atuin) | [`atuin-docker`](https://github.com/dgcosenza/atuin-docker) | `MIT` | Open-source | `18.28.0` | **130** |
| 62 | [`dgcosenza/caddy`](https://hub.docker.com/r/dgcosenza/caddy) | [`caddy-docker`](https://github.com/dgcosenza/caddy-docker) | `Apache-2.0` | Open-source | `2.11.9` | **127** |
| 63 | [`dgcosenza/valkey`](https://hub.docker.com/r/dgcosenza/valkey) | [`valkey-docker`](https://github.com/dgcosenza/valkey-docker) | `BSD-3-Clause` | Open-source | `9.2.2` | **127** |
| 64 | [`dgcosenza/syslog-ng`](https://hub.docker.com/r/dgcosenza/syslog-ng) | [`syslog-ng-docker`](https://github.com/dgcosenza/syslog-ng-docker) | `GPL-2.0-or-later` | Open-source | `4.13.1` | **126** |
| 65 | [`dgcosenza/harbor-jobservice`](https://hub.docker.com/r/dgcosenza/harbor-jobservice) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.15.5` | **125** |
| 66 | [`dgcosenza/harbor-portal`](https://hub.docker.com/r/dgcosenza/harbor-portal) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.15.5` | **120** |
| 67 | [`dgcosenza/harbor-registry`](https://hub.docker.com/r/dgcosenza/harbor-registry) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.15.5` | **120** |
| 68 | [`dgcosenza/harbor-trivy`](https://hub.docker.com/r/dgcosenza/harbor-trivy) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.15.5` | **104** |
| 69 | [`dgcosenza/harbor-registryctl`](https://hub.docker.com/r/dgcosenza/harbor-registryctl) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.15.5` | **101** |
| 70 | [`dgcosenza/harbor-exporter`](https://hub.docker.com/r/dgcosenza/harbor-exporter) | [`harbor-docker`](https://github.com/dgcosenza/harbor-docker) | `Apache-2.0` | Open-source | `2.15.5` | **98** |
| | **Total (70 OCI images)** | **62 repositories** | | **68 OSS · 2 wrappers** | **767 signed releases** | **270,366** |

## Catalog Architecture — FNX Labs 70 Milestone Completed

The FNX Labs catalog completed its expansion to **62 repositories / 70 published OCI images**, adding 16 open-source infrastructure repositories (+22 OCI images) under identical zero-fixable-CVE, Cosign, SBOM, SLSA L3, 3-registry parity, and OpenSSF Best Practices Passing standards:

- **Databases & Caching:** `postgresql-docker`, `valkey-docker`
- **Operations & Observability:** `atuin-docker`, `syslog-ng-docker`, `apprise-api-docker`, `librespeed-docker`
- **Reverse Proxies & Edge:** `caddy-docker`, `traefik-docker`, `nginx-proxy-manager-docker`
- **Documentation & Infrastructure Management:** `netbox-docker`, `bookstack-docker`, `freshrss-docker`
- **Media & Automation:** `ffmpeg-docker`, `jellyfin-docker`, `homeassistant-docker`
- **Cloud-Native Registry Stack (7 OCI images):** `harbor-docker` (`harbor-core`, `harbor-portal`, `harbor-jobservice`, `harbor-registry`, `harbor-registryctl`, `harbor-trivy`, `harbor-exporter`)

## License

This impact report and all catalog packaging/governance workflows are licensed under the [MIT License](https://github.com/dgcosenza/dgcosenza/blob/main/LICENSE) — copyright **Daniel G. Cosenza from FNX Labs**.
