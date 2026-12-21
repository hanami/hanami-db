# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Break Versioning](https://www.taoensso.com/break-versioning).

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

[Unreleased]: https://github.com/hanami/hanami-db/compare/v3.1.0...main

## [3.1.0] - 2026-12-21

### Added

- `Hanami::DB::SQLite::Pragmas`: a value class holding a set of SQLite pragmas with sensible defaults, user overrides, and validation against `PRAGMA pragma_list`. Exposes `#connect_sqls`, an array of `PRAGMA` statements suitable for Sequel's per-connection `connect_sqls` option, and `#to_h`, the resolved pragmas. Requires SQLite 3.30+, where `pragma_list` is available by default. (@cllns in #21, @timriley in #28)

    The defaults are `journal_mode = wal`, `synchronous = normal`, `mmap_size = 134217728` (128 MiB), `journal_size_limit = 67108864` (64 MiB) and `cache_size = 2000`. `foreign_keys` is not among the defaults, since Sequel's SQLite adapter already enables it on every connection; it can still be set as an override.

    Pass `overrides:` to add or change pragmas, `clear_defaults: true` to start from no defaults (so only your overrides apply), and `readonly: true` to drop the defaults that write to the database file (`journal_mode`), for use with read-only connections. `Hanami::DB::UnknownPragmaError` is raised when an override names a pragma the linked SQLite doesn't recognise.
- `Hanami::DB::Error`, a base class for all hanami-db errors. (@parndt in #27)
- `Hanami::DB::InvalidURLError`, raised for database URLs that cannot be parsed, such as by `hanami db` commands. Its message includes only the URL's scheme, since the URL may contain credentials. (@parndt in #27)
- `Hanami::DB::UnsupportedSchemeError`, raised when a database URL's scheme is not supported. May be raised when running `hanami db` CLI commands. (@parndt in #29)

### Changed

- Require rom-sql 3.8 or later. This enables plain SQL migrations, which you can generate in Hanami apps with `hanami generate migration --sql`. (@timriley in 279dfbc)

### Fixed

- `Hanami::DB::Testing.database_url` now transforms `jdbc:` database URLs. Previously it returned them unchanged, so with `HANAMI_ENV=test` the test database URL still pointed at the **development** database, and running the test suite truncated or migrated development data. This affected JRuby applications, which are the only ones that must use `jdbc:` URLs. (@afomera in #22)

    The `jdbc:postgresql:`, `jdbc:mysql:` and `jdbc:sqlite:` subprotocols are transformed, in both the double-slash (`jdbc:postgresql://localhost/app_development`, `jdbc:sqlite://db/app.db`) and single-colon (`jdbc:postgresql:app_development`, `jdbc:sqlite:db/app.db`) forms, including SQLite's Windows drive-letter (`jdbc:sqlite:C:/db/app.db`) and `file:` URI filename (`jdbc:sqlite:file:db/app.db?mode=ro`) paths. Other subprotocols — `jdbc:sqlserver:`, `jdbc:h2:`, `jdbc:derby:` and the rest — name their databases in ways this transformation does not understand, and continue to be returned untouched. In-memory SQLite databases (`sqlite::memory:`, `jdbc:sqlite:file::memory:?cache=private`, `jdbc:sqlite:file:app?mode=memory`) are also left alone.
- `Hanami::DB::Testing.database_url` now transforms the single-colon `sqlite:db/development.sqlite3` form on CRuby too, not only behind a `jdbc:` prefix. Previously it was returned unchanged. (@afomera in #22)

[3.1.0]: https://github.com/hanami/hanami-db/compare/v3.0.0...v3.1.0

## [3.1.0.rc1] - 2026-11-27

Pre-release. All changes are included in the 3.1.0 notes above. See the [3.1.0.rc1 CHANGELOG](https://github.com/hanami/hanami-db/blob/v3.1.0.rc1/CHANGELOG.md) for the notes as released.

[3.1.0.rc1]: https://github.com/hanami/hanami-db/compare/v3.0.0...v3.1.0.rc1

## [3.0.0] - 2026-06-30

### Changed

- Require Ruby 3.3 or newer.

[3.0.0]: https://github.com/hanami/hanami-db/compare/v2.3.0...v3.0.0

## [3.0.0.rc1] - 2026-06-16

### Changed

- Require Ruby 3.3 or newer.

[3.0.0.rc1]: https://github.com/hanami/hanami-db/compare/v2.3.0...v3.0.0.rc1

## [2.3.0] - 2025-11-12

### Changed

- Drop support for Ruby 3.1

[2.3.0]: https://github.com/hanami/hanami-db/compare/v2.3.0.beta2...v2.3.0

## [2.3.0.beta2] - 2025-10-17

### Changed

- Drop support for Ruby 3.1

[2.3.0.beta2]: https://github.com/hanami/hanami-db/compare/v2.3.0.beta1...v2.3.0.beta2

## [2.3.0.beta1] - 2025-10-03

[2.3.0.beta1]: https://github.com/hanami/hanami-db/compare/v2.2.1...v2.3.0.beta1

## [2.2.1] - 2025-01-10

### Fixed

- Update for compatibility with latest rom and rom-sql releases. (@flash-gordon in #16)

[2.2.1]: https://github.com/hanami/hanami-db/compare/v2.2.0...v2.2.1

## [2.2.0] - 2024-10-29

[2.2.0]: https://github.com/hanami/hanami-db/compare/v2.2.0.rc1...v2.2.0

## [2.2.0.rc1] - 2024-10-29

### Added

- Add `Hanami::DB::Struct#to_json`. (@krzykamil in #13)

[2.2.0.rc1]: https://github.com/hanami/hanami-db/compare/v2.2.0.beta2...v2.2.0.rc1

## [2.2.0.beta2] - 2024-09-25

[2.2.0.beta2]: https://github.com/hanami/hanami-db/compare/v2.2.0.beta1...v2.2.0.beta2

## [2.2.0.beta1] - 2024-07-16

### Added

- Initial release.

[2.2.0.beta1]: https://github.com/hanami/hanami-db/releases/tag/v2.2.0.beta1
