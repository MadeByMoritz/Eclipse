# Eclipse

Eclipse is the planned signed APT archive and release pipeline for PinkStarOS.
It is not a package manager: Debian APT/dpkg remain unchanged and usable, and
Debian security sources stay independent.

**Status: planning only.** This repository contains documentation preparation;
no archive service, published packages, signing keys, or release pipeline is
implemented. No product license has been selected.

- [Project plan, trust boundaries, release flow, and acceptance criteria](PLAN.md)
- [Repository-specific working instructions](AGENTS.md)
- [Orbit desktop](https://github.com/MadeByMoritz/orbit) — read-only reference
- [Orbit Kit source](https://github.com/MadeByMoritz/orbit/tree/main/crates/orbit-kit) — read-only; not an Eclipse dependency
- [Styleguide-for-all](https://github.com/MadeByMoritz/Styleguide-for-all) — read-only; currently private

The plan evaluates aptly, isolated builds, quarantine and offline signing.
Those are proposals, not deployed infrastructure or approved technical choices.
