---
name: pdf2tex
description: Convert a technical or academic PDF into an editable LaTeX source and visually verify it against the original. Use for requests to recreate PDF text, equations, subscripts/superscripts, figures, original equation numbering, cross-references, page numbers, margins, or display-math alignment for pdflatex-compatible output.
---

# PDF2TeX

Create an editable reconstruction, not a PDF image wrapper. Keep prose and equations as LaTeX source; insert only genuine figures as image files.

## Fidelity Rule

Reproduce the source PDF exactly. Do not summarize, paraphrase, translate, correct, simplify, reorder, or silently normalize any source text. Preserve every word, punctuation mark, capitalization choice, and symbol unless the user explicitly requests a change. Reproduce each formula exactly as shown, including its terms, order, delimiters, signs, Greek letters, upper/lower case, and every subscript and superscript. When any content is ambiguous, inspect the PDF image and ask the user rather than guessing.

Never place a PDF page, PDF crop, or screenshot into the LaTeX document as a substitute for reconstruction. Deliver editable LaTeX source for all textual content and formulas. Use image files only for genuine non-text figures that cannot reasonably be represented as LaTeX source.

## Workflow

1. Inspect the source PDF visually before transcribing. Extracted PDF text is only a search aid; do not trust it for subscripts, superscripts, Greek letters, signs, or layout.
2. Create a UTF-8 `.tex` file with an English filename. Use the requested LaTeX engine; otherwise prefer a portable setup with `ctexart`, `amsmath`, `amssymb`, `bm`, `graphicx`, and `geometry` for Chinese technical notes.
3. Recreate headings, prose, equations, and figures page by page. Render source-PDF pages at high resolution whenever an equation is dense or ambiguous.
4. Preserve the original equation-number policy exactly:
   - Use numbered display math only where the PDF has a number.
   - Use `equation*` or `gather*` for unnumbered displays.
   - For a multi-line original formula with one number, suppress numbering on continuation rows with `\notag` and place one manual tag on the numbered row.
   - Use `\eqtag{n}` for every original number. Define it once as `\newcommand{\eqtag}[1]{\tag{#1}\label{eq:#1}}`.
5. Replace literal in-text equation references such as `式（30）` with `式~\ref{eq:30}`. Compile twice after label changes.
6. Center each display formula. Do not use `align` merely to line up equals signs across independent equations. Use `equation`, `gather`, or `gathered`; keep a short formula on one centered line. Split only when visual review shows that it cannot fit.
7. Match the source PDF's margins and page-number style. Use `geometry` with explicit dimensions after comparing rendered pages; page count may differ after reflow.
8. Compile and render the affected output pages after every meaningful change. Check for clipping, overflow, extra automatic equation numbers, wrong tags, unresolved references, and mis-centering.

## Formula Audit

Audit every numbered formula in original-number order.

- Compare each symbol, index position, derivative index, accent, prime, bar, vector boldface, sign, and delimiter against the PDF image.
- Treat `i`, `f`, `0`, coordinate labels, and propagation indices as significant superscripts/subscripts; never normalize them from OCR guesses.
- Preserve upper/lower case and index placement literally; do not convert between covariant/contravariant-looking notation, equivalent expressions, or alternative symbol spellings without an explicit user instruction.
- Check that every original number occurs once and only once in the source. Remove duplicate or auto-generated numbers.
- For formulas with unnumbered intermediate derivation lines, retain the lines if they are in the PDF, but attach no extra number.
- Check formulas that were compacted during an earlier pass: restore omitted equivalent forms, eigenvectors, boundary conditions, and definitions when they appear in the original.

## Validation Commands

Use `pdflatex` (or the requested engine) twice. Search the log for `Overfull`, `Underfull`, `Undefined references`, and errors. Render with Poppler's `pdftoppm` and inspect the changed pages.

Before delivery, confirm:

- The `.tex` contains editable text and math.
- Display math is centered; matrices may retain internal column separators.
- No unnumbered PDF formula has a generated LaTeX number.
- Each equation reference uses `\ref{}` and resolves.
- The rendered PDF has no clipped equations or accidental line breaks.
