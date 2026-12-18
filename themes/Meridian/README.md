# Meridian

Meridian is a clean, light theme with generous whitespace and a single accent colour. Titles are set in a bold sans-serif, each frame title carries its section name above it, and a slim progressbar runs along the bottom of every slide. It suits lectures and research talks: anything where the content should do the talking.

```latex
\documentclass[11pt, aspectiratio=169]{beamer}
\usetheme{Meridian}
```

Version 0.2.0 (December 2026), Works with pdfLaTeX, XeLaTeX, and LuaLaTeX.

## Fonts

Meridian uses fonts available in TeX Live:

| Font        | Used for             | Package |
| ----------- | -------------------- | ------- |
| Fira Sans   | all text             | `fira`  |
| Fira Mono   | code and `\texttt`   | `fira`  |
| `newtxmath` | maths (a serif face) | `newtx` |

A full TeX Live installation has these included, and so does Overleaf. If your machine doesn't have them, install them with:

```sh
tlmgr install fira newtx
```

MiKTeX installs them the first time you compile.

If a font is missing, Meridian still compiles using LaTeX's default fonts as fallback, and throws a warning in the log (see [Troubleshooting](#troubleshooting)).

Maths is set in a serif face, so formulae stay easy to read next to the sans text.

## Options

Options go in square brackets before the theme name:

```latex
\usetheme[variant=nadir, progressbar=false]{Meridian}
```

| Option        | Values                       | Default          | What it does                                                                                                |
| ------------- | ---------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------- |
| `variant`     | `zenith`, `horizon`, `nadir` | `horizon`        | Colour scheme                                                                                               |
| `accent`      | Hex code without the `#`, or a colour name such as `teal` | variant's accent | Replaces only the accent colour                                                                             |
| `progressbar` | `true`/`false`               | `true`           | The slim bar along the bottom of each slide. The frame count stays.                                         |
| `sectionpage` | `true`/`false`               | `true`           | A divider slide at every `\section`                                                                         |
| `fonts`       | `true`/`false`               | `true`           | Loads Fira Sans and Fira Mono. Set `false` to use a font of your own (see [Your own font](#your-own-font)). |

Meridian supports all four core options of ThemeForge (`variant`, `accent`, `progressbar`, and `sectionpage`), so a deck written for Fabrica or Shebang compiles with the same options.

## Variants

| `variant=` | Look                                                                                                      |
| ---------- | --------------------------------------------------------------------------------------------------------- |
| `zenith`   | White page, ink-blue text, indigo accent. The brightest of the three, good for rooms with a lot of light. |
| `horizon`  | Warm off-white page, deep blue accent. Softer on the eyes than pure white. This is the default.           |
| `nadir`    | Charcoal page, light text, periwinkle accent. For dark rooms and screens.                                 |

A variant name unknown to Meridian gives a warning and falls back to
`horizon`:

```
Package beamerthemeMeridian Warning: Unknown variant `nadri',
using `horizon'. Choose zenith, horizon, or nadir.
```

## Choosing an accent

The accent colours:

- the bar on the title page

- the section name above each frame title

- the short rule under the frame title

- the bullets

- the list umbers

- the progress bar, should you have it on

- the block titles

- the section numbers

- the whole standout slide.

Given all that, the accent needs sufficient contrast. On `zenith` and `horizon`, choose a dark and saturated accent. On `nadir`, choose a light and bright accent.

Some accent colours that work well:

| For `zenith` and `horizon` | For `nadir`   |
| -------------------------- | ------------- |
| `0F766E` teal              | `5EC4B6` mint |
| `6B3FA0` plum              | `F2B35E` gold |
| `A34A00` amber             |               |
| `334155` slate             |               |

```latex
\usetheme[variant=zenith, accent=0F766E]{Meridian}
```

Meridian doesn't check the colour contrast for you. Try it first on [Meridian's theme page](https://rose-ember-forge.github.io/ThemeForge/themes/Meridian/), where the squares beside the live slide show the contrast as you pick.

## What each part looks like

### Title page

The title page is left-aligned, with a thin accent bar down the left edge of the slide. From top to bottom:

- the title, large and bold

- the subtitle, in the muted colour

- a short accent rule

- the author, in bold

- the institute and the date, in the muted colour

Leave out the subtitle or the institute and its line disappears with it.

Use `[plain, noframenumbering]` on the title slide to hide the footer and keep the frame out of the total.

```latex
\begin{frame}[plain, noframenumbering]
    \titlepage
\end{frame}
```

### Frame titles

A small line above the title is set in the current section's name, as you wrote it. Before the first `\section` there is no section name, and the title moves up. Give long section names a short form, `\section[Short]{Long name}`, since the frame title uses the short one.

### Footer and progress bar

The footer shows the short title no the left and the frame count on the right. Under it, a 2.5 pt progress bar runs the full width of the slide, filling with the accent as the talk goes on. A title too long for the footer is cut short with "…", so give a long title a short form:

```latex
\title[New Beamer]{Modern Slides with Beamer}
```

With `progressbar=false`, only the text line remains. Load the package `appendixnumberbeamer` so backup slides after `\appendix` don't count towards the total.

### Sections and the table of contents

Every `\section{...}` adds a divider slide: a large two-digit section number in the accent (`01`, `02`, ...) with the section name under it. Divider slides keep the progress bar but have no footer text, and aren't counted towards the total. Turn them off with the option`sectionpage=false`.

`\tableofcontents` lists the sections with the same two-digit` numbers in the accent. Subsections are indented under their sections.

### Lists

| Level | `itemize`                 | `enumerate`        |
| ----- | ------------------------- | ------------------ |
| 1     | filled dot, accent colour | 1. bold, in accent |
| 2     | open ring, accent colour  | a) in accent       |
| 3     | small square, muted       | i. in accent       |

Items are spaced a little further apart than in standard beamer, so a list of short points reads easily from the back of a room. Overlays such as `\pause` and `\item<2->` work as usual.

### Blocks

Blocks are lightly tinted panels with a coloured bar down the left side. The title, in bold, takes the same colour as the bar. A block with an empty ttle, `\begin{block}{}`, gives a plain tinted panel with the bar.

### Standout slides

A slide filled with the accent colour, for one big message:

```latex
\begin{frame}[standout]
    Questions?
\end{frame}
```

The text is centred, large, and bold. Standout slides have no footer and aren't counted towards the total.

### Figures and tables

Captions are numbered, with the word "Figure" or "Table" in the accent.

## Further customisation

### Colour names

The theme's colours are named, and follow the variant and accent you chose.

| Name               | Role                                   |
| ------------------ | -------------------------------------- |
| `MeridianPaper`    | page background                        |
| `MeridianInk`      | body text and titles                   |
| `MeridianMuted`    | subtitles, footer, third-level bullets |
| `MeridianTrack`    | the empty part of the progress bar     |
| `MeridianAccent`   | the accent                             |
| `MeridianAlert`    | `\alert` and `alertblock`              |
| `MeridianExample`  | `exampleblock`                         |
| `MeridianOnAccent` | text on the standout slide             |

### Your own font

With `fonts=false`, Meridian does not load any fonts, and the slides use whatever sans-serif is active. Load your own fonts after the theme. With pdfLaTeX:

```latex
\usetheme[fonts=false]{Meridian}
\usepackage[T1]{fontenc}
\usepackage{tgheros}              % TeX Gyre Heros
```

 
With XeLaTeX or LuaLaTeX: 

```latex
\usetheme[fonts=false]{Meridian}
\usepackage{fontspec}
\setsansfont{TeX Gyre Heros}
```

 
Beamer sets slide text in the sans-serif family, so `\setsansfont` is the one that matters.
 

## Troubleshooting

| Problem                                                                                           | Fix                                                                                                                                             |
| ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `Package beamerthemeMeridian Warning: Fira Sans not found, using default fonts.` (or `Fira Mono`) | Install the font: `tlmgr install fira`.                                                                                                         |
| `Package beamerthemeMeridian Warning: newtxmath not found, using the default maths font.`         | Install it: `tlmgr install newtx`.                                                                                                              |
| `Warning: Unknown variant '...', using 'horizon'.`                                                | Check the spelling. Meridian provides `zenith`, `horizon` and `nadir`. The old names `light`, `paper` and `dark` were renamed in November 2026. |
| The standout slide text is hard to read                                                           | Your accent is too light for `zenith`/`horizon` (or too dark for `nadir`). See [Choosing an accent](#choosing-an-accent).                       |
| `! Illegal parameter number in definition of \reserved@a`                                         | You wrote the accent with a `#`. Write only the six hex digits: `accent=0F766E`.                                                                |
| Footer title ends in "…"                                                                          | The title is too long for the footer. Use `\title[Short]{Long title}`.                                                                          |
| Frame count shows `1` or the progress bar is empty                                                | Compile a second time.                                                                                                                          |
| `Warning: Unknown option '...' ignored`                                                          | Check the spelling against [Options](#options). Meridian ignores options it doesn't know. |
| `! Missing number, treated as zero` after setting `accent`                                        | Use six hex digits or a plain colour name such as `teal`. Mixes like `teal!70!black` don't work as an option; use `\colorlet{MeridianAccent}{teal!70!black}` after `\usetheme` instead. |
| Title page runs off the top or bottom of the slide                                                | Too many authors or institutes. About four authors and two institutes fit at 16:9, fewer at 4:3. |
| Compile times out on Overleaf (free plan: 10 seconds) | Long decks get close to the limit. Compile with pdfLaTeX, which is faster than XeLaTeX. A deck of 70+ slides may still need to be split. |
