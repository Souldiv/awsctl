# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.1](https://github.com/Souldiv/awsctl/compare/v1.5.0...v1.5.1) - 2026-12-02

### Other

- first release after 1.2.4 to 1.5.0 were withdrawn; it has the same features as 1.5.0

## [1.5.0](https://github.com/Souldiv/awsctl/compare/v1.4.0...v1.5.0) - 2026-11-17 [YANKED]

### Added

- write eks --tunnel contexts into the kubeconfig kubectl reads ([#52](https://github.com/Souldiv/awsctl/pull/52))

### Fixed

- remove tunnel contexts from a shared kubeconfig on exit ([#50](https://github.com/Souldiv/awsctl/pull/50))

## [1.4.0](https://github.com/Souldiv/awsctl/compare/v1.3.0...v1.4.0) - 2026-11-06 [YANKED]

### Added

- tunnel to several EKS clusters, keep them alive, and show their status ([#48](https://github.com/Souldiv/awsctl/pull/48))

## [1.3.0](https://github.com/Souldiv/awsctl/compare/v1.2.4...v1.3.0) - 2026-11-06 [YANKED]

### Added

- add eks --tunnel to reach private clusters over SSM ([#46](https://github.com/Souldiv/awsctl/pull/46))

## [1.2.4](https://github.com/Souldiv/awsctl/releases/tag/v1.2.4) - 2026-11-02 [YANKED]

### Fixed

- let release-plz publish awsctl to crates.io ([#32](https://github.com/Souldiv/awsctl/pull/32))

### Other

- release binaries with dist and publish to crates.io ([#31](https://github.com/Souldiv/awsctl/pull/31))

## [1.2.3](https://github.com/Souldiv/awsctl/compare/v1.0.5...v1.2.3) - 2026-11-02

### Other

- add release-plz release PRs and tagging ([#29](https://github.com/Souldiv/awsctl/pull/29))
- move macOS jobs to macos-15 ([#28](https://github.com/Souldiv/awsctl/pull/28))
