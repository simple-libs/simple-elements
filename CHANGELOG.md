# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.1.0] - 2026-03-28

### Added
- `UNSET` sentinel and `UnsetType` — shared primitive for distinguishing an unset
  value from an intentionally passed `None` across the simple-libs ecosystem.
- Full test coverage for singleton behaviour, repr, bool, and type checking.