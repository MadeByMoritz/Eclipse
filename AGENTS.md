# Eclipse repository instructions

## Scope and status

- `PLAN.md` is a proposal. No archive, signer, key, package or release pipeline
  has been implemented here.
- Do not create real signing keys, package-release workflows, hosting, CI
  secrets or a product license as part of this preparation.
- Preserve existing repository changes; no stable publication is authorized
  by a planning document.

## Trust boundaries

- Keep build/import, validation, signing and publication as distinct trust
  zones. Untrusted PRs and package scripts must never access secrets, signing
  material or private networks.
- Treat repository names, tags, filenames, package metadata and checksums as
  untrusted. Verify source provenance separately from artifact integrity.
- Never publish stable after missing/failed checks or on timeout. No unsigned
  trust fallback; Debian security sources remain independent.
- Do not put keys, tokens, internal host details, certificates or credentials
  into source, CI output, artifacts or docs.
- Do not make APT pinning broad enough to replace Debian core packages
  unintentionally.

## Reference and contribution rules

- Aptly is only a candidate pending version, license and operational review.
- [Orbit](https://github.com/MadeByMoritz/orbit),
  [Orbit Kit](https://github.com/MadeByMoritz/orbit/tree/main/crates/orbit-kit)
  and [Styleguide-for-all](https://github.com/MadeByMoritz/Styleguide-for-all)
  are read-only references. Styleguide-for-all is private: never push, edit or
  open a PR there without prior explicit permission.
- Keep plans precise about implemented versus planned behavior. Record
  unresolved schema, key, hosting, support and reproducibility decisions.
- Before review, validate links, Markdown, diffs and absence of secrets,
  unapproved licenses, product code and generated signing material.
