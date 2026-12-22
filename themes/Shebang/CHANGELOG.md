# Changelog: Shebang

All notable changes to the Shebang theme are written down here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and Shebang uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

Nothing here at the moment

## [0.2.0] - 2026-12-22

### Added
- `accent` also takes a colour name such as `teal`, besides a hex code.
- A warning for options Shebang doesn't know, such as a misspelt `progresbar`. They used to be ignored without a word.

### Changed
- Long section names are shortened in the `~/01-...` path the way a shell would: whole words up to about 32 characters, then `-...`.
- Author, title and section in the status bar are cut short with "…" when they don't fit, instead of running under the progress bar.
- Faster compiles: the status bar is built without TikZ (it looks the same). A 78-slide deck compiles about 15% faster.

### Fixed
- A line break (`\\`) in `\author` or `\institute`, or `\and` in `\institute`, no longer stops the compile.
- With XeLaTeX and LuaLaTeX, maths letters are italic newtxmath again instead of upright Latin Modern.
- Without an `\author`, the status bar no longer shows an empty name box.

## [0.1.0] - 2026-12-04

### Added
- First release: a monospace theme inspired by terminal sessions, with the env (default), light and dark variants.
- Options: `variant`, `accent`, `progressbar` (a terminal-style` [####......]` bar in the footer), `sectionpage` and `fonts` (IBM Plex Mono for text, newtxmath for maths).

[Unreleased]: https://github.com/rose-ember-forge/ThemeForge/compare/2026-12-04...HEAD
[0.2.0]: https://github.com/rose-ember-forge/ThemeForge/releases/tag/2026-12-04...2026-12-22
[0.1.0]: https://github.com/rose-ember-forge/ThemeForge/releases/tag/2026-12-04
