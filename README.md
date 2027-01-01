# LaTeX template for AOM 2027 Annual Meeting papers

An **unofficial** LaTeX template for paper submissions to the 87th Annual Meeting
of the Academy of Management (AOM 2027, Vienna). It is set up for blind review:
the first page carries the submission ID, title, abstract and keywords, and no
author details.

It adapts [Gorkem Aksaray's AOM-LaTeX-template](https://github.com/gaksaray/AOM-LaTeX-template),
which targets AOM journals and opens with an author page.

> This project is not affiliated with or endorsed by the Academy of Management.
> Check the [current guidelines](https://www.aom.org/events/annual-meeting/submitting/submission-guidelines/)
> before you submit. Papers that miss AOM's formatting rules are not reviewed.

**Deadline:** Tuesday, 12 January 2027, 17:00 Eastern Time (UTC-5). See
[CHECKLIST.md](CHECKLIST.md) for the details.

## Quick start

**Overleaf**

1. On GitHub, choose **Code > Download ZIP**.
2. In Overleaf, choose **New Project > Upload Project** and select the ZIP.
3. In the project's settings, set the compiler to **XeLaTeX** or **LuaLaTeX**, not
   pdfLaTeX (see [Compiler and font](#compiler-and-font)).
4. Open `main.tex` and click **Recompile**.

**On your computer** (TeX Live or MiKTeX)

```sh
latexmk -xelatex main.tex
```

Or use `-lualatex` in place of `-xelatex`.

For A4 paper, change `letterpaper` to `a4paper` in the first line of code.

Then, in `main.tex`:

1. Set the title, submission ID, keywords, abstract and AI disclosure at the top.
2. Replace the text with your paper, and put your sources in `references.bib`.
3. Go through [CHECKLIST.md](CHECKLIST.md) before you submit.

The sample text is itself a guide: it explains headings, hypotheses, citations,
tables, figures and appendices, and shows each one. [example.pdf](example.pdf)
is the result, compiled on Overleaf with Times New Roman.

Upload the **PDF** to AOM, not the source files, which can hold author details.

## Compiler and font

**Use XeLaTeX or LuaLaTeX to get Times New Roman.** AOM's Style Guide asks for
that font and does not accept "Times". pdfLaTeX only gives a similar font.

| Compiler | Font in the PDF | Notes |
|---|---|---|
| XeLaTeX | Times New Roman | Faster; good while writing |
| LuaLaTeX | Times New Roman | Slower; semicolons copy correctly from the PDF, so good for the final version |
| pdfLaTeX | TeX Gyre Termes, a Times clone | Not recommended for submission |

Times New Roman must be installed. It is on Overleaf, and usually on Windows and
macOS. If it is missing, the template uses TeX Gyre Termes and shows a warning.
To be sure, check the list of fonts in the PDF's properties.

## Options

Set them at the top of `main.tex`, for example `\usepackage[conference,sharepages]{aom2027}`.

| Option | Default | What it does |
|---|---|---|
| `conference` | On | No author page, for blind review |
| `journal` | Off | Full title page with authors and acknowledgments |
| `sharepages` | Off | Lets several tables or figures share a page at the end of the paper |

The `conference` option removes only the author page. Check your own text for
anything that identifies you, such as self-citations, footnotes, and links to
your data, code or GitHub account.

## Files

| File | Purpose |
|---|---|
| `main.tex` | Your paper; starts as a sample paper that explains the template |
| `references.bib` | Sample references; replace them with yours |
| `figures/` | Your figures; holds a sample research model (`model.tikz`) and a sample plot (`interaction.tikz`) with its data (`interaction.csv`) |
| `aom2027.sty` | Layout and commands; no need to edit |
| `aomlike.bst` | AOM reference style; no need to edit |
| `CHECKLIST.md` | The 2027 rules, one by one, with sources |
| `example.pdf` | The compiled sample paper |
| `LICENSE` | GPL-3.0 |

## Formatting

- US Letter or A4, 1-inch margins, 12-point Times New Roman
- Double spacing that matches Word's
- Submission ID at the top right of page 1, and every page numbered
- AI use disclosure on page 1, as AOM's AI policy requires
- AOM's three heading levels, and numbered, indented hypotheses
- Tables, then figures, moved after the references, with "Insert Table 1 about here" markers
- Appendices last, with their own numbering (Table A1, Figure B1)

## Writing references

- **Book titles** print as typed. Capitalize only the first word and the first word after a colon.
- **Article titles** are lowercased automatically. Protect names with braces: `{US} firms`.
  The first word after a colon keeps its capital; after a long dash, protect it: `---{A} subtitle`.
- **Issue numbers:** fill in `number` only if every issue of the journal starts at page 1.
- **Web pages:** use `@misc` with `url`, and put the access date in `note`.
- **Articles without an author:** use `@article` without `author`, and put the date in `month`, such as `month = {October 19}`.

## Tables and figures

- Put the label inside the title: `{Research Model\label{fig:model}}`.
- Keep `\end{tptable}`, `\end{addfigure}` and `\end{drawfigure}` on a line of their own.
- Use `\sym{*}` for significance stars, and `\starlegend` below a table note for a full legend.
- Leave the last argument of `addfigure` or `drawfigure` empty if the figure needs no note.
- Use `addfigure` for image files and `drawfigure` for figures drawn in LaTeX. For a landscape page, use `addlfigure` or `drawlfigure`.
- `main.tex` loads TikZ for diagrams and pgfplots for data plots. Delete those lines if you do not need them.
- To plot your own results, save them as a CSV file in `figures/` and adapt `interaction.tikz`.
- Change the measurements of a drawing rather than scaling it, so the labels stay at 12 point.
- Remove personal data from images before adding them.

## Equations

`amsmath` is already loaded, so `align`, `\text` and `\eqref` work. To give it an
option, put it in the first line of code, such as `\documentclass[12pt,letterpaper,fleqn]{article}`,
rather than loading the package again.

## Changes from the original

Based on the version of 25 October 2026.

Structure and content

- Setup moved from the main file into `aom2027.sty`, with options and short
  commands such as `\papertitle` and `\references`
- New sample paper, references, table and figures
- `drawfigure` and `drawlfigure` for figures drawn with TikZ or pgfplots

Layout (`aom2027.sty`)

- Real Times New Roman with XeLaTeX or LuaLaTeX
- Conference first page without author details; author data never reaches the PDF
- AI use disclosure on page 1 of the conference version
- Journal version without page numbers or submission ID, as the Style Guide asks
- Footnotes at the foot of the page, also on short pages
- Headings with 1.5 spacing, printed as typed
- Web addresses in the text font
- Missing details give a warning, not an error
- 12-point figure notes and footnotes in the conference version
- Line spacing that matches Word's double spacing
- Punctuation kept inside the margins
- Long table titles centered
- "Insert Table 1 about here" markers with dashed lines, as in AOM's sample paper
- Citations in one pair of parentheses sorted alphabetically
- Same-year citations printed as (Lee, 2000a, 2000b), not (Lee, 2000a,b)
- Title printed as typed, without automatic title case
- Author data of included PDF figures left out
- Overleaf's false code-check warnings switched off for the setup code

`aomlike.bst`

- `@misc` entries print the `url` field
- Articles without an author start with the name of the periodical, in italics in the text
- Proceedings print "Address: Publisher"

## Known limits

- Whether AOM's automatic check reads font names is not known. Compile with
  XeLaTeX or LuaLaTeX to get Times New Roman, and upload a draft early.
- Covers papers only, not symposium, PDW or caucus proposals.

## Credits and license

- Original template and `aomlike.bst`: [Gorkem Aksaray](https://github.com/gaksaray)
- AOM 2027 version: [Yihong Liu](https://github.com/liu-yihong)

Released under the [GNU General Public License v3.0](LICENSE), like the original.
