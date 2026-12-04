# Changelog: Fabrica

All notable changes to the Fabrica theme are written down here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and Fabrica uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-11-28

### Changed
- Maths is now set in Libertinus Math, so formulas match the serif text.
  Only with `fonts=true`; with `fonts=false` your own maths setup is kept.

### Fixed
- XeLaTeX and LuaLaTeX no longer stop with a font error. The bold
  serif and sans fonts are now found (LibertinusSans has no Semibold,
  so bold sans uses Bold).
- `progressbar=true` no longer stops with an undefined control sequence.
- Alerted text on a standout frame no longer stops with an
  "Undefined color" error.

## [0.1.0] - 2026-10-19

### Added
- First release, with the paper, linen and walnut variants.

[Unreleased]: https://github.com/rose-ember-forge/ThemeForge/compare/2026-11-28...HEAD
[0.2.0]: https://github.com/rose-ember-forge/ThemeForge/compare/v0.1...2026-11-28
[0.1.0]: https://github.com/rose-ember-forge/ThemeForge/releases/tag/v0.1
