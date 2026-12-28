# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.15.13](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.12...openssh-sftp-client-v0.15.13) - 2026-12-28

### Other

- Bump taiki-e/install-action from 2.90.3 to 2.91.8 ([#237](https://github.com/openssh-rust/openssh-sftp-client/pull/237))
- Bump taiki-e/install-action from 2.87.28 to 2.90.3 ([#220](https://github.com/openssh-rust/openssh-sftp-client/pull/220))

## [0.15.12](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.11...openssh-sftp-client-v0.15.12) - 2026-11-04

### Fixed

- `Sftp::close` panics after the connection dies (sessions from `Sftp::from_session`) ([#214](https://github.com/openssh-rust/openssh-sftp-client/pull/214))

## [0.15.11](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.10...openssh-sftp-client-v0.15.11) - 2026-11-02

### Other

- Expose server-provided longname on directory entries ([#209](https://github.com/openssh-rust/openssh-sftp-client/pull/209))
- Bump taiki-e/install-action from 2.87.20 to 2.87.28 ([#207](https://github.com/openssh-rust/openssh-sftp-client/pull/207))

## [0.15.10](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.9...openssh-sftp-client-v0.15.10) - 2026-10-01

### Added

- add `Fs::statvfs` for the `statvfs@openssh.com` extension ([#196](https://github.com/openssh-rust/openssh-sftp-client/pull/196))

### Other

- Bump taiki-e/install-action from 2.86.3 to 2.87.20 ([#198](https://github.com/openssh-rust/openssh-sftp-client/pull/198))

## [0.15.9](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.8...openssh-sftp-client-v0.15.9) - 2026-09-19

### Fixed

- `Sftp::new` hangs on multi-thread runtime when server EOFs before version exchange ([#190](https://github.com/openssh-rust/openssh-sftp-client/pull/190))

## [0.15.8](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.7...openssh-sftp-client-v0.15.8) - 2026-08-24

### Fixed

- a cancelled connect panics --> shutdown read task instead ([#176](https://github.com/openssh-rust/openssh-sftp-client/pull/176))

## [0.15.7](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.6...openssh-sftp-client-v0.15.7) - 2026-04-27

### Other

- Expose raw file type bits from metadata ([#159](https://github.com/openssh-rust/openssh-sftp-client/pull/159))

## [0.15.6](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.5...openssh-sftp-client-v0.15.6) - 2026-04-15

### Other

- Improve `metadata::Permission` bits access ([#157](https://github.com/openssh-rust/openssh-sftp-client/pull/157))

## [0.15.5](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.4...openssh-sftp-client-v0.15.5) - 2026-04-07

### Fixed

- fixed hang with buffered I/O ([#155](https://github.com/openssh-rust/openssh-sftp-client/pull/155))

## [0.15.4](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.3...openssh-sftp-client-v0.15.4) - 2025-11-21

### Other

- Bump actions/checkout from 5 to 6 ([#150](https://github.com/openssh-rust/openssh-sftp-client/pull/150))
- Enable doc_cfg instead of doc_auto_cfg ([#151](https://github.com/openssh-rust/openssh-sftp-client/pull/151))
- Bump actions/checkout from 4 to 5 ([#147](https://github.com/openssh-rust/openssh-sftp-client/pull/147))

## [0.15.3](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.2...openssh-sftp-client-v0.15.3) - 2025-07-14

### Other

- Fix awaitable_responses use of concurrent-arean in 32 bit platform ([#145](https://github.com/openssh-rust/openssh-sftp-client/pull/145))

## [0.15.2](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.1...openssh-sftp-client-v0.15.2) - 2024-11-06

### Other

- updated the following local packages: openssh-sftp-error

## [0.15.1](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.15.0...openssh-sftp-client-v0.15.1) - 2024-09-13

### Other

- Spelling fix for according ([#140](https://github.com/openssh-rust/openssh-sftp-client/pull/140))

## [0.7.0](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-lowlevel-v0.6.0...openssh-sftp-client-lowlevel-v0.7.0) - 2024-08-10

### Other
- updated the following local packages: openssh-sftp-error

## [0.14.6](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.14.5...openssh-sftp-client-v0.14.6) - 2024-07-25

### Other
- Fix panic when flush_interval is set to 0 ([#136](https://github.com/openssh-rust/openssh-sftp-client/pull/136))

## [0.14.5](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.14.4...openssh-sftp-client-v0.14.5) - 2024-07-11

### Other
- Implement `Sftp::from_clonable_session*` ([#131](https://github.com/openssh-rust/openssh-sftp-client/pull/131))

## [0.14.4](https://github.com/openssh-rust/openssh-sftp-client/compare/openssh-sftp-client-v0.14.3...openssh-sftp-client-v0.14.4) - 2024-06-27

### Other
- Run rust.yml on merge_queue ([#128](https://github.com/openssh-rust/openssh-sftp-client/pull/128))
- Impl `Default` for `Permissions` ([#126](https://github.com/openssh-rust/openssh-sftp-client/pull/126))
- Use release-plz in publish.yml ([#125](https://github.com/openssh-rust/openssh-sftp-client/pull/125))
- Support setting time in MetaDataBuilder ([#124](https://github.com/openssh-rust/openssh-sftp-client/pull/124))
The changelog for this crate is kept in the project's Rust documentation in the changelog module.
