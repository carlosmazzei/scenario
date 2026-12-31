# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.5] - 2026-12-31

Versions 1.0.2 to 1.0.4 of the integration were not released.

### Changed

- Require [pyscenario 1.0.5](https://pypi.org/project/pyscenario/1.0.5/).
- The Reconnect option now also applies when an established connection drops. If you turned it off, the integration no longer reconnects by itself; reload it or turn the option on.
- Commands sent while the connection is down are discarded instead of being sent after reconnecting.
- Updated the documentation: cover position tracking, setup and option fields, configuration file requirements, debug logging and release process.

### Removed

- The UDP option in the setup form, which never worked. If you configured the integration with UDP, remove it and add it again with TCP.

### Fixed

- The setup no longer reports success when the connection fails and Reconnect is disabled; Home Assistant retries it instead. Network errors such as an unreachable host are retried too.
- A stop scheduled by a cover position request no longer interrupts a later command.
- The options screen labelled the send delay in milliseconds; the value is in seconds.

Through pyscenario 1.0.5:

- Reconnecting no longer creates an extra response processing task each time.
- A light or shade referring to an undeclared zone is reported as a configuration error.
- The connection no longer relies on deprecated `telnetlib3` calls.
- An error while processing a response no longer stops the processing of later responses.
- An error in one device update no longer prevents other devices from being updated or the connection from being re-established.
- The device configuration file no longer fails to load when the `lights` or `shades` section is missing.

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

[1.0.5]: https://github.com/carlosmazzei/scenario/compare/v1.0.1...v1.0.5
[1.0.1]: https://github.com/carlosmazzei/scenario/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/carlosmazzei/scenario/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/carlosmazzei/scenario/compare/v0.1.9...v0.2.0
