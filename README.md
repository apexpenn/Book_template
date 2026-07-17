# KDP LaTeX Template (7 × 10 in)

A minimal LaTeX template for publishing **7 × 10 inch** books on **Amazon Kindle Direct Publishing (KDP)**.

This project works with **Visual Studio Code + LaTeX Workshop**, and supports **EPUB** generation via **tex4ebook**.

---

## Features

- 7 × 10 inch KDP trim size
- Minimal, easy-to-adapt project layout
- PDF output (default)
- EPUB 3 output (via `tex4ebook`)
- Works well with VS Code + LaTeX Workshop
- Separate `build/` output directory (generated during builds)

---

## Requirements

Install the following software before using this template:

- TeX Live (recommended) or MiKTeX
- `latexmk`
- `tex4ebook` (for EPUB)
- Visual Studio Code
- LaTeX Workshop extension

---

## Project Structure

The repository contains the main source files and supporting folders. The `build/` directory is not checked in — it is created by the build tools.

```
.
├── bib/
│   └── refs.bib
├── chapters/
│   ├── about_author.tex
│   ├── ch01.tex
│   ├── introduction.tex
│   ├── preface.tex
│   └── toreader.tex
├── glossary.tex
├── main.tex
├── preamble.tex
├── README.md
├── LICENSE
```

Optional directories you may add to your project:

- `images/` — book figures and cover image
- `styles/` — custom class or style files

All temporary and output files are generated inside the **build/** directory during compilation.

---

## Building PDF (Default)

PDF compilation is the default workflow.

From VS Code press **Build** (LaTeX Workshop), or run on the command line:

```bash
latexmk -f -pdf \
    -interaction=nonstopmode \
    -halt-on-error \
    -aux-directory=build \
    -outdir=build \
    main.tex
```

The generated PDF will be in `build/main.pdf`.

---

## Building EPUB

Create an EPUB with `tex4ebook`:

```bash
tex4ebook -l -f epub3 -d build main.tex
```

The EPUB will be written to `build/main.epub`.

---

## Optional: Build without `build/` output

If you prefer outputs directly in the project root (no `build/` directory), use these commands. Note that auxiliary files will be created in the project root when you do this.

PDF (output to project root):

```bash
latexmk -f -pdf \
    -interaction=nonstopmode \
    -halt-on-error \
    main.tex
```

EPUB (output to project root):

```bash
tex4ebook -l -f epub3 main.tex
```

---

## VS Code

This template is intended for use with **LaTeX Workshop**.

- PDF builds directly from the editor and outputs to `build/`.
- EPUB generation is performed from the command line by default.

To add one-click EPUB builds in VS Code, extend LaTeX Workshop recipes in your workspace settings.

---

## Notes

- PDF is the primary build target.
- EPUB is supported via `tex4ebook` but often requires manual tweaking (images, cover files, and CSS).
- The template keeps structure minimal so you can adapt it for your book.

---

## License

Feel free to use and modify this template for personal or commercial book projects.