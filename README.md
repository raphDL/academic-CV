# Academic CV

The LaTeX source for Raphael Ferreira’s academic CV is in [`cv.tex`](cv.tex). It uses standard packages compatible with pdfLaTeX.

## Compile

With `latexmk` installed:

```bash
latexmk -pdf cv.tex
```

Or with pdfLaTeX:

```bash
pdflatex cv.tex
pdflatex cv.tex
```

The compiled document is written to `cv.pdf`. Run pdfLaTeX twice to resolve any cross-references you add.

## Automatic PDF builds

Every push to `main` that changes `cv.tex` triggers the [Build CV PDF workflow](.github/workflows/build-cv.yml). The workflow compiles `cv.pdf` and commits it back to `main` when the output changes. It can also be run manually from the GitHub Actions tab. PDF-only commits do not retrigger the workflow.

## Maintain the CV

Edit `cv.tex` directly on `main`. In the publications list, `\cofirst` marks co-first authorship and `\cvauthor` formats Raphael Ferreira’s name in bold.

The content was transcribed from the supplied previous CV. Verify publication metadata, citation metrics, and dates marked `Present` before distribution.

## Included sections

- Research overview
- Academic appointments and education
- Funding
- Publications
- Patents
- Conference presentations
- Teaching and supervision
- Awards and honors
- Academic service
