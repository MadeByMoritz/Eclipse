# Eclipse project plan

## Status and vision

**Planning only. Implemented product features: none.** No package archive,
published DEB, key, build worker, or publishing service exists in this
repository. This document does not select a product license.

Eclipse is the proposed source-to-signed-package and release-infrastructure
project for PinkStarOS. It must make provenance reviewable, separate untrusted
build/import activity from signing, and publish immutable, verifiable APT
snapshots. It is not a package manager, a replacement for Debian, or an
unreviewed GitHub-to-client updater.

## Feature status

**Planned, required for a release pipeline**

- Record source repository, immutable commit/tag, owner, architecture, build
  recipe, source and binary artifacts, hashes, license/notice inventory and
  provenance for every package.
- Restrict imports to explicitly approved repositories, releases and expected
  artifact names. Reject unexpected version, architecture, file, dependency,
  checksum or signature.
- Quarantine imports. Inspect with `dpkg-deb`, Lintian, dependency checks,
  install/upgrade/remove/purge tests, license inventory and SBOM before
  staging. Build from source in a pinned clean Debian 13 environment when
  policy requires it.
- Separate `nightly`, `testing` and `stable` snapshots and identify Debian
  base/codename unambiguously. Treat released stable snapshots as immutable.
- Publish signed `InRelease`/`Release` metadata and SHA256 indexes, with a
  dedicated public keyring and `Signed-By` configuration for Eclipse only.
- Keep Debian security sources available if Eclipse, its network or MoritzLabs
  is unavailable. GitHub hosts source/releases; it is not the installed
  system's updater.
- Document atomic publication, HTTPS/cache behavior, retention, backups,
  restore, availability and a release manifest with ISO hash, package versions,
  source SHAs, Debian base, build time, changelog and support period.
- Keep signing keys out of Git and CI. Define offline/separated signing,
  access control, backups, rotation, expiry, revocation and incident procedure
  before issuing any key.

**Optional, gated**

- CDN/static hosting, automated release observation, nightly channel, artifact
  rebuilding and self-hosted runners. Each needs a threat model and explicit
  operational owner.

**Already implemented**

- No Eclipse feature is implemented. No signing key or repository endpoint is
  present in this repository.

## Proposed components and interfaces

These are responsibilities, not selected software or API contracts.

| Component | Input/output | Required controls |
|---|---|---|
| Source allowlist | Approved repo, immutable ref, expected artifacts | Reject unapproved origin/ref/architecture |
| Import/quarantine | Source packages and binaries to isolated staging | Hash/provenance checks; no signing secrets or private-network access |
| Build worker | Pinned Debian base, toolchain, source, recipe | Ephemeral, isolated, repeatable; untrusted PRs receive no secrets |
| Validation gate | DEBs, metadata, tests, license inventory, SBOM | Fail closed; record evidence and reviewer |
| Snapshot/archive | Aptly is a candidate backend; creates immutable channel snapshots | Separate Debian and Eclipse origin; verify atomic publish |
| Signing | Approved snapshot metadata | Offline or separately isolated signer; key never in repository/worker |
| Client configuration | Public keyring and deb822 APT source package | `Signed-By` scope is narrow; no GitHub token on clients |

Potential interfaces include an audited import manifest, signed Release
metadata, a Debian keyring package and a versioned artifact manifest. Their
schemas, signing format details and publication API remain undecided.

## Prerequisites and dependencies

- Debian 13 snapshot/build environment, pinned toolchains and reproducible
  package-build procedure.
- Approved package naming, architecture, source retention, release ownership
  and security support policy.
- Rootfs/package manifest requirements from PinkStarOS and signed APT test
  sources for PinkPkg and Kosmos.
- A key-management design and infrastructure owner before generating keys.
- Aptly is a candidate, not an installed or approved dependency.
- No Orbit Kit integration is required. Orbit is a read-only ecosystem
  reference.
- Audit package, build tool and artifact licenses before redistribution; do not
  infer project or upstream licenses.

## Security, privacy and operational boundaries

- Untrusted sources, tags, archive contents, package scripts and CI changes
  never receive signing credentials, production secrets or private-network
  access.
- Use least-privilege, isolated, ephemeral build/import workers. No arbitrary
  shell string assembled from release metadata.
- A checksum proves integrity relative to a value, not source authenticity;
  verify provenance and signatures as separate checks.
- Never publish unsigned or unreviewed metadata as stable. A failed gate must
  stop promotion visibly.
- Keep signing private keys, tokens, hostnames, internal DNS, certificates and
  account data outside Git, Actions logs and package manifests.
- Pinning must be narrow so Eclipse cannot silently replace Debian libc,
  kernel, APT or other core packages.
- Document key compromise, expiry, revocation, rollback limits and the
  recovery path before stable service.

## Failure cases

Reject and report: unknown repository/ref, missing source, unexpected asset,
wrong architecture, hash or signature mismatch, invalid package, unresolved
dependency, failed Lintian/test/license/SBOM check, expired or malformed index,
unavailable signer, stale snapshot, interrupted publish, inconsistent index
and pool, CDN/cache divergence, repository outage, bad key rotation, insufficient
storage and failed restore. Never promote on a timeout or missing result.

## Accessibility and documentation

No end-user graphical workflow is proposed. Operational status, review evidence
and failure reports must be understandable without color alone, keyboard
accessible, and provide text alternatives for charts. Publish English
interface/operations documentation plus German user-facing trust and update
guidance. Make failure and key-revocation instructions usable offline.

## Inspiration and references

- [aptly overview](https://www.aptly.info/doc/overview/) — snapshots and APT publication concepts.
- [Debian SecureApt](https://wiki.debian.org/SecureApt) — signed repository metadata and client trust.
- [Debian repository setup](https://wiki.debian.org/DebianRepository/Setup) — repository structure and administration.
- [Orbit](https://github.com/MadeByMoritz/orbit) and [Styleguide-for-all](https://github.com/MadeByMoritz/Styleguide-for-all) — read-only; the styleguide repository is private.

## Delivery phases

1. **Policy/design:** package provenance schema, threat model, channels,
   key-management and support decisions.
2. **Reproducible build:** isolated Debian 13 worker, deterministic inputs,
   build manifest and artifact validation with test keys only.
3. **Quarantine/staging:** allowlisted import, lint/test/license/SBOM gates and
   signed test repository; no stable publication.
4. **Operations/recovery:** key rotation/revocation, restore, outage, atomic
   publication and client integration tested.
5. **Stable gate:** independent security and license review, signed artifacts,
   source availability and support/runbook approval.

No phase beyond documentation has started here.

## Open decisions

- Aptly version/backend, hosting, domain, CDN and service owner.
- Source allowlist, release approval and whether/how builds are automated.
- Signing hardware, offline procedure, key algorithms, backup and recovery.
- Channel naming/retention, support windows and security-fix SLA.
- Reproducibility threshold and policy for binary-only upstream releases.
- SBOM format, provenance format and package review ownership.
- Debian pinning values and the exact boundary between Debian and Eclipse.

## Acceptance criteria

- [ ] A clean Debian 13 build can be repeated from recorded source, toolchain and snapshot inputs; outputs and any permitted variance are documented.
- [ ] Tests reject an unapproved repo/ref, unknown asset, wrong architecture, bad hash, unsigned or expired metadata and invalid package.
- [ ] A failed lint, dependency, license, SBOM, install/upgrade/remove/purge or reviewer gate cannot be promoted.
- [ ] A test client accepts a correctly signed Eclipse update and Debian security update while preserving Debian's separate origin.
- [ ] No test promotion can replace Debian core packages outside an explicitly reviewed policy.
- [ ] Signing secrets are absent from Git, worker, CI logs and imported PR contexts.
- [ ] Publish interruption and index/pool inconsistency are detected; restore and key rotation/revocation are exercised.
- [ ] Clients have no GitHub token dependency; an Eclipse outage does not block Debian security updates.
- [ ] Stable has a signed manifest, source references, license inventory, SBOM, security contact and tested restore procedure.
