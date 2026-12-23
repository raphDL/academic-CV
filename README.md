# Academic CV

A customizable academic curriculum vitae written in LaTeX. The template is in [`cv.tex`](cv.tex) and uses standard packages compatible with pdfLaTeX.

## Customize the CV

1. Replace every `\placeholder{...}` value in `cv.tex` with your information.
2. Remove sections and entries you do not need, and duplicate entries when you need more.
3. Add publication links with `\href{https://doi.org/your-doi}{DOI or URL}`. The `hyperref` package is already loaded.
4. Adjust the margin values in the `geometry` package options if you need more or less space.

The bracketed placeholder text is intentionally visible in the PDF so unfinished content is easy to spot.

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

## Included sections

- Research interests
- Education
- Academic appointments
- Journal articles, conference papers, and preprints
- Presentations
- Teaching experience
- Awards and honors
- Grants and funding
- Academic service
- Professional memberships
- References
