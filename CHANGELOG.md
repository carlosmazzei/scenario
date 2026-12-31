# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] - 2026-12-31

### Changed

- Require [pyscenario 1.0.2](https://pypi.org/project/pyscenario/1.0.2/), which accepts `telnetlib3` 5.x and declares Python 3.15 support. The library code is the same as in 1.0.1.
- Updated the documentation: cover position tracking, setup and option fields, configuration file requirements, debug logging and release process.

### Security

- Pinned GitHub Actions to commit SHAs and restricted the workflow token permissions.
- Development and CI dependencies are installed from hash-locked requirement files.

## [1.0.1] - 2026-05-31

### Added

- Cover position tracking through physical relay feedback, for shades configured with `module`, `open_channel` and `close_channel`.
- Support for setting a cover position, and `opening` / `closing` states, for those shades.

### Changed

- Require pyscenario 1.0.1.

## [1.0.0] - 2026-05-24

### Changed

- Improved logging; `pyscenario` logs now follow the integration log level.
- Updated the pyscenario dependency.
- Upgraded the development and CI environment to Python 3.14.

## [0.2.0] - 2026-02-14

### Fixed

- Bugs found during a codebase audit.
- Asynchronous path handling.

Earlier versions are described in the [GitHub releases](https://github.com/carlosmazzei/scenario/releases).

[1.0.2]: https://github.com/carlosmazzei/scenario/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/carlosmazzei/scenario/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/carlosmazzei/scenario/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/carlosmazzei/scenario/compare/v0.1.9...v0.2.0
