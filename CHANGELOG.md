# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

No items.

## [0.7.0] - 2026-12-26

### Added

- `repair_start` methods on some items.
- `repair_end` methods on some items.

### Changed

- Update dependencies.
- Polish documentation.

## [0.6.0] - 2026-12-07

### Changed

- Polish documentation.
- Expand blanket of `RichRangeBounds`.

## [0.5.0] - 2026-08-30

### Changed

- Improve performance.

### Fixed

- Range intersection rule ([#3][issue3]).

## [0.4.0] - 2026-08-27

### Changed

- Rules for unordered values ([#2][issue2]).

## [0.3.1] - 2026-08-21

### Changed

- Improve performance.
- `inline` attribute on some items.

## [0.3.0] - 2026-06-19

### Changed

- Polish documentation.
- Bring in "default broken empty" idea ([#1][issue1]).

## [0.2.1] - 2026-06-02

- Polish documentation.

## [0.2.0] - 2026-06-02

### Added

- `Pair` type alias.
- `checked_shift` methods on some items.
- `cut_adv` methods on some items.
- `shift` methods on some items.

### Changed

- Polish documentation.
- `CutMode` variants.
- `CutMode::for_start` public level.
- `CutMode::for_end` public level.
- `cut` methods on some items.
- `diff` methods on some items.
- `diff_adv` methods on some items.
- `inline` attribute on some items.
- `must_use` attribute on some items.

## [0.1.0] - 2026-04-18

### Added

- First relsease.

[Unreleased]: https://github.com/nossie531/rich_range/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/nossie531/rich_range/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/nossie531/rich_range/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/nossie531/rich_range/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/nossie531/rich_range/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/nossie531/rich_range/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/nossie531/rich_range/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/nossie531/rich_range/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/nossie531/rich_range/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/nossie531/rich_range/releases/tag/v0.1.0
[issue1]: https://github.com/nossie531/rich_range/issues/1
[issue2]: https://github.com/nossie531/rich_range/issues/2
[issue3]: https://github.com/nossie531/rich_range/issues/3
