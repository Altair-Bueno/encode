# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.2](https://github.com/Altair-Bueno/encode/compare/v2.0.1...v2.0.2) - 2027-01-02

### Other

- *(deps)* update jdx/mise-action action to v5.9.1 ([#98](https://github.com/Altair-Bueno/encode/pull/98))
- *(deps)* update dependency typos to v1.54.1 ([#97](https://github.com/Altair-Bueno/encode/pull/97))
- *(deps)* update taiki-e/install-action action to v2.91.16 ([#96](https://github.com/Altair-Bueno/encode/pull/96))
- *(deps)* update dependency mr-boxington to v2.7.2 ([#95](https://github.com/Altair-Bueno/encode/pull/95))
- *(deps)* update dependency typos to v1.54.0 ([#94](https://github.com/Altair-Bueno/encode/pull/94))
- *(deps)* update github actions ([#93](https://github.com/Altair-Bueno/encode/pull/93))
- *(deps)* update taiki-e/install-action action to v2.91.14 ([#92](https://github.com/Altair-Bueno/encode/pull/92))
- *(deps)* update taiki-e/install-action action to v2.91.13 ([#90](https://github.com/Altair-Bueno/encode/pull/90))
- *(deps)* update dependency mr-boxington to v2.7.1 ([#91](https://github.com/Altair-Bueno/encode/pull/91))
- *(deps)* update jdx/mise-action action to v5.8.0 ([#89](https://github.com/Altair-Bueno/encode/pull/89))
- *(deps)* update taiki-e/install-action action to v2.91.12 ([#88](https://github.com/Altair-Bueno/encode/pull/88))
- *(deps)* update taiki-e/install-action action to v2.91.11 ([#87](https://github.com/Altair-Bueno/encode/pull/87))
- *(deps)* update dependency mr-boxington to v2.6.1 ([#86](https://github.com/Altair-Bueno/encode/pull/86))
- *(deps)* update release-plz/action digest to 657f8e1 ([#85](https://github.com/Altair-Bueno/encode/pull/85))
- *(deps)* update jdx/mise-action action to v5.7.1 ([#84](https://github.com/Altair-Bueno/encode/pull/84))
- *(deps)* update taiki-e/install-action action to v2.91.10 ([#83](https://github.com/Altair-Bueno/encode/pull/83))
- *(deps)* update dependency mr-boxington to v2.6.0 ([#82](https://github.com/Altair-Bueno/encode/pull/82))
- *(deps)* update taiki-e/install-action action to v2.91.9 ([#81](https://github.com/Altair-Bueno/encode/pull/81))
- *(deps)* update taiki-e/install-action action to v2.91.8 ([#80](https://github.com/Altair-Bueno/encode/pull/80))
- *(deps)* update jdx/mise-action action to v5.7.0 ([#79](https://github.com/Altair-Bueno/encode/pull/79))
- *(deps)* update codecov/codecov-action digest to 84b9289 ([#78](https://github.com/Altair-Bueno/encode/pull/78))
- *(deps)* update taiki-e/install-action action to v2.91.7 ([#77](https://github.com/Altair-Bueno/encode/pull/77))
- *(deps)* pin dependencies ([#74](https://github.com/Altair-Bueno/encode/pull/74))
- switch from Dependabot to Renovate and manage tools with mise ([#73](https://github.com/Altair-Bueno/encode/pull/73))
- *(deps)* bump taiki-e/install-action ([#72](https://github.com/Altair-Bueno/encode/pull/72))
- *(deps)* bump taiki-e/install-action ([#71](https://github.com/Altair-Bueno/encode/pull/71))
- *(deps)* bump taiki-e/install-action ([#70](https://github.com/Altair-Bueno/encode/pull/70))
- *(deps)* bump taiki-e/install-action ([#69](https://github.com/Altair-Bueno/encode/pull/69))
- *(deps)* bump taiki-e/install-action ([#67](https://github.com/Altair-Bueno/encode/pull/67))
- *(deps)* bump taiki-e/install-action ([#65](https://github.com/Altair-Bueno/encode/pull/65))

## [2.0.1](https://github.com/Altair-Bueno/encode/compare/v2.0.0...v2.0.1) - 2026-11-14

### Fixed

- encoder error state bugs in slice encoder and fmt::Arguments ([#63](https://github.com/Altair-Bueno/encode/pull/63))

### Other

- *(deps)* bump taiki-e/install-action ([#64](https://github.com/Altair-Bueno/encode/pull/64))
- *(deps)* bump taiki-e/install-action ([#62](https://github.com/Altair-Bueno/encode/pull/62))
- *(deps)* bump taiki-e/install-action ([#61](https://github.com/Altair-Bueno/encode/pull/61))
- *(deps)* bump taiki-e/install-action ([#60](https://github.com/Altair-Bueno/encode/pull/60))
- *(deps)* bump taiki-e/install-action ([#59](https://github.com/Altair-Bueno/encode/pull/59))
- *(deps)* bump taiki-e/install-action ([#58](https://github.com/Altair-Bueno/encode/pull/58))
- *(deps)* bump taiki-e/install-action ([#57](https://github.com/Altair-Bueno/encode/pull/57))
- *(deps)* bump taiki-e/install-action ([#56](https://github.com/Altair-Bueno/encode/pull/56))
- *(deps)* bump taiki-e/install-action ([#54](https://github.com/Altair-Bueno/encode/pull/54))

## [2.0.0](https://github.com/Altair-Bueno/encode/compare/v1.0.1...v2.0.0) - 2026-09-07

### Added

- Add bytemuck crate support for Pod types ([#49](https://github.com/Altair-Bueno/encode/pull/49))

### Fixed

- [**breaking**] remove `LengthPrefix` deref fallback that could silently drop length encoding ([#48](https://github.com/Altair-Bueno/encode/pull/48))

### Other

- *(deps)* bump taiki-e/install-action from 2.87.0 to 2.87.5 in the github-actions-updates group ([#51](https://github.com/Altair-Bueno/encode/pull/51))

## [1.0.1](https://github.com/Altair-Bueno/encode/compare/v1.0.0...v1.0.1) - 2026-09-02

### Fixed

- Use pastey instead of paste ([#44](https://github.com/Altair-Bueno/encode/pull/44))

### Other

- replace deleted actionsx/prettier with creyD/prettier_action ([#46](https://github.com/Altair-Bueno/encode/pull/46))
- *(deps)* bump the github-actions-updates group with 2 updates ([#43](https://github.com/Altair-Bueno/encode/pull/43))
- *(deps)* bump taiki-e/install-action from 2.85.13 to 2.86.5 in the github-actions-updates group ([#42](https://github.com/Altair-Bueno/encode/pull/42))
- *(deps)* bump taiki-e/install-action from 2.85.10 to 2.85.13 in the github-actions-updates group ([#41](https://github.com/Altair-Bueno/encode/pull/41))
- *(deps)* bump taiki-e/install-action from 2.85.5 to 2.85.10 in the github-actions-updates group ([#40](https://github.com/Altair-Bueno/encode/pull/40))
- *(deps)* bump taiki-e/install-action from 2 to 2.85.5 in the github-actions-updates group ([#39](https://github.com/Altair-Bueno/encode/pull/39))
- *(deps)* bump the github-actions-updates group across 1 directory with 3 updates ([#38](https://github.com/Altair-Bueno/encode/pull/38))
- improve the json example with alternative formatting ([#34](https://github.com/Altair-Bueno/encode/pull/34))
- Switch coverage tooling from cargo-tarpaulin to cargo-llvm-cov ([#33](https://github.com/Altair-Bueno/encode/pull/33))
- *(deps)* bump codecov/codecov-action ([#32](https://github.com/Altair-Bueno/encode/pull/32))
- *(deps)* bump actions/cache in the github-actions-updates group ([#31](https://github.com/Altair-Bueno/encode/pull/31))
- *(deps)* bump actions/checkout in the github-actions-updates group ([#30](https://github.com/Altair-Bueno/encode/pull/30))
- *(deps)* bump actions/checkout in the github-actions-updates group ([#28](https://github.com/Altair-Bueno/encode/pull/28))

## [1.0.0](https://github.com/Altair-Bueno/encode/compare/v0.2.4...v1.0.0) - 2025-06-29

### Fixed

- Update msrv to the smallest supported ([#26](https://github.com/Altair-Bueno/encode/pull/26))

### Other

- [**breaking**] Stabilize API for 1.0.0 ([#20](https://github.com/Altair-Bueno/encode/pull/20))

## [0.2.4](https://github.com/Altair-Bueno/encode/compare/v0.2.3...v0.2.4) - 2025-04-19

### Added

- Added IoEncoder to adapt std::io::Write ([#24](https://github.com/Altair-Bueno/encode/pull/24))

## [0.2.3](https://github.com/Altair-Bueno/encode/compare/v0.2.2...v0.2.3) - 2025-04-19

### Added

- bool arrays can now be used to encode bitflags ([#23](https://github.com/Altair-Bueno/encode/pull/23))

### Other

- Remove markdownlint in favor of prettier ([#21](https://github.com/Altair-Bueno/encode/pull/21))

## [0.2.2](https://github.com/Altair-Bueno/encode/compare/v0.2.1...v0.2.2) - 2025-04-13

### Added

- Break Encoder into StrEncoder and ByteEncoder ([#16](https://github.com/Altair-Bueno/encode/pull/16))

### Fixed

- Update the deprecated attribute with the right version ([#18](https://github.com/Altair-Bueno/encode/pull/18))
- Add missing implementations and attributes ([#17](https://github.com/Altair-Bueno/encode/pull/17))

### Other

- Switch to nightly toolchain so coverage works always ([#15](https://github.com/Altair-Bueno/encode/pull/15))
- Improve test coverage ([#10](https://github.com/Altair-Bueno/encode/pull/10))

## [0.2.1](https://github.com/Altair-Bueno/encode/compare/v0.2.0...v0.2.1) - 2025-03-26

### Added

- Add support for CString ([#12](https://github.com/Altair-Bueno/encode/pull/12))
- Implement `Encodable<E>` for more `Cow`s ([#11](https://github.com/Altair-Bueno/encode/pull/11))

### Other

- Restrict CI to main/master branches
- Cleanup ci and add codecov bot comments on PR ([#9](https://github.com/Altair-Bueno/encode/pull/9))
- *(deps)* bump the github-actions-updates group with 2 updates ([#8](https://github.com/Altair-Bueno/encode/pull/8))
- Combine coverage and doc coverage tarpaulin steps
- Remove cache as it is not needed
- Replace cargo install with taiki-e/install-action so runner doesn't
- Fix README link
- Include codecov badge
- Ensure all tests run
- Add code coverage reporting to CI workflow
- Update repository owner in release-plz workflow
- Replace GitHub Actions workflows with new CI setup based on release-plz ([#5](https://github.com/Altair-Bueno/encode/pull/5))
