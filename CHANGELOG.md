# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add support for the new Redmi Watch 5 Lite.

### Fixed

- Corrected an issue with the binary validation process that could lead to unexpected behavior on certain watch models.

## [1.0.0] - 2026-12-10

### Added

- Initial release of Redmi Watch Face Studio.
- Support for transferring watch faces to Redmi Watch 5 Lite.
- Research into the native macOS-to-Redmi Watch 5 Lite transfer protocol.
- Binary research and validation tools.

### Changed

- Updated the Bluetooth protocol implementation to align with Xiaomi SPP V2 specifications.

### Fixed

- Resolved a critical bug in the authentication handshake that prevented pairing with some devices.
- Fixed an issue with the BIN builder that caused corrupted watch face files.

### Removed

- Removed experimental support for older Redmi Watch models that are no longer actively maintained.

### Security

- Implemented stronger encryption for the data transfer channel using AES-CTR.
- Added security checks for artifact hashing and preflight validation.
