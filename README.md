# PDF2TeX

`pdf2tex` is a Codex skill for reconstructing technical and academic PDFs as editable, `pdflatex`-compatible LaTeX sources. It focuses on text, equations, numbering, cross-references, and page layout rather than embedding PDF pages as images.

## What it checks

- Editable prose, mathematics, and genuine figures
- Original equation numbers and unnumbered displays
- Subscripts, superscripts, signs, Greek letters, and delimiters
- `\\ref{}`-based in-text equation references
- Centered display equations without forced equals-sign alignment
- Margins, page numbers, clipping, and accidental line breaks

## Installation

Place the `pdf2tex` directory in your Codex skills directory:

```text
~/.codex/skills/pdf2tex/
```

Restart or refresh Codex so it discovers the skill.

## Example prompt

```text
Use $pdf2tex to convert this PDF into an editable LaTeX source. Preserve the original equation numbering and verify the rendered result page by page.
```

## Core workflow

1. Visually inspect the PDF and transcribe it page by page.
2. Use editable LaTeX for prose and mathematics; keep figures as images only when they are genuine figures.
3. Assign original equation tags with `\\eqtag{n}` and reference them with `\\ref{eq:n}`.
4. Keep short display formulas on one centered line; split only when review shows they do not fit.
5. Compile with `pdflatex` twice, render the output PDF, and compare it with the source.

See [SKILL.md](SKILL.md) for the full reusable workflow.
