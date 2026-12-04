# Changelog: Meridian

All notable changes to the Meridian theme are written down here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and Meridian uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-04

### Changed
- Maths is now set in newtxmath, a serif that matches the rest of the
  collection. `\textrm` text uses the matching newtx serif too.
  Only with `fonts=true`; with `fonts=false` your own font setup is kept.
  Needs the TeX Live package `newtx`; without it you get a warning and
  the default maths font.

## [0.1.0] - 2026-10-18

### Added
- First release, with the zenith, horizon (default) and nadir variants.

[Unreleased]: https://github.com/rose-ember-forge/ThemeForge/compare/2026-12-04...HEAD
[0.2.0]: https://github.com/rose-ember-forge/ThemeForge/compare/v0.1...2026-12-04
[0.1.0]: https://github.com/rose-ember-forge/ThemeForge/releases/tag/v0.1
