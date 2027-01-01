# AOM 2027 Annual Meeting: paper submission checklist

Deadline: **Tuesday, 12 January 2027, 17:00 Eastern Time (UTC-5)**

AOM's FAQ [F] adds that the submission ID must be created by 17:00 ET, and that
you can then edit until 23:59 ET. Finish by 17:00 to be safe.
This is an unofficial summary of rules read on 24 and 31 December 2026. If it
differs from AOM's own pages, follow AOM. Sources:

- [C] 2027 Call for Submissions: https://www.aom.org/wp-content/uploads/2026/11/2027_Call_for_Submissions.pdf
- [G] Submission Guidelines: https://www.aom.org/events/annual-meeting/submitting/submission-guidelines/
- [A] AOM AI Policy: https://www.aom.org/publications/journals/publishing-with-aom/aom-artificial-intelligence-policy/
- [F] Annual Meeting FAQs: https://www.aom.org/events/annual-meeting/annual-meeting-faqs/
- [S] AOM Style Guide: https://www.aom.org/publications/journals/publishing-with-aom/author-and-reviewer-resources/author-resources/author-resources-editorial-style-guides/

AOM says papers that miss the formatting rules are not reviewed.

"Template" shows the result of testing the PDF compiled with the default settings:
**OK** = handled for you. **YOU** = depends on your content.

## A. Formatting rules (required)

| Done | # | Requirement | Source | Template | What you still do |
|---|---|---|---|---|---|
| [ ] | 1 | 40 pages at most, including title page, figures, tables, appendices and references | C p.12, G | YOU | Check the page count of the final PDF |
| [ ] | 2 | US Letter (8.5 x 11 in) or A4 paper | C p.12, G | OK: Letter | For A4, change letterpaper to a4paper in main.tex |
| [ ] | 3 | 1-inch (2.5 cm) margins | C p.12, G | OK | Check that wide tables, equations and URLs do not stick out |
| [ ] | 4 | Times New Roman or Calibri | C p.12, G | OK with XeLaTeX or LuaLaTeX where the font is installed, as on Overleaf | Do not use pdfLaTeX; check the PDF's fonts; see note 1 |
| [ ] | 5 | 12-point type | C p.12, G | OK for text, references, captions, notes and footnotes | Avoid \small and similar in tables; do not scale drawings; see note 2 |
| [ ] | 6 | Double-spaced (references may be single-spaced) | C p.12, G | OK: same line distance as Word | |
| [ ] | 7 | Submission ID in the header, upper right, on the first page | C p.12, p.23, G | OK: position | Replace 00000 in \submissionid with your ID |
| [ ] | 8 | Pages numbered | C p.12, G | OK: every page, from 1 | |
| [ ] | 9 | Title in Title Case, not all capitals; prepositions and conjunctions lowercase | C p.12, p.23, G | YOU | The title prints exactly as you type it |
| [ ] | 10 | No author-identifying information in the file, including acknowledgments | C p.12, p.23, G | OK: no author page; PDF author field empty | Check self-citations, footnotes, links to your data or code; see note 6 on images |
| [ ] | 11 | AI use disclosed on the first page: the model and its purpose | A | OK: place on page 1 | Fill in \aidisclosure; see note 7 |
| [ ] | 12 | One document, in PDF, DOC/DOCX or RTF | C p.12, G | OK: one PDF | Upload the PDF, not the .tex |
| [ ] | 13 | File is virus-free | C p.12, G | YOU | Scan before uploading |
| [ ] | 14 | Figures, tables, appendices and references follow the AOM Style Guide | C p.12, G | See section B | |

## B. AOM Style Guide points

| Done | # | Requirement | Template | What you still do |
|---|---|---|---|---|
| [ ] | 15 | Three heading levels, bold, unnumbered, 1.5 spacing: centered capitals; flush-left title case; indented italic run-in | OK | Type level 2 in title case; do not skip levels; use level 2 and 3 headings in sets of two or more |
| [ ] | 16 | Hypotheses numbered, indented, italic, single-spaced | OK | Write them in the present tense |
| [ ] | 17 | Order: text, references, tables, figures, appendices | OK | See note 5 on several per page |
| [ ] | 18 | "Insert Table 1 about here" markers in the text | OK | Introduce each table and figure in a sentence |
| [ ] | 19 | Tables: two decimal places, a heading on every column, abbreviations defined | YOU | |
| [ ] | 20 | Appendices labeled APPENDIX A, B...; their tables A1, B1... | OK | Give each a descriptive title |
| [ ] | 21 | Footnotes at the bottom of the page, not endnotes | OK | |
| [ ] | 22 | Citations: author-year, alphabetical order, "&" inside parentheses, et al. rules | OK | |
| [ ] | 23 | Reference list alphabetical, unnumbered, AOM format | OK for the types in the Style Guide | Fill in complete fields; type book titles in sentence case; put braces around the first word after a long dash |
| [ ] | 24 | Issue number only if every issue of the journal starts on page 1 | YOU | Otherwise delete the number field in references.bib |

## C. Eligibility

| Done | # | Requirement | Source |
|---|---|---|---|
| [ ] | 25 | Not published or accepted for publication anywhere | C p.6, p.12, G |
| [ ] | 26 | Not presented at an earlier AOM Annual Meeting, unless significantly changed | C p.6, p.12, G |
| [ ] | 27 | If under review elsewhere, it will not appear in print or online before the meeting | C p.6, p.12, G |
| [ ] | 28 | One primary division or interest group (a secondary one is optional) | C p.7, p.12, G |
| [ ] | 29 | No author is on more than three scholarly submissions (papers and symposia) | C p.7-8 |

## D. In the Submission Center

| Done | # | Step | Source |
|---|---|---|---|
| [ ] | 30 | Start the submission early to get your ID, then add it to the paper and recompile | C p.12 |
| [ ] | 31 | Enter all authors in the system (not in the file) | C p.12, G |
| [ ] | 32 | Title and abstract in the system match the PDF | C p.23 |
| [ ] | 33 | Enter the number of authors and pages | G |
| [ ] | 34 | Click "view" and check the converted PDF | C p.12, p.23, G |
| [ ] | 35 | Acknowledge the checklist and FINALIZE; unfinalized papers are not reviewed | C p.23 |

You can un-finalize and edit until the deadline. After it, the title,
abstract, authors and file cannot change.

## Notes

1. **Font.** AOM's Style Guide asks for Times New Roman, "not 'Times'". XeLaTeX
   and LuaLaTeX use the real font if it is installed. pdfLaTeX cannot, so it uses
   TeX Gyre Termes, a Times clone, and the PDF lists that name. Whether AOM's
   automatic check reads font names is not known, so upload a draft early.
2. **12-point type.** AOM lists no exceptions, so this version keeps notes and
   footnotes at 12 point. Superscripts and math subscripts are smaller.
3. **Abstract length.** The 2027 pages give no limit for papers. AOM's 2025
   submission steps said 250 words, so staying under 250 is the safe choice.
4. **Conflicting dates.** Page 10 of the Call prints "12 January 2026", and an
   AOM support article says 5 January 2027. Pages 1-2 of the Call, the FAQ and
   the AOM website all say 12 January 2027.
5. **Several tables or figures per page.** AOM states no rule for or against
   it. Its sample paper puts its table and figure on separate pages, which is
   this template's default. The `sharepages` option at the top of main.tex lets them share.
6. **Images.** Photos and figures exported from other programs can carry your
   name in their file data. Remove it before adding them. The template leaves out
   the author data of PDF figures; it cannot clean image files such as JPEG.
7. **AI use.** The Call and the Submission Guidelines do not mention this, but
   AOM's AI policy covers Annual Meeting papers. It asks you to state, for each
   stage of the research, whether AI was used: conceptualization, research
   design, data preparation and analysis, presentation of results, and writing
   and editing. If it was, name the model and its purpose, and confirm that you
   reviewed, verified and accepted the output. The policy lists no exemption for
   language editing, and does not say whether to state that no AI was used.
   The policy also asks authors to check AI-generated content and citations, list
   the sources used to generate them, check for plagiarism, acknowledge in the
   manuscript that models can show bias, errors and gaps in knowledge, and cite
   AI use in the format of the Chicago Manual of Style.
