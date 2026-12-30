# Fuzzy Colour Membership Maps with Convolutional Networks for Mineral and Thin-Section Image Classification

Inderscience single-column LaTeX paper project (official `singlecol-new` class).

**Status: writing converged pre-results. Results sections contain clearly marked
[RESULTS PENDING] placeholders pending experiment results — no result numbers
are stated yet. See PAPER_STATUS.md and REVIEW.md.**

## Contents
- `main.tex` — full manuscript (Inderscience single-column format)
- `references.bib` — bibliography (51 entries, Harvard style via `agsm.bst`)
- `singlecol-new.cls`, `agsm.bst` — official Inderscience class/bibliography style
- `figures/` — figure files (placeholders pending results)
- `main.pdf` — compiled manuscript (31 pages)
- `main.docx` — editable Word version converted from main.tex
- `REVIEW.md` — ruthless review rounds and writer responses
- `PAPER_STATUS.md` — status, pending items, project issues for the runner
- `literature_review.md`, `idea_sparse.md` — working drafts

## Compile
Requires a LaTeX distribution (pdflatex, bibtex) with LY1/Times/Helvetica/Courier
and placeins packages (e.g. TinyTeX + tlmgr install epsf lastpage endnotes ly1
psnfss courier helvetic times placeins).

    pdflatex main.tex
    bibtex main
    pdflatex main.tex
    pdflatex main.tex
