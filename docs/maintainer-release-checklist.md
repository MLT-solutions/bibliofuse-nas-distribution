# Maintainer release checklist

This is a publication checklist, not an end-user install guide.

## Repository

- [x] Create a public GitHub repository for these distribution files.
- [x] Keep the server source repository private.
- [x] Confirm the public repository contains no source, credentials, private addresses,
      production configuration, signing material or customer/library data.
- [ ] Before every public push and release-tag creation, audit the staged files and final
      tag against the allowlist: documentation, Compose templates, approved static
      assets, checksums and release binaries only. Reject source directories, Dockerfiles
      and code extensions (`.go`, `.js`, `.ts`, `.swift`, `.py`, `.java`, `.cs`, `.rs`,
      `.c`, `.cpp`, `.h`).
- [ ] Add a support/contact path and an explicit license or terms decision.
- [ ] Link the repository from the NAS/Docker page on `bibliofuse.com`.

## Container

- [x] Build from an immutable private-source commit and version tag.
- [x] Publish `linux/amd64` and `linux/arm64`.
- [x] Publish a numbered tag and only then move `latest`.
- [x] Include OCI provenance and SBOM attestations.
- [x] Set the GHCR package visibility to public.
- [x] Verify an anonymous pull with an empty Docker credential store.
- [x] Inspect the final image and confirm it contains only required runtime artifacts.
- [x] Record the image digest in the GitHub Release.

Docker `0.1.2` was anonymously pulled and verified on 2026-07-19. The published
multi-platform image digest reported by Docker is
`sha256:994682d50c3ddfc33e2b515557f265a93b347d606b876043be9bcb792c4f8f57`.

Docker `0.1.3` was anonymously pulled and runtime-verified on 2026-07-19. The published
multi-platform image digest reported by Docker is
`sha256:9db0f641664c62e5bc44c80c879a8437b545a7adc2a6d16a2d617f7dc21c035f`.

Docker `0.1.5` was published on 2026-07-22 with local-Wi-Fi Bonjour discovery and the
multi-platform digest `sha256:6bf3d1252d4372385aa9e6ca1488cebe8f44a6c407724e86db662cd6eb0bca4d`.

Docker `0.1.6` was published with the browser localization bundle and the multi-platform
digest `sha256:f8bb79cc17c32ebb562343c52d040b0092c473ea227d3e5e7dc5929c043b83b6`.

Docker `0.1.7` was anonymously pulled and verified on 2026-07-27 (empty
`~/.docker/config.json`, public GHCR package visibility confirmed via the API). The
published multi-platform image digest reported by Docker is
`sha256:0ef6b49d2ae2534fdb72e4b064563e9a6c7291bb33313b29ce9c16c772843e5f`.

Docker `0.1.8` was anonymously pulled and verified on 2026-07-27 (public GHCR package
visibility confirmed via the API, `docker manifest inspect` succeeded with no stored
`ghcr.io` credentials). The published multi-platform image digest reported by Docker is
`sha256:865a24b5006528faf784e304df4029dbdebfe135044eaf3c51deb7881e926e8c`. This release
fixes an iOS WebKit crash reproduced and diagnosed on a physical iPhone via Console.app
system log capture — see [v0.1.8 release notes](releases/v0.1.8.md).

Docker `0.1.9` was anonymously pulled and verified on 2026-08-07 (`docker manifest
inspect` succeeded with no stored `ghcr.io` credentials in `~/.docker/config.json`).
The published multi-platform image digest reported by Docker is
`sha256:27e004d5c966b494fba17650917cb620b655257507af019fc95b98f6044ef20a`. This release
adds the Tailscale Serve Remote Access and Subnet Access Settings wizards for reaching
Kavita/Komga remotely — see [v0.1.9 release notes](releases/v0.1.9.md). The Synology
`.spk` was rebuilt as `BiblioFuseNAS-0.1.0-0043-x86_64.spk` and fresh-install, upgrade
and uninstall were validated on a physical DS923+. ARM64 `.spk` remains unbuilt.

Docker `0.1.10` was anonymously fetched and inspected through the public GHCR registry
API on 2026-08-10. The OCI index contains `linux/amd64` and `linux/arm64` images plus
provenance/SBOM attestation manifests. Both runtime filesystems contain the stripped,
static BiblioFuse executable and required Alpine runtime files, with no source tree,
Dockerfile or source-code files. The multi-platform digest is
`sha256:826995ce40f6b1a93b33b87795969516613e1649859ae49a4a2982d1c8aa1b8d`.
The DSM 7 x86-64 package was rebuilt as `BiblioFuseNAS-0.1.0-0050-x86_64.spk`;
physical Synology fresh-install and upgrade validation for build 0050 remains pending.

Docker `0.1.11` was anonymously fetched and inspected through the public GHCR registry
API on 2026-08-18 (no stored `ghcr.io` credentials in `~/.docker/config.json`). The OCI
index contains `linux/amd64` and `linux/arm64` images plus provenance/SBOM attestation
manifests. The `linux/amd64` image's layers were downloaded and listed directly:
one layer holds only the stripped, trimpathed static BiblioFuse executable at
`/usr/local/bin/bibliofuse`, the base layers hold only expected Alpine/busybox and
ca-certificates files, and the final layer holds only the empty `/config`, `/cache` and
`/library` directories — no source tree, `Dockerfile`, or absolute local machine paths
in any layer or embedded in the binary's symbol table. The multi-platform digest is
`sha256:87e95083f6b09f10b1f5e0205b1ad3508923ecbb8710e9863ad018f50ded5187`.
The DSM 7 x86-64 package was rebuilt as `BiblioFuseNAS-0.1.0-0056-x86_64.spk`
(SHA-256 `f0ee31922b51afddecf196425f838aa0b23c9e5da228da55ae86754a243424d4`); its archive
was extracted and inspected locally with the same result. Physical Synology
fresh-install and upgrade validation for build 0056 remains pending.

Docker `0.1.12` carries the EPUB illustration fix — see [v0.1.12 release notes](releases/v0.1.12.md).
It was anonymously fetched and inspected through the public GHCR registry API on
2026-09-02 (registry token obtained with no credentials, confirming public visibility).
The OCI index contains `linux/amd64` and `linux/arm64` images plus provenance/SBOM
attestation manifests. The `linux/amd64` image's four layers were downloaded and listed
directly: the base layers hold only expected Alpine/busybox and ca-certificates files,
one layer holds only the stripped, trimpathed static BiblioFuse executable at
`/usr/local/bin/bibliofuse`, and the final layer holds only the empty `/config`, `/cache`
and `/library` directories — no source tree, `Dockerfile`, code-extension files, or
absolute local machine paths in any layer or embedded in the binary. The multi-platform
digest is `sha256:f68f59e67bd09479008e371b54589ba1da8c11061532428b0d5882031e8aaa5a`.
The DSM 7 x86-64 package was rebuilt as
`BiblioFuseNAS-0.1.0-0057-x86_64.spk` (SHA-256
`e2db3a1ea084bbc43c228d7c3d060a91d650b89618bb5d0802b1bc3ebc721b14`); its archive was
extracted and inspected locally — one static, stripped, trimpathed server executable plus
package metadata, UI resources and the port-config file, with no source tree, no
`Dockerfile`, no code-extension files and no absolute local machine paths. Build 0057 was
installed on physical Synology hardware and the EPUB illustration fix verified there
before release.

Docker `0.1.13` carries progress, bookmark and annotation sync — see
[v0.1.13 release notes](releases/v0.1.13.md). Its OCI index (inspected on 2026-10-10)
contains `linux/amd64` and `linux/arm64` images plus provenance/SBOM attestation
manifests. The multi-platform digest is
`sha256:07fd2e5d07481b9ebcd2a2263292407e0e732be8ad04c27b8bf0b1c24673d5d1`.
The DSM 7 x86-64 package was rebuilt as `BiblioFuseNAS-0.1.0-0066-x86_64.spk` (SHA-256
`775a7a81b5b911e7876f554ffe097cc8b6e5230ee99c30b9294bed075e2f38a7`); its archive was
extracted and inspected locally — one static, stripped, trimpathed server executable plus
package metadata, UI resources and the port-config file, with no source tree, no
`Dockerfile`, no code-extension files and no absolute local machine paths. Build 0065 was
installed and tested on physical Synology hardware before release; build 0066 is the same
code with only the build number incremented.


Docker `0.1.14` carries the browser-reader page-resume fix — see
[v0.1.14 release notes](releases/v0.1.14.md). It was anonymously fetched and inspected
through the public GHCR registry API on 2026-10-11 (registry token obtained with no
credentials, confirming public visibility). The OCI index contains `linux/amd64` and
`linux/arm64` images plus provenance/SBOM attestation manifests. Both images' four layers
were downloaded and listed directly: the base layers hold only expected Alpine/busybox
and ca-certificates files, one layer holds only the stripped, trimpathed static
BiblioFuse executable at `/usr/local/bin/bibliofuse`, and the final layer holds only the
empty `/config`, `/cache` and `/library` directories — no source tree, `Dockerfile`,
code-extension files, or absolute local machine paths, usernames or credentials in any
layer or embedded in either binary. The multi-platform digest is
`sha256:436904f6c95468b84aab8889a0789e3823c2812fc19ba0b4eb21b7738e0ecf6d`.
The DSM 7 x86-64 package was built as `BiblioFuseNAS-0.1.0-0067-x86_64.spk` (SHA-256
`94b06ec02630ea45b922af50aa43a1962af6b9e1ae2cecfb4d738e60d7575c40`); its archive was
extracted and inspected locally with the same result. Build 0067 was installed and tested
on physical Synology hardware before release. The 0.1.13 Compose files had still pinned
`0.1.12`; the Compose files now default to `0.1.14`.

Docker `0.1.15` carries tag and rating sync — see [v0.1.15 release notes](releases/v0.1.15.md).
It was anonymously fetched and inspected through the public GHCR registry API on
2026-11-01 (registry token obtained with no credentials, confirming public visibility).
The OCI index contains `linux/amd64` and `linux/arm64` images plus provenance/SBOM
attestation manifests. Both images' four layers were downloaded and listed directly:
the base layers hold only expected Alpine/busybox and ca-certificates files, one layer
holds only the stripped static BiblioFuse executable at `/usr/local/bin/bibliofuse`, and
the final layer holds only the empty `/config`, `/cache` and `/library` directories — no
source tree, `Dockerfile`, code-extension files, or absolute local machine paths,
usernames or credentials in any layer or embedded in either binary (the only
`PRIVATE KEY` strings are Go standard-library PEM labels). The multi-platform digest is
`sha256:97b849df7518d96dd6712cf7d04f75d5c8f7816679ef161bfef9c1bb3172fa01`.
The DSM 7 x86-64 package was built as `BiblioFuseNAS-0.1.0-0068-x86_64.spk` (SHA-256
`5cfc9480558f2746232ed8d1386093c9d52451b6bdfd67f6f5eff0882c44e5a0`); its archive was
extracted and inspected locally with the same result. Build 0068 was installed and tested
on physical Synology hardware before release.

Docker `0.1.16` carries publisher chapter labels in the EPUB browser reader — see
[v0.1.16 release notes](releases/v0.1.16.md). It was anonymously fetched and inspected
through the public GHCR registry API on 2026-12-06 (registry token obtained with no
credentials, confirming public visibility). The OCI index contains `linux/amd64` and
`linux/arm64` images plus provenance/SBOM attestation manifests, and `latest`, `0.1` and
`0.1.16` all resolve to it. Both images' four layers were downloaded and listed directly:
the base layers hold only expected Alpine/busybox and ca-certificates files, one layer
holds only the stripped static BiblioFuse executable at `/usr/local/bin/bibliofuse`, and
the final layer holds only the empty `/config`, `/cache` and `/library` directories — no
source tree, `Dockerfile`, code-extension files, or absolute local machine paths,
usernames or credentials in any layer or embedded in either binary (the only
`PRIVATE KEY` strings are Go standard-library PEM labels). The multi-platform digest is
`sha256:4e684fa9afc318d8cb1fa2ad8c8ce69819c1b733a9fa64bfa19ebb3bbeac51f2`.
The DSM 7 x86-64 package was built as `BiblioFuseNAS-0.1.0-0069-x86_64.spk` (SHA-256
`863db425c968483ae4879e747284b768c137aab4aa44094e67d28c88f7960194`); its archive was
extracted and inspected locally with the same result. Build 0069 has not been separately
installed on physical Synology hardware; it differs from the tested 0068 build only in the
EPUB navigation change.

Docker `0.1.17` carries host-side single-book compression for native clients, Delete in the
web library, and rename-state carry-over checked by file content — see
[v0.1.17 release notes](releases/v0.1.17.md). It was anonymously fetched and inspected through
the public GHCR registry API on 2026-12-08 (registry token obtained with no credentials,
confirming public visibility). The OCI index contains `linux/amd64` and `linux/arm64` images
plus provenance/SBOM attestation manifests, and `latest`, `0.1` and `0.1.17` all resolve to
it. Both images' four layers were downloaded and listed directly: the base layers hold only
expected Alpine/busybox and ca-certificates files, one layer holds only the stripped static
BiblioFuse executable at `/usr/local/bin/bibliofuse`, and the final layer holds only the empty
`/config`, `/cache` and `/library` directories — no source tree, `Dockerfile`, code-extension
files, or absolute local machine paths, usernames, private LAN addresses or credentials in
any layer or embedded in either binary (the only `PRIVATE KEY` strings are Go standard-library
PEM labels). The multi-platform digest is
`sha256:7c1e2105490bf2bd7e1fec9b38db008bd5f93baf4bc3c87704fcfa61f03a2301`.
The DSM 7 x86-64 package was built as `BiblioFuseNAS-0.1.0-0083-x86_64.spk` (SHA-256
`f687f36b4c318e7a9dcd269affb9d52d67c601a02e51f55a79c98b9560a85e97`); its archive was
extracted and inspected locally: the server executable and the bundled libwebp `cwebp`
encoder (both static and stripped), package metadata, scripts, UI resources, the port-config
file and `LICENSES.txt`, with no source tree, no `Dockerfile`, no code-extension files, no
absolute local machine paths and no secrets; the only private addresses are the
`192.168.0.x` placeholder examples in the Tailscale help text. Build 0083 has not been
separately installed on physical Synology hardware. Host compression was exercised on earlier
development builds; the two rename-state fixes in this build are covered by automated tests
only.

Docker `0.1.18` adds Delete for paired devices (`DELETE /api/book/{id}`) — see
[v0.1.18 release notes](releases/v0.1.18.md). It was anonymously fetched and inspected through
the public GHCR registry API on 2026-12-08. `latest`, `0.1` and `0.1.18` resolve to the same
multi-platform index (`linux/amd64`, `linux/arm64`). All four layers of both images were
downloaded and listed: expected Alpine and ca-certificates files, one layer holding only the
BiblioFuse executable, and the empty `/config`, `/cache` and `/library` directories. No source
files, absolute local paths, usernames, private LAN addresses or credentials were found. The
multi-platform digest is
`sha256:7b929e931e97f225f668ba6a0eaef852a5a4da4b877218ed681325f451fd9bba`.

Docker `0.1.21` adds the host consumption-stats endpoint and the browser Home tab/ebook reading-stats sheet — see [v0.1.21 release notes](releases/v0.1.21.md). The public GHCR manifest was retrieved without credentials after the tagged-source workflow completed successfully on 2026-12-17; `latest`, `0.1` and `0.1.21` resolve to the same index. Its OCI index contains `linux/amd64` and `linux/arm64` manifests plus two attestation manifests; the multi-platform digest is `sha256:04f8c4a8018a8fb0f95caa8deeff147ab30b6d11c9e782d61e9e651d5ab67936`. Both images' four layers were downloaded and listed directly: expected Alpine/busybox and ca-certificates files, one layer holding only the stripped static BiblioFuse executable at `/usr/local/bin/bibliofuse`, and the final layer holding only the empty `/config`, `/cache` and `/library` directories — no source tree, `Dockerfile`, code-extension files, or absolute local paths, usernames, credentials or private network addresses in any layer or embedded in either binary (the only private address literals are the generic `192.168.0.x`/`192.168.0.0/24` Tailscale help examples). The DSM 7 x86-64 package was built as `BiblioFuseNAS-0.1.21-0089-x86_64.spk` (SHA-256 `0bb4c7d2ddfb62b5b56bcc974c13d75c0e0755d86ffa55655ffdc3ffeff9ede9`) and inspected locally: the outer archive and inner package contain only the static server and cwebp binaries, package metadata/scripts, licenses and UI assets, with the same clean result. Build 0089 was not installed on physical Synology hardware before publication.

## Validation

- [ ] Fresh-install Docker Compose on amd64.
- [ ] Fresh-install Docker Compose on arm64.
- [ ] Fresh-install Synology Container Manager on supported physical hardware.
- [x] Verify fresh setup starts with no attached root and requires an explicit Settings
      attachment.
- [ ] Verify refresh, scheduled refresh, restart persistence, backup and restore.
- [ ] Verify CBZ/ZIP/CBR/RAR, EPUB and TXT/TEXT/Markdown with representative books.
- [ ] Verify paged and continuous comic reading, including cold and warm cache behavior.
- [ ] Verify no port `7341` mapping or advertisement.
- [x] Verify Local Wi-Fi iOS discovery and pinned HTTPS streaming against the released
      app.
- [x] Fresh-install, upgrade and uninstall the x86-64 `.spk` on a physical DS923+.
- [x] Verify the `.spk` folder picker, root removal, catalog refresh and browser reader.
- [x] Verify `.spk` Local Wi-Fi native-client pairing.
- [ ] Build and validate an ARM64 `.spk` on supported physical hardware.

## GitHub Release

- [x] Create release notes with compatibility and known limitations.
- [ ] Link versioned Compose files.
- [x] Publish checksums for downloadable assets.
- [x] Add the generic `.spk` and checksum after DSM ACL attach/detach, upgrade and
      Local Wi-Fi Bonjour validation.
- [ ] State the minimum compatible native-app version in the release notes and Synology
      package guide before publishing a new `.spk`.
- [ ] Keep older releases available for rollback, with database compatibility warnings.
- [x] Confirm `.github/workflows/publish-package-source.yml` regenerated
      `synology-repo.json` on `gh-pages` with the new release's version, link and md5
      after publishing (see `docs/synology-package.md#add-bibliofuse-as-a-package-source-recommended-for-automatic-updates`).

## Website

- [ ] State that Docker hosting and the web UI are free.
- [ ] State that Docker-to-released-iOS/visionOS is not currently supported.
- [x] Document the generic x86-64 package's read-only DSM access flow and remaining
      physical validation gate.
- [ ] Keep Premium wording attached to native-client streaming, not Docker web use.
- [ ] Set honest NAS performance expectations and recommend Mac/PC hosting for the
      smoothest reading experience.

Docker `0.1.19` adds NAS host book rename and upload support for native clients — see
[v0.1.19 release notes](releases/v0.1.19.md). The public GHCR manifest was retrieved without
credentials after the tagged-source workflow completed successfully on 2026-12-12. Its OCI
index contains `linux/amd64` and `linux/arm64` manifests plus two attestation manifests; the
multi-platform digest is
`sha256:a98f63096dae963eafa0c4aa635af7ae02d8df2b82d70bac4b3cf1dd1a1115e2`.
The DSM 7 x86-64 package was built as `BiblioFuseNAS-0.1.0-0085-x86_64.spk` (SHA-256
`e28cde1458f6e026eea1f8c15aa4f09a0bcf6c8c9faee5b8fe05823c34e9a920`) and inspected locally:
the outer archive and inner package contain only the static server and cwebp binaries,
package metadata/scripts, licenses and UI assets; no source tree, forbidden code extensions,
absolute local paths, credentials or private network addresses were found. The UI contains
only generic `192.168.0.x` subnet-router help examples. Build 0085 was not installed on
physical Synology hardware before publication.

Docker `0.1.20` replaces the NAS placeholder cover so Chinese, Japanese and Korean titles no longer
show as question marks — see [v0.1.20 release notes](releases/v0.1.20.md). The public GHCR manifest was
retrieved without credentials after the tagged-source workflow completed successfully on 2026-12-15;
`latest`, `0.1` and `0.1.20` resolve to the same index. Its OCI index contains `linux/amd64` and
`linux/arm64` manifests plus two attestation manifests; the multi-platform digest is
`sha256:e74f0d6eb2b87b5a749a9297312ed562fecb5dabd65d8ce726e9437eeab5f8b8`.
All four layers of both images were downloaded and listed: expected Alpine files, one layer holding
only the BiblioFuse executable, and the empty `/config`, `/cache` and `/library` directories. No source
files, Dockerfile, absolute local paths, usernames, credentials or private network addresses were found
(the only private address literals are the generic `192.168.0.x` Tailscale help examples).
The DSM 7 x86-64 package was built as `BiblioFuseNAS-0.1.0-0086-x86_64.spk` (SHA-256
`329c1d18f9aca6246e0662077d296a4e4186251ecc2d65dd4821f9bfa2969142`) and inspected locally: the outer
archive and inner package contain only the static server and cwebp binaries, package metadata/scripts,
licenses and UI assets, with the same clean result. Build 0086 was not installed on physical Synology
hardware before publication.
