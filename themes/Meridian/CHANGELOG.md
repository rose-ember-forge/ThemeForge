# Changelog: Meridian

All notable changes to the Meridian theme are written down here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and Meridian uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

Nothing here at the moment

## [0.3.0] - 2026-12-22
### Added
- `accent` also takes a colour name such as `teal`, besides a hex code.
- A warning for options Meridian doesn't know, such as a misspelt `progresbar`. They used to be ignored without a word.

### Changed
- Nested numbered lists read `1.`, `a)`, `i.` instead of repeating `1`.
- A title too long for the footer is cut short with "…" instead of pushing the frame number onto a second line.
- Faster compiles: bullets are drawn once and reused, and the progress bar uses plain rules instead of TikZ. A 78-slide deck compiles about 15% faster, which helps on Overleaf's free plan.

### Fixed
- Without a `\title`, the title page no longer shows a lone accent rule.

## [0.2.0] - 2026-12-04

### Changed
- Maths is now set in newtxmath, a serif that matches the rest of the collection. `\textrm` text uses the matching newtx serif too. Only with `fonts=true`; with `fonts=false` your own font setup is kept. Needs the TeX Live package `newtx`; without it you get a warning and the default maths font.

## [0.1.0] - 2026-10-18

### Added
- First release, with the zenith, horizon (default) and nadir variants.

[Unreleased]: https://github.com/rose-ember-forge/ThemeForge/compare/2026-12-22...HEAD
[0.3.0]: https://github.com/rose-ember-forge/ThemeForge/compare/2026-12-04...2026-12-22
[0.2.0]: https://github.com/rose-ember-forge/ThemeForge/compare/v0.1...2026-12-04
[0.1.0]: https://github.com/rose-ember-forge/ThemeForge/releases/tag/v0.1
