# Changelog

All notable changes to Pure.Linq.Conditions are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [0.1.0-preview.1.0.0] — 2026-12-21

### Changed

- **Breaking:** Updated the `Pure.Primitives.Bool.Operations` dependency from
  0.6.0 to 1.0.0, whose types throw `NotSupportedException` from `Equals`.
  Compare `BoolValue` instead, and use `x is null`. The conditions in this
  package are unaffected.

## [0.1.0-preview.0.4.0] — 2026-11-11

- Added `net11.0` as an additional target framework.
- Updated `Pure.Primitives.Bool.Operations` to `0.6.0`.
- Maintenance release: CI and tooling updates.

## [0.1.0-preview.0.3.0] — 2026-09-18

- Added `net7.0`, `net8.0`, and `net10.0` as additional target frameworks alongside `net9.0`.
- Bumped `Pure.Primitives.Bool.Operations` from `0.5.0` to `0.5.1`.
- Added `README.md` describing the package's types and design principles.
- Maintenance release: CI, devcontainer, and tooling updates.

## [0.1.0-preview.0.2.0] — 2026-05-06

- Maintenance release: dependency and build updates.

## [0.1.0-preview.0.1.0] — 2025-11-03

### Added

- **`EmptyCondition<T>`** — `IBool` condition that is `true` when an
  `IEnumerable<T>` sequence contains no elements.
- **`NotEmptyCondition<T>`** — `IBool` condition that is `true` when an
  `IEnumerable<T>` sequence contains at least one element.
- **`EqualCondition<T>`** — `IBool` condition that is `true` when two or
  more `IEnumerable<T>` sequences contain identical elements in the same
  order, using a supplied `Func<T, T, IBool>` equality comparer.
- **`NotEqualCondition<T>`** — `IBool` condition that is `true` when the
  compared `IEnumerable<T>` sequences differ in length or element values.
