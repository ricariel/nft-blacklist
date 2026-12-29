# Changelog

All notable changes to this repository.
Generated automatically from [Conventional Commits](https://www.conventionalcommits.org) via [git-cliff](https://git-cliff.org).

## [Unreleased]

### 🐛 Bug Fixes

- **ci**: Keep every pre-commit run on main ([e4cb3e2](https://git.zyria.de/pyrox/nft-blacklist/commit/e4cb3e267923740f4c952ef520a069d90ad8ea93))

### ⬆️ Dependencies

- **deps**: Update pre-commit hook pyrox/pre-commit-hooks ( v1.3.0 → v1.4.1 )
- **deps**: Update pre-commit hook pyrox/pre-commit-hooks ( v1.2.3 → v1.3.0 )
- **deps**: Update pre-commit hook pyrox/pre-commit-hooks ( v1.2.1 → v1.2.3 )
- **deps**: Update pre-commit hook pyrox/pre-commit-hooks ( v1.2.0 → v1.2.1 )
- **deps**: Update pre-commit hook pyrox/pre-commit-hooks ( v1.1.3 → v1.2.0 )
- **deps**: Update pre-commit hook igorshubovych/markdownlint-cli ( v0.50.0 → v0.50.1 )
- **deps**: Update pre-commit hook igorshubovych/markdownlint-cli ( v0.49.1 → v0.50.0 )

### 🔧 CI/Build

- **workflows**: Sync the workflow copies with the templates ([f266491](https://git.zyria.de/pyrox/nft-blacklist/commit/f266491e0574398a8f33c1404db6d5779a16f65c))
- **pre-commit**: Run the hooks on pull requests ([29f05d1](https://git.zyria.de/pyrox/nft-blacklist/commit/29f05d10262f15d1d0b0ff6cef7ae89d2603339b))
- **workflows**: Bind the shared actions at @v2 ([24107df](https://git.zyria.de/pyrox/nft-blacklist/commit/24107df78b93601dcdda3e55be514bbf81f8864d))
- **pre-commit**: Reject customer terms in this public repository ([5541ec7](https://git.zyria.de/pyrox/nft-blacklist/commit/5541ec7eae5ea485ab069ac9855f867dec8e1374))
- **renovate**: Pass the host rules of the registries ([e7db55d](https://git.zyria.de/pyrox/nft-blacklist/commit/e7db55ddf78dcc445a43f788b4a78b879cf44992))
- **workflows**: Gate renovate branches and cache the test deps ([48d42af](https://git.zyria.de/pyrox/nft-blacklist/commit/48d42af08d276e352a88a81854f60ac33e9f9575))
- **workflows**: Take over the english workflow templates ([0f738e3](https://git.zyria.de/pyrox/nft-blacklist/commit/0f738e3f1dddbba38ae6fc35b3598d953bebf125))
- **mirror**: Mirror the repository into the hfmdk gitlab ([b041a6f](https://git.zyria.de/pyrox/nft-blacklist/commit/b041a6f89cdb40e3c48dbd73b32190875f63076d))
- **mirror**: Run the mirrors daily and on demand ([de6276f](https://git.zyria.de/pyrox/nft-blacklist/commit/de6276f94a0d2de8a9954c6c0c6a049c3a371e0f))

## [1.1.0] - 2026-10-16 ([compare with the previous version](https://git.zyria.de/pyrox/nft-blacklist/compare/v1.0.2...v1.1.0))

### ✨ Features

- Accept established connections and export source health as metrics ([22502b6](https://git.zyria.de/pyrox/nft-blacklist/commit/22502b611753bade5c1e5aeb4d2d8035e96b8984))
- **ci**: Remove local renovate config. ([08a7eb0](https://git.zyria.de/pyrox/nft-blacklist/commit/08a7eb05c2716992ce8d8131f83a484094c2911c))

### 🐛 Bug Fixes

- **workflows**: ZYRIA_TOKEN durch den passenden Token ersetzen ([facfc53](https://git.zyria.de/pyrox/nft-blacklist/commit/facfc534564775a8b410b8cf7f5cb6dfe177411d))
- **lint**: Unicode-Hooks nur noch auf Textdateien anwenden ([8637f86](https://git.zyria.de/pyrox/nft-blacklist/commit/8637f86df577d5f00423d7a6425fca7320678f6c))
- **pre-commit**: Python-Interpreter nicht mehr auf python3.13 festnageln ([14799f3](https://git.zyria.de/pyrox/nft-blacklist/commit/14799f34dd82d7a41775ed26262b23dba9900438))
- **actions**: Sync with default action ([e1c289c](https://git.zyria.de/pyrox/nft-blacklist/commit/e1c289c555ddd6effcbee09eefb6912439db1c69))

### ⬆️ Dependencies

- **deps**: Update pre-commit hook pyrox/pre-commit-hooks ( v1.1.1 → v1.1.2 )
- **deps**: Update pre-commit hook renovatebot/pre-commit-hooks ( 44.26.0 → 44.29.4 )
- **deps**: Update pre-commit hook renovatebot/pre-commit-hooks ( 44.24.3 → 44.26.0 )
- **deps**: Update all non-major dependencies
- **deps**: Update pre-commit hook renovatebot/pre-commit-hooks ( 44.16.1 → 44.17.4 )
- **deps**: Update pre-commit hook renovatebot/pre-commit-hooks ( 44.14.12 → 44.16.1 )
- **deps**: Update pre-commit hook renovatebot/pre-commit-hooks ( 44.13.3 → 44.14.12 )
- **deps**: Update pre-commit hook renovatebot/pre-commit-hooks ( 44.13.2 → 44.13.3 )
- **deps**: Update pre-commit hook IamTheFij/ansible-pre-commit ( v0.1.2 → v1.0.1 )
- **deps**: Update pre-commit hook ansible/ansible-lint ( v25.12.2 → v26.6.0 )
- **deps**: Update pre-commit hook renovatebot/pre-commit-hooks ( 41.173.1 → 44.13.2 )
- **deps**: Update pre-commit hook psf/black ( 25.12.0 → 26.5.1 )
- **deps**: Update all non-major dependencies
- **deps**: Pin https://git.zyria.de/pyrox/actions action to a269dd6
- **deps**: Update https://code.forgejo.org/actions/checkout digest ( df4cb1c → d23441a )
- **deps**: Update https://github.com/actions/checkout digest ( df4cb1c → d23441a )
- **deps**: Update actions/checkout digest ( df4cb1c → d23441a )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.13.1 → v2.13.4 )
- **deps**: Update https://code.forgejo.org/actions/setup-python digest ( a309ff8 → ece7cb0 )
- **deps**: Update all non-major dependencies ( v2.13.0 → v2.13.1 )
- **deps**: Update all non-major dependencies ( v2.12.1 → v2.13.0 )
- **deps**: Update https://code.forgejo.org/actions/checkout digest ( de0fac2 → df4cb1c )
- **deps**: Update https://github.com/actions/checkout digest ( de0fac2 → df4cb1c )
- **deps**: Update actions/checkout digest ( de0fac2 → df4cb1c )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.12.0 → v2.12.1 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.11.3 → v2.12.0 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.11.2 → v2.11.3 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.11.1 → v2.11.2 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.11.0 → v2.11.1 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.10.0 → v2.11.0 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.9.1 → v2.10.0 )
- **container**: Update ghcr.io/renovatebot/renovate Docker tag ( 42 → 43 )
- **deps**: Update actions/setup-python digest ( 83679a8 → a309ff8 )
- **deps**: Update actions/checkout digest ( 8e8c483 → de0fac2 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.8.0 → v2.9.1 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.7.3 → v2.8.0 )
- **container**: Update ghcr.io/renovatebot/renovate Docker tag ( 39 → 42 )
- **deps**: Update https://github.com/actions/checkout action ( v5 → v6 )
- **deps**: Update https://code.forgejo.org/actions/checkout action ( v5 → v6 )
- **deps**: Update actions/checkout action ( v5 → v6 )
- **deps**: Update https://code.forgejo.org/actions/setup-python digest ( e797f83 → 83679a8 )
- **deps**: Update actions/checkout action ( v4 → v5 )
- **deps**: Update https://code.forgejo.org/actions/checkout action ( v4 → v5 )
- **deps**: Update https://code.forgejo.org/actions/setup-python action ( v5 → v6 )
- **deps**: Update https://github.com/actions/checkout action ( v4 → v5 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.7.2 → v2.7.3 )
- **deps**: Update https://github.com/actions/checkout digest ( 11bd719 → 08eba0b )
- **deps**: Update https://code.forgejo.org/actions/checkout digest ( 11bd719 → 08eba0b )
- **deps**: Update actions/checkout digest ( 11bd719 → 08eba0b )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.7.1 → v2.7.2 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.7.0 → v2.7.1 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.6.1 → v2.7.0 )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.6.0 → v2.6.1 )
- **deps**: Update https://code.forgejo.org/actions/setup-python digest ( 8d9ed9a → a26af69 )
- **deps**: Update https://github.com/actions/checkout action ( v3 → v4 )
- **deps**: Update actions/checkout action ( v3 → v4 )
- **deps**: Pin dependencies
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.5.3 → v2.6.0 )
- **deps**: Update https://code.forgejo.org/actions/setup-python digest ( 4237552 → 8d9ed9a )
- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.5.0 → v2.5.3 )

### 🔧 CI/Build

- **renovate**: Pass heartbeat and coverage report inputs ([36eb923](https://git.zyria.de/pyrox/nft-blacklist/commit/36eb923f6970bc0830f03947ea368ade717b6015))
- **workflows**: Semver-bump, changelog und commitlint ergänzen ([7e1a1e2](https://git.zyria.de/pyrox/nft-blacklist/commit/7e1a1e2fe9b29eb154398e299e4fae1ead00f759))
- **pre-commit**: Von Hand ausloesbar machen ([1b59d00](https://git.zyria.de/pyrox/nft-blacklist/commit/1b59d00951dc5ceebe9479198511a59e57b69e82))
- **workflows**: Vorlagen aus pyrox/actions angleichen ([e0675f4](https://git.zyria.de/pyrox/nft-blacklist/commit/e0675f4372675be81baef4df1469067d471573d1))
- Eigene Actions auf den beweglichen Tag @v1 umstellen ([17cd8c2](https://git.zyria.de/pyrox/nft-blacklist/commit/17cd8c283198d440f5f01870512d3aff1fea4e4f))
- Secret-Scanning auf gitleaks konsolidieren ([8d6e8cd](https://git.zyria.de/pyrox/nft-blacklist/commit/8d6e8cd1e1818e4c18efc8e097bf6591efcc2923))
- Zentrale pyrox/actions @v1 nutzen ([b4474aa](https://git.zyria.de/pyrox/nft-blacklist/commit/b4474aa0fa5bc6ccdb4f55f45ac6ed06fd0df67d))

### 🧹 Miscellaneous

- **pre-commit**: Enable no-infra-leaks and pin v1.1.3
- **pre-commit**: Move unicode hooks to shared repo and refresh docs
- **lint**: Markdownlint-Funde schliessen
- **lint**: .mailmap ergaenzen
- **lint**: Erzeugtes CHANGELOG.md von den Hooks ausnehmen
- **pre-commit**: Auf gemeinsame Basis plus Profile umstellen

## [1.0.2] - 2025-02-05

### ⬆️ Dependencies

- **deps**: Update https://code.forgejo.org/actions/forgejo-release action ( v2.5.0 → v2.5.1 )
- **deps**: Pin https://code.forgejo.org/actions/forgejo-release action to 2eb5091

<!-- generated by git-cliff -->
