# Conference Paper

**Status: under double-blind review**

> Author names, venue name, and institutional affiliations are redacted here
> until the paper is accepted and the repository is made public.

## Contents

| File / folder | Description |
|---|---|
| `conference_paper.tex` | Main LaTeX source (move your .tex here) |
| `figures/` | All figures referenced by the paper |

## Instructions

This folder is **frozen** — it represents the submitted version of the paper.
Do not modify it to reflect ongoing experiments; use `../future_work/` for that.

To build the PDF locally:

```bash
cd paper/
pdflatex conference_paper.tex
bibtex conference_paper
pdflatex conference_paper.tex
pdflatex conference_paper.tex
```

Or with latexmk:

```bash
latexmk -pdf conference_paper.tex
```

## Review status

- [ ] Submitted
- [ ] Under review
- [ ] Decision received
- [ ] Camera-ready
- [ ] Published

Update the checklist above as the review progresses.
