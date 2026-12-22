# Changelog: ThemeForge

Changes to the ThemeForge repository and website, one entry per release.
Each theme keeps its own changelog in `themes/<Theme>/CHANGELOG.md`,
with its own version number. Releases are named by date.

## [2026-12-22]

### Themes in this release
- [Meridian 0.3.0](themes/Meridian/CHANGELOG.md): colour names for `accent`,
  footer and list fixes, faster compiles.
- [Fabrica 0.3.0](themes/Fabrica/CHANGELOG.md): frame titles no longer
  collide with section names, list fixes, faster compiles.
- [Shebang 0.2.0](themes/Shebang/CHANGELOG.md): fixes for line breaks in
  authors and for maths under XeLaTeX, shorter paths, faster compiles.

### Changed
- READMEs: new troubleshooting rows (unknown options, accent names, long
  author lists, Overleaf's 10-second free compile limit).

## [2026-12-04]

### Themes in this release
- [Meridian 0.2.0](themes/Meridian/CHANGELOG.md): serif maths.
- [Fabrica 0.2.0](themes/Fabrica/CHANGELOG.md): serif maths and bug fixes
  for XeLaTeX/LuaLaTeX, `progressbar=true` and standout frames.
- [Shebang 0.1.0](themes/Shebang/CHANGELOG.md): new theme, first release.

### Added
- Shebang theme page.
- READMEs for Shebang, Meridian and Fabrica, linked from their theme pages.
- "Open in Overleaf" button on every theme page; each release zip now
  includes a ready-to-compile `main.tex`.
- Version line on every theme page.
- Bug report and idea forms for GitHub issues.
- Animated page behind the "In the Forge" card.
- Sitemap, canonical links and better link previews, so the site shows up
  properly in search results and when shared.
- A changelog for each theme.

### Changed
- Theme pages use accent colours that follow the chosen variant.
- The live slide has a border, so it no longer blends into the slide tray.
- Clearer page titles on theme pages; softer page background and card shadows.

### Fixed
- Dark version of the "In the Forge" slide.
- A typo on the 404 page.

## [2026-11-14]

First release, tagged `v0.1`.

### Added
- Meridian 0.1.0 and Fabrica 0.1.0 as downloadable zips.
- The website on GitHub Pages: a theme page for each theme with
  screenshots, a live slide with an accent picker and contrast grades,
  light and dark mode, self-hosted fonts, the ThemeForge logo, a custom
  404 page and the "In the Forge" card.
- `package.bat`, which builds the release zips.

## Before the first release

- 2026-11-08: Atelier renamed to Fabrica. Variant names stay the same.
- 2026-11-04: Meridian variants renamed: light to zenith, paper to
  horizon, dark to nadir.
- 2026-10-22: First push to GitHub, with Meridian, Atelier and OldMoney.

[2026-12-22]: https://github.com/rose-ember-forge/ThemeForge/compare/2026-12-04...2026-12-22
[2026-12-04]: https://github.com/rose-ember-forge/ThemeForge/compare/v0.1...2026-12-04
[2026-11-14]: https://github.com/rose-ember-forge/ThemeForge/releases/tag/v0.1
