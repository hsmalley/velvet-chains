# Changelog

All notable changes to this project are documented here. This changelog follows Keep a Changelog —
draped in velvet and bound by consent.

## [Unreleased]

## [0.2.6] — 2026-12-10

### Changed

- Raised the Rust reliquary and Python choreographer to the `0.2.6` release sigil.
- Refreshed dependencies since v0.2.5: Rust lockfile (clap 4.6.10, rand 0.10.5), npm (Next.js
  16.5.1, js-yaml 5.6.0, minimatch and brace-expansion overrides), and GitHub Actions.
- Moved runtime floors to Node 26 and Python 3.15.

### Fixed

- Named the release sigil `v0.2.6` so the `v*` trigger and both publish gates align: the `0.2.5` tag
  failed the `v<version>` check, so crates.io and PyPI never received 0.2.5 (both registries remain
  at 0.2.4 until this rite).

### Commits since v0.2.5

- Renovate dependency, lockfile, and GitHub Actions updates (#121–#183).
- Security updates for `minimatch` and `next` shipped via the documentation deployment.

## [0.2.5] — 2026-10-01

### Changed

- Refreshed the Next.js, React, Rust, npm, and GitHub Actions dependencies and lockfiles.
- Aligned ESLint and TypeScript with the versions supported by the Next.js lint plugins.
- Raised the Rust reliquary and Python choreographer to the `0.2.5` release sigil.
- Removed the obsolete TypeScript `baseUrl` setting to restore the docs build.

### Security

- Patched vulnerable npm dependency chains and updated the affected dependency overrides.

### Commits since v0.2.4

- Updated Next.js, React, Rust crates, npm tooling, and GitHub Actions.
- Refreshed lockfiles and patched vulnerable dependencies.
- Fixed the TypeScript configuration blocking the docs build.

## [0.2.4] — 2026-05-04

### Added

- A moonlit PyPI salon rite that can publish the Python choreographer when the release sigil and
  package prophecy align.

### Changed

- Raised both the Rust reliquary and the Python choreographer to the `0.2.4` sigil so the next
  release number stays ahead of the already-spent `v0.2.3` rite.
- Renewed the `Cargo.lock` and `uv.lock` sigils for the new version mark.

### Commits since v0.2.3

- 0c9d066 💎 Raise the reliquary and choreographer to the 0.2.2 sigil
- b4831ac 🐍 Unleash the choreographer upon the moonlit PyPI salon

## [0.2.3] — 2026-05-04

### Added

- A star-forged crates.io rite that can cast the Rust reliquary into the bazaar when the crate
  version consents to the release sigil.

### Changed

- Elevated the cargo release job and changelog diction to full corsair melodrama.

### Commits since v0.2.2

- e788590 🌋 Hurl the voidlight reliquary into the star-forged bazaar

## [0.2.2] — 2026-05-04

### Added

- A full Next 16 linting path for the docs app, including flat ESLint configuration.
- Stronger release handling so GitHub Releases receive the intended relics instead of a stray
  manifest scrap.

### Changed

- Pre-commit and pre-push rituals now invoke the living ESLint rite instead of the vanished
  `next lint`.
- Release lore and maintenance notes now speak the current Next 16 truth.
- Safe dependency refreshes landed across the docs stack, Rust engine, and workflow armada.

### Security

- Continued the dependency hardening march with Next, MDX, Rust crate, and GitHub Actions updates
  carried into this rite.

### Notes

- Minimum Node >= 20; Next 16.

### Commits since v0.2.1

- d77d784 ✨ Reforge the toolchain in Next 16 velvet
- 391c62a ✨ Unfurl release relics with proper corsair precision
- 6f42fd2 🔥(deps): Bump clap from 4.5.51 to 4.5.60 in /voidlight_engine (#59)
- cd56d2c 🔥(deps): Bump rand from 0.9.3 to 0.10.1 in /voidlight_engine (#60)
- b5c1016 🎭(deps): Bump actions/upload-artifact from 4 to 7 (#58)
- 6b31b5b 🎭(deps): Bump actions/deploy-pages from 4 to 5 (#57)
- 7743af0 🎭(deps): Bump actions/upload-pages-artifact from 4 to 5 (#56)
- 0008908 🎭(deps): Bump actions/github-script from 8 to 9 (#55)
- 2adf262 🎭(deps): Bump actions/download-artifact from 6 to 8 (#54)
- d91723e Bump the npm_and_yarn group across 1 directory with 5 updates (#53)
- 782bfe0 Update dependency @next/mdx to v16 (#52)
- 1dad954 Update dependency @next/mdx to v14.2.35 (#32)
- aef83ce Update Node.js to v24 (#47)
- 7a38da1 Update dependency next to v15 [SECURITY] (#29)
- 3b01187 Update Rust crate rand to v0.9.3 [SECURITY] (#28)
- 68d8221 Merge pull request #51 from hsmalley/chore/renovate-broad-automerge
- dcd1162 🤖 Configure Renovate for broad automerge
- e5db4b3 Updating Cargo Lock
- fc3f915 Merge pull request #17 from hsmalley/alert-autofix-7
- 48211aa Potential fix for code scanning alert no. 7: Workflow does not contain permissions
- 5f3ff93 Merge pull request #13 from hsmalley/dependabot/github_actions/actions/download-artifact-6
- 4d1802e Merge pull request #12 from hsmalley/dependabot/github_actions/actions/github-script-8
- c756828 Merge pull request #11 from hsmalley/dependabot/github_actions/actions/setup-node-6
- 54e6733 Merge pull request #15 from hsmalley/dependabot/cargo/voidlight_engine/clap-4.5.51
- 8ac3c0a 🔥(deps): Bump clap from 4.5.50 to 4.5.51 in /voidlight_engine
- ed2afe0 🎭(deps): Bump actions/download-artifact from 4 to 6
- 4a116a3 🎭(deps): Bump actions/github-script from 7 to 8
- efcbd00 🎭(deps): Bump actions/setup-node from 5 to 6
- 081d2e7 🎭(deps): Bump peter-evans/create-pull-request from 6 to 7
- be87e5e Merge pull request #9 from hsmalley/dependabot/cargo/voidlight_engine/clap-4.5.50
- 32e5d6d 🔥(deps): Bump clap from 4.5.49 to 4.5.50 in /voidlight_engine
- 4c03336 Merge pull request #8 from hsmalley/dependabot/cargo/voidlight_engine/clap-4.5.49
- 874c380 🔥(deps): Bump clap from 4.5.48 to 4.5.49 in /voidlight_engine
- b174ffa Fixed thread_rng to grow the bonds between us
- a67745e reconcile(ci): remove merge fallback; rely on enable-pull-request-automerge (avoids input
  warnings)
- 06e2663 adorn(ci): deepen on-theme messaging for docs auto-merge + label sync summaries
- ab662a9 ritual(ci): write uv.lock.sha256 only when uv.lock actually changes
- 8dc5283 ritual(ci): skip lock PR when no diff; add summary (prettier)
- 097e1e6 reconcile(ci): unify lock PR creation to a single step (avoid duplicate
  create-pull-request runs)
- 3ee05bc should fix things
- 588478f reconcile(ci): fix label sync inputs (yaml-file) and labels.yml format (list at root)
- 60abf74 adorn(ci): docs-only auto-merge + triage cleanup (prettier)
- 21e3e2f adorn(ci): auto-label PRs, triage on open, CODEOWNERS, and label sync - corsair-themed
  (prettier)
- abda800 adorn(templates): add on-theme issue forms (bug, feature, release) and config (EOF fixed)
- dbbe826 adorn(ci): elevate release workflow step names to full Velvet Chains diction
- 55937f4 reconcile(ci): pass tag_name to gh-release and gate job on tag or input (prettier)
- 709dc77 locks of packing
- 6160316 bind(runtime): pin Node 20 via .nvmrc/.node-version; align release CI to setup-node@v5
- c672096 reconcile(build): remove deprecated next export; rely on output: 'export' in Next 14
- 3dacb26 reconcile(ci): fix Windows packaging step (use PowerShell Compress-Archive + Get-FileHash)
- 23d65ed reconcile(ci): use bash shell for Rust detection step on Windows
- 811588d reconcile(ci): create uv venv before uv pip in release workflow
- bad0bb2 unveil(docs): Add on-site release notes (pages/releases) and unignore path
- c64329a unveil: Patch Rite v0.2.1 — changelog + version

## [0.2.1] — 2025-10-13

### Added

- Next.js pages: `pages/_app.js`, `pages/_document.js`, `pages/index.js`.
- MDX path via `@next/mdx` and `@mdx-js/*`.
- Global styles: `styles/globals.css`; new sigil: `public/favicon.svg`.
- `voidlight_engine/` (Rust) and `voidlight_hooks/voidlight-commit-ritual`.
- Ritual scripts: `scripts/build_lore_json.py`, `scripts/validate_lore.py`.

### Changed

- Release and lock workflows under `.github/workflows/` refined.

### Notes

- Minimum Node >= 20; Next 16.

### Commits since v0.2.0

- 6cf5136 Renewed the bonds of the lock ritual
- a019565 Renewed the bonds of the lock ritual
- f49e524 Restoring the voidlight_engine after oopsie
- a476300 Restoring a few more things... oppsie!
- e98d1df Wow, I really messed up

[Unreleased]: https://github.com/hsmalley/velvet-chains/compare/v0.2.5...HEAD
[0.2.5]: https://github.com/hsmalley/velvet-chains/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/hsmalley/velvet-chains/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/hsmalley/velvet-chains/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/hsmalley/velvet-chains/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/hsmalley/velvet-chains/compare/v0.2.0...v0.2.1
