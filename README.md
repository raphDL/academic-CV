# Academic CV

The LaTeX source for Raphael Ferreira’s academic CV is in [`cv.tex`](cv.tex). It uses standard packages compatible with pdfLaTeX.

## Compile

With `latexmk` installed:

```bash
latexmk -pdf -jobname="CV_Raphael_Ferreira_$(date -u +%m%y)" cv.tex
```

Or with pdfLaTeX:

```bash
jobname="CV_Raphael_Ferreira_$(date -u +%m%y)"
pdflatex -jobname="$jobname" cv.tex
pdflatex -jobname="$jobname" cv.tex
```

The compiled document is written to `CV_Raphael_Ferreira_MMYY.pdf`, using the current UTC month and year. For example, December 2026 produces `CV_Raphael_Ferreira_1226.pdf`. Run pdfLaTeX twice to resolve cross-references such as the automatic publication count.

## Automatic PDF builds

Every push to `main` that changes `cv.tex` triggers the [Build CV PDF workflow](.github/workflows/build-cv.yml). The workflow compiles the current month’s `CV_Raphael_Ferreira_MMYY.pdf` and commits it back to `main` when the output changes. It also removes the legacy `cv.pdf`. The workflow can be run manually from the GitHub Actions tab, and PDF-only commits do not retrigger it.

## Maintain the CV

Edit `cv.tex` directly on `main`. In the publication lists, `\cofirst` marks co-first authorship and `\cvauthor` formats Raphael Ferreira’s name in bold.

Keep `\label{pub:last}` on the final entry of the full Publications list. The Research Overview uses this label to calculate the research-article count automatically. Key Publications is a manually curated shortlist.

The content was transcribed from the supplied previous CV. Verify publication metadata, citation metrics, and dates marked `Present` before distribution.

## Included sections

- Research overview
- Academic appointments and education
- Funding
- Key publications
- Publications
- Conference presentations
- Supervision
- Teaching
- Awards and honors
- Academic service
