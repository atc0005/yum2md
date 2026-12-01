# Changelog

## Overview

All notable changes to this project will be documented in this file.

The format is based on [Keep a
Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Please [open an issue](https://github.com/atc0005/yum2md/issues) for any
deviations that you spot; I'm still learning!.

## Types of changes

The following types of changes will be recorded in this file:

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

## [Unreleased]

- placeholder

## [v0.2.2] - 2026-11-30

### Changed

- (GH-64) Build Image: Bump atc0005/go-ci from go-ci-oldstable-build-v0.23.20 to go-ci-oldstable-build-v0.23.30 in /dependabot/docker/builds
- (GH-56) CI Dependency: Bump actions/checkout from 6 to 7

### Fixed

- (GH-67) Refactor check-update pkg ver repo column matching

## [v0.2.1] - 2026-05-19

### Fixed

- (GH-49) Fix obsolete packages section handling

## [v0.2.0] - 2026-05-13

### Added

- (GH-43) Support RHEL 7 `check-update` reduced width output
- (GH-45) Emit pending package count

### Changed

- (GH-36) Build Image: Bump atc0005/go-ci from go-ci-oldstable-build-v0.23.18 to go-ci-oldstable-build-v0.23.20 in /dependabot/docker/builds

### Fixed

- (GH-32) Fix README examples
- (GH-39) Remove/Prevent unintentional binary inclusion

## [v0.1.2] - 2026-04-16

### Fixed

- (GH-26) Fix generated table column order

## [v0.1.1] - 2026-04-15

### Fixed

- (GH-19) Fix deployed binary name for dev package

## [v0.1.0] - 2026-04-15

### Added

Initial release!

This release provides an early release version of a CLI tool to convert `yum
check-update` / `dnf check-update` output (RHEL 8+) from stdin into a
Markdown-formatted table on stdout.

See the project README for additional details.

[Unreleased]: https://github.com/atc0005/yum2md/compare/v0.2.2...HEAD
[v0.2.2]: https://github.com/atc0005/yum2md/releases/tag/v0.2.2
[v0.2.1]: https://github.com/atc0005/yum2md/releases/tag/v0.2.1
[v0.2.0]: https://github.com/atc0005/yum2md/releases/tag/v0.2.0
[v0.1.2]: https://github.com/atc0005/yum2md/releases/tag/v0.1.2
[v0.1.1]: https://github.com/atc0005/yum2md/releases/tag/v0.1.1
[v0.1.0]: https://github.com/atc0005/yum2md/releases/tag/v0.1.0
