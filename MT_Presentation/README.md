# Mathematical technical presentation

A reusable LaTeX Beamer template with a white 16:9 canvas, navy headings,
teal rules, Latin Modern sans-serif text, and New TX serif mathematics.
The sample content illustrates a Gaussian process talk; replace it with your
own material. The plotted curves are schematic, not experimental results.

## Build

From this directory:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Or run `pdflatex main.tex` twice. Open `main.pdf` to view or present the slides.
The PDF works in full-screen presentation mode; the source is LaTeX Beamer,
not an Apple Keynote `.key` file.

Requires a TeX installation with Beamer, Latin Modern, New TX, booktabs,
PGFGantt, PGFPlots, and appendixnumberbeamer (included in a full TeX Live/MacTeX).
No external fonts, images, shell escape, or bibliography processor are needed.

## Adapt

- Edit title, subtitle, author, institute, and date at the top of `main.tex`.
  Short title and author forms appear in the footer.
- Edit the individual `.tex` files in `slides/`. Add a slide by creating a
  new file there and adding `\input{slides/your_slide}` in `main.tex`.
  `main.tex` keeps the preamble, metadata, section order, and appendix boundary.
- Edit colours and typography in `beamerthemeMT.sty`.
- Use `\section{...}` to populate the overview. Insert a `\sectionpage`
  frame for optional section dividers.
- Use `[plain,noframenumbering]` on title and divider frames.
- Put backup slides after `\appendix`; their numbering is separate from
  the main presentation total. Keep the theme file beside `main.tex`.
- For Overleaf, upload `main.tex`, `beamerthemeMT.sty`, and the `slides/`
  folder, select pdfLaTeX, and set `main.tex` as the main document.

The examples include columns, displayed equations, a theorem and proof,
a vector plot, a booktabs table, a conclusion, backup material, and a reference.
