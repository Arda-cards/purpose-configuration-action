# changelog

[![Keep a Changelog](https://img.shields.io/badge/Keep%20a%20Changelog-1.0.0-informational)](https://keepachangelog.com/en/1.0.0/)
[![Semantic Versioning](https://img.shields.io/badge/Semantic%20Versioning-2.0.0-informational)](https://semver.org/spec/v2.0.0.html)
![clq validated](https://img.shields.io/badge/clq-validated-success)

Keep the newest entry at top, format date according to ISO 8601: `YYYY-MM-DD`.

Categories, defined in [changemap.json](.github/clq/changemap.json):

- *major* release trigger:
  - `Changed` for changes in existing functionality.
  - `Removed` for now removed features.
- *minor* release trigger:
  - `Added` for new features.
  - `Deprecated` for soon-to-be removed features.
- *bugfix* release trigger:
  - `Fixed` for any bugfixes.
  - `Security` in case of vulnerabilities.

## [1.2.0] - 2026-12-24

### Added

- The optional `role_suffix` input is appended verbatim to `aws_role` when the role comes from the locator file.

### Fixed

- Bump `actions/checkout` from 6 to 7
- Bump `Arda-cards/pull-request-setup-action` from 1 to 2

## [1.1.0] - 2026-01-19

### Added

- As a convenience, extract the aws account ID from the role and export it as the output `aws_account_id`.

### Fixed

- Automatically annotate new pull-requests with the *assignee*, the *project*, the *iteration* and the *status*.
  It is an asynchronous event-based process that might take a minute or two to complete.
- Makefile provides for local execution of super-linter.
- Super-linter configured to skip biome.
- Bump `actions/checkout` from 5 to 6.

## [1.0.2] - 2025-08-21

### Fixed

- Default `deployment_gate` must be `none` for backward compatibility in both scenario

## [1.0.1] - 2025-08-20

### Fixed

- Default `deployment_gate` must be `none` for backward compatibility

## [1.0.0] - 2025-08-19 [YANKED]

### Added

- Extracted
