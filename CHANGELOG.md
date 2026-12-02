# Changelog

All notable changes to this project will be documented in this file.

## 2026-12-01

### General

#### Changed

- Switched bitnami charts to the OCI registry `oci://registry-1.docker.io/bitnamicharts`.

### helmupdater 0.2.10

#### Changed

- Cache HTTP repository index per run and parse it with libyaml, speeding up updates of charts sharing a large repo (e.g. bitnami).

## 2026-08-11

### helmupdater 0.2.9

#### Changed

- Filter dummy tags in OCI repositories [#123](https://github.com/nix-community/nixhelm/issues/123).

## 2026-07-21

### General

#### Added

- Added some background context to README as per [#105](https://github.com/nix-community/nixhelm/issues/105).

#### Fixed

- Corrected minor structure inconsistencies in CHANGELOG.

### helmupdater 0.2.8

#### Changed

- Updated pytest version, addressed deprecations in test suite.

## 2026-07-20

### General

#### Changed

- Updated flake inputs.

### helmupdater 0.2.7

#### Changed

- Updated dependencies.

#### Fixed

- Fixed failing test for `git.add_and_commit`.

## 2026-02-09

### helmupdater 0.2.6

#### Fixed

- Fixed how `git.has_changes` handles the check.
  - This corrects `helmupdater init --commit` issue where commit was not created.

## 2026-02-06

### helmupdater 0.2.5

#### Added

- Added `-v/--verbose` flag and `LOG_LEVEL` env variable to control logging.
- Added readme for the helmupdater.

#### Changed

- Changed logging from `print()` to structlog.
  - This addresses the issue with output buffering in CI.

## 2026-02-05

### helmupdater 0.2.4

#### Fixed

- Fixed wrong version output in commit message in `update-all` action ([#85](https://github.com/nix-community/nixhelm/issues/85)).

## 2026-01-11

### helmupdater 0.2.3

#### Changed

- Changed version parsing in `registry.get_versions()`:
  - Now skips invalid version strings during parsing and raises an error if all versions are invalid.
  - Filters out prerelease versions (alpha, beta, rc, dev) - only stable releases are returned.
- Changed version handling in `chart.update()` - now updates to the latest stable version only:
  - If the current version is higher than the latest available stable version, it will be downgraded.
  - This handles "yanked" versions and prevents prerelease versions from being selected.

## 2026-01-08

### General

#### Added

- Specified a default nix formatter (`nixfmt-tree`) in `flake.nix`.
- Added an ad-hoc single-chart update GitHub action (`update-chart`).

#### Changed

- `flake.nix`: Switched from `poetry2nix` to `uv2nix` (`poetry2nix` is currently unmaintained).
- Updated existing GitHub actions with the changes introduced in `helmupdater`.

### helmupdater 0.2.2

#### Changed

- Changed chart version parsing from `semver` to `packaging.version` as it is more permissive.

#### Fixed

- Fixed chart version parsing.
- Fixed exception handling in `update-all` command.

### helmupdater 0.2.1

#### Fixed

- Fixed an error with running "git commit" on no changes. Now empty changes are skipped.

### helmupdater 0.2.0

This is a complete rewrite of the `helmupdater` in a modular way.

#### Breaking Changes

- CLI options changed:
  - `--rebuild` is renamed to `--build`.
  - `--rehash_only` has been removed in favor of a separate `rehash` command.

#### Added

- Added support of OCI registries (🎉 [#1](https://github.com/nix-community/nixhelm/issues/1)).
- Added registry services for end-to-end testing (see `tests/_infra`).
- Added test coverage.
- New CLI command: `build` to build a nix derivation.
- New CLI command: `rehash` to set a proper hash in the chart metadata file.

#### Changed

- Updated `pyproject.toml` to a modern format (PEP-621).
- Switched from `poetry` to `uv` for dependency management.
- Removed `bogusVersion` usage.
