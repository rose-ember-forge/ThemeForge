# Fabrica

Fabrica is an editorial theme set in a serif typeface and warm paper tones. It has small capitals and a quiet diamond ornament to give it the feel of a well-set book. Design elements are kept to the hairlines, so the slides are always content-first. It suits humanities talks, readings, and any presentation that is mostly text.

```latex
\documentclass[11pt, aspectiratio=169]{beamer}
\usetheme{Fabrica}
```

Version 0.3.0 (December 2026). Works with pdfLaTeX, XeLaTeX, and LuaLaTeX.

## Fonts

Fabrica uses the Libertinus family, in TeX Live:

| Font             | Used for                                  | Package      |
| ---------------- | ----------------------------------------- | ------------ |
| Libertinus Serif | titles, and body text (default)           | `libertinus` |
| Libertinus Sans  | body text with `body=sans`                | `libertinus` |
| Libertinus Mono  | code and `\texttt`                        | `libertinus` |
| Libertinus Math  | maths                                     | `libertinust1math`, `libertinus-fonts` |

A full TeX Live installation has them, and so does Overleaf. If your machine doesn't, install them with:

```sh
tlmgr install libertinus libertinus-fonts libertinus-otf libertinus-type1 libertinus1math
```

pdfLaTeX uses the Type 1 versions (`libertinus-type1`, and `libertinus1math` for maths), XeLaTeX, and LuaLaTeX the OpenType files (`libertinus-fonts`). MikTeX installs them automatically the first time you compile.

If Libertinus is missing, Fabrica still compiles, falling back to LaTeX's default font, and throwing a warning in the log (see [Troubleshooting](#troubleshooting)).

## Options

Options go in square brackets before the theme name:

```latex
\usetheme[variant = walnut, body=sans]{Fabrica}
```

| Option        | Values                     | Default          | What it does                                                                                         |
| ------------- | -------------------------- | ---------------- | ---------------------------------------------------------------------------------------------------- |
| `variant`     | `paper`, `linen`, `walnut` | `paper`          | Colour scheme                                                                                        |
| `accent`      | Hex code without `#`, or a colour name such as `teal` | variant's accent | Replaces the accent colour                                                                           |
| `body`        | `serif`/`sans`             | `serif`          | Typeface for the body text. Titles stay serif regardless.                                            |
| `progressbar` | `true`/`false`             | `false`          | A hairlines progress bar along the bottom of each slide                                              |
| `sectionpage` | `true`/`false`             | `true`           | A divider slide at every `\section`                                                                  |
| `fonts`       | `true`/`false`             | `true`           | Loads Libertinus. Set `false` to use a font of your own choice (see [Your own font](#your-own-font)) |

Fabrica supports all four core options of ThemeForge (`variant`, `accent`, `progressbar`, and `sectionpage`), so a deck written for Meridian or Shebang compiles with the same options. Only change the theme name: `\usetheme{Fabrica}`. Note that the progress bar is off by default in Fabrica. Other themes might have it on by default, so keep that in mind while changing themes.



## Serif or sans body

With the default `body=serif`, everything is set in Libertinus Serif, like a printed page. `body=sans` sets the body text, lists and blocks in Libertinus Sans, which can read better from far away or on a low-resolution projector. Titles, section numbers, list numbers stay serif, so the deck keeps its character.



## Variants

| `variant = ` | Look                                                                                 |
| ------------ | ------------------------------------------------------------------------------------ |
| `paper`      | Warm cream page, with a terracotta accent. Feel of an old book. This is the default. |
| `linen`      | Cool grey-white page, slate-blue accent. Calmer and more neutral.                    |
| `walnut`     | Dark brown page, light cream text, amber accent. For dark rooms.                     |

A variant name unknown to Fabrica gives a warning and falls back to `paper`:

```sh
Package beamerthemeFabrica Warning: Unknown variant 'walnu', using 'paper'.
Choose paper, linen, or walnut.
```

## Choosing an accent

The accent colours: 

- the section name in each frame title

- the institute on the title page

- the diamond in the ornament

- the bullets and list numbers

- the block titles

- the big section numerals

- the dot in the footer

- the block panels.

Given all that, it needs enough contrast. As such, for `paper` and `linen`, choose a dark and saturated accent. For `walnut`, choose a light accent.

Some colours that work wall are:

| For `paper` and `linen` | For `walnut`     |
| ----------------------- | ---------------- |
| `7A2333` oxblood        | `9EC3D9` sky     |
| `4F6228` moss           | `C3B1E1` heather |
| `8A5A12` ochre          |                  |
| `1F4E6B` Prussian blue  |                  |

Usage example:

```latex
\usetheme[variant = linen, accent = 7A2333]{Fabrica}
```

Fabrica doesn't check the colour for you, as yet. Try it first on [Fabrica's theme page](https://rose-ember-forge.github.io/ThemeForge/themes/Fabrica/), where the squares beside the live slide show the contrast as you pick.

The standout slide doesn't use the accent. so any colour is safe there.



## What each part looks like

### Title page

The title page is centred, like the title page of a book. From top to bottom, we have:

- the institute, in small capitals and the accent colour

- the title, large, in regular weight

- the subtitle, in italics

- the ornament: a hairline, a small accent diamond, a hairline

- The author, in small capitals

- the date, in italics

Leaving out the institute or the subtitle makes those lines vanish.

Use `[plain, noframenumbering]` on the title slide to hide the footer and keep it out of the frame count:

```latex
\begin{frame}[plain, noframenumbering]
    \titlepage
\end{frame}
```

### Frame titles

```latex
\section{Components}
    ...
\begin{frame}{Frame title}{Optional subtitle}
```

```
Frame title                                    Components
Optional subtitle
```

The title sits on the left. The current section's name sits on the same line, on the right, in small capitals and the accent colour, like a running head in a book. The subtitle, in italics, goes under the title, and a hairline rule runs across the slide below them. Before the first `\section` there is no running head.



The running head uses the short section name, so give  long ones a short form: `\section[Short]{Long name}`. A long title and a long running head each wrap in their own column, so they never run into each other.



### Sections and the table of contents

Every `\section{. . .}` adds a divider slide, centred: a large italic Roman numeral in the accent, the section name under it, and the ornament. Divider slides have no foter and aren't counted towards the ttal. Turn them off with `sectionpage=false`.



`\tableofcontents` uses the same italic Roman numerals:

```
I.  Typography
II. Components
```

Subsections are indented under their section.


### Lists

| Level | `itemize`           | `enumerate`                |
| ----- | ------------------- | -------------------------- | 
| 1     | short dash, accent  | `1.` italic serif, accent  |
| 2     | small dot, accent   | `a)` italic serif, accent  |
| 3     | open ring, accent   | `i.` italic serif, accent  |

List numbers stay serif even with `body=sans`. Overlays such as `\pause` and `\item<2->` work as usual.


### Blocks

Blocks are softly rounded panels, a shade darker (or lighter) than the page, with no border. The title is set in smallcaps:

```latex
\begin{block}{Definition}     ... \end{block}         % accent title
\begin{alertblock}{Watch out} ... \end{alertblock}    % alert-coloured title
\begin{exampleblock}{Example} ... \end{exampleblock}  % green title
```

A block with an empty title, `\begin{block}{}`, gives a plain panel.


### Standout slides

```latex
\begin{frame}[standout]
    Questions?
\end{frame}
```

Fabrica's standout slide is a page that is colour-flipped: the background takes the ink colour and the text takes the paper colour, in large italix serif. On `paper` and `linen`, this comes out cream on nigh-black, on `walnut`, dark brown on cream. Standout slides are not counted towards the total. They do not feature a footer, either.


### Figures and tables

Captions are numbered and set in small italics, ith the word "Figure" or "Table" in the accent colour.


### Maths

Maths is set in Libertinus Math, the maths companion of Libertinus Serif, so formulae match th etext. With XeLaTeX and LuaLaTeX, Fabrica loads `unicode-math` for this. In that case, maths in a section title needs a plain-text version for the PDF bookmarks:

```latex
\section{\texorpdfstring{$\alpha$}{alpha}-stable laws}
```

For modifying this and other fonts in the theme, set `fonts=false` and load your own. (See [Your Own Font](#your-own-font))


## Further modification 

### Colour names

The theme's colours are named,and follow the variant and accent you chose. 

| Name              | Role |
| ----------------- | ---- |
| `FabricaPaper`    | page background |
| `FabricaPanel`    | block panels |
| `FabricaInk`      | body text and titles |
| `FabricaMuted`    | subtitles, date, footer |
| `FabricaRule`     | hairlines: frame title rule, ornament, progress bar track |
| `FabricaAccent`   | the accent |
| `FabricaAlert`    | `\alert` and `alertblock` |
| `FabricaExample`  | `exampleblock` |

```latex
\begin{tikzpicture}
  \fill[FabricaPanel] (0,0) rectangle (3,1);
  \draw[FabricaRule] (0,0) -- (3,0);
  \node[FabricaAccent, font=\scshape] at (1.5,0.5) {Chapter one};
\end{tikzpicture}
```

### Your Own Font

With `fonts=false`, Fabrica does not load any fonts. Title use whatever serif font is active. The body text also does this, depending on whether `body=sans` is active. Choose a family that has italics and smallcaps, since Fabrica uses both. With pdfLaTeX:
```latex
\usetheme[fonts=false]{Fabrica}
\usepackage[T1]{fontenc}
\usepackage{tgpagella}             % TeX Gyre Pagella
```
 
With XeLaTeX or LuaLaTeX:
 
```latex
\usetheme[fonts=false]{Fabrica}
\usepackage{fontspec}
\setmainfont{TeX Gyre Pagella}
```
 
Add `\setsansfont{...}` as well if you use `body=sans`.


## Troubleshooting
 
| Problem | Fix |
| ------- | --- |
| `Package beamerthemeFabrica Warning: Libertinus not found, using the default font.` | Install the fonts: `tlmgr install libertinus libertinus-fonts libertinus-otf libertinus-type1`. |
| `Package beamerthemeFabrica Warning: Libertinus Math not found, using the default maths font.` | Install it: `tlmgr install libertinust1math` (pdfLaTeX) or `tlmgr install libertinus-fonts` (XeLaTeX, LuaLaTeX). |
| `Warning: Unknown variant '...', using 'paper'.` | Check the spelling. Fabrica provides `paper`, `linen` and `walnut`. |
| `! Illegal parameter number in definition of \reserved@a` | You wrote the accent with a `#`. Write only the six hex digits: `accent=7A2333`. |
| `body=` seems to do nothing | Only `body=sans` changes anything. Any other value keeps the serif body. |
| Accent text is hard to read, especially in block titles | Your accent is too light for `paper`/`linen` (or too dark for `walnut`). See [Choosing an accent](#choosing-an-accent). |
| Footer title ends in "…" | The title is too long for the footer. Use `\title[Short]{Long title}`. |
| The progress bar is empty | Compile a second time. |
| `! Improper alphabetic constant` at a `\section` (XeLaTeX, LuaLaTeX) | The section title has maths in it. Wrap it: `\texorpdfstring{$\alpha$}{alpha}` (see [Maths](#maths)). |
| `Warning: Unknown option '...' ignored` | Check the spelling against [Options](#options). Fabrica ignores options it doesn't know. |
| `! Missing number, treated as zero` after setting `accent` | Use six hex digits or a plain colour name such as `teal`. Mixes like `teal!70!black` don't work as an option; use `\colorlet{FabricaAccent}{teal!70!black}` after `\usetheme` instead. |
| Title page runs off the top or bottom of the slide | Too many authors or institutes. About four authors and two institutes fit at 16:9, fewer at 4:3. |
| Compile times out on Overleaf (free plan: 10 seconds) | Long decks get close to the limit. Compile with pdfLaTeX, which is faster than XeLaTeX. A deck of 70+ slides may still need to be split. |
