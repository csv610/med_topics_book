# Medical Topics: A Comprehensive Reference

An alphabetically organized medical reference book authored in LaTeX. The repository contains the book source, shared document setup, front matter, and more than 2,200 individual topic chapters.

> **Draft and medical-use notice:** This is an AI-assisted educational draft compiled from general medical knowledge. The chapters have not been independently reviewed and do not yet include source citations. Do not use this material to diagnose or treat a condition, or as a substitute for advice from a qualified healthcare professional. In an emergency, contact your local emergency services.

## Repository contents

- `med_topics.tex` — main book document; includes chapters and the index.
- `medical_setup.tex` — document class packages, typography, page layout, headers, and PDF metadata.
- `medical_frontmatter.tex` — title page, publication notice, preface, disclaimer, and table of contents.
- `chapters/` — individual topic chapters, included by the main document.

Each chapter is a standalone `.tex` file. The main document defines the book order and includes chapter files using their paths under `chapters/`.

## Build the PDF

Install a LaTeX distribution that includes `latexmk`, `pdflatex`, and `makeindex` (for example, TeX Live or MacTeX). From the repository root, run:

```sh
latexmk -pdf -interaction=nonstopmode med_topics.tex
```

The output is `med_topics.pdf`. To remove generated build files:

```sh
latexmk -C
```

Alternatively, run `pdflatex med_topics.tex`, `makeindex med_topics`, then run `pdflatex med_topics.tex` twice more so the table of contents, references, and index are updated. Build artifacts, including PDFs, are ignored by Git.

## Contributing

Keep chapter content in the relevant file under `chapters/`. When adding a topic, add an `\include{chapters/<filename>}` entry to `med_topics.tex` in the intended reading order. Use LaTeX-safe filenames and escape reserved characters in chapter text. Shared layout or package changes belong in `medical_setup.tex`; book-level introductory material belongs in `medical_frontmatter.tex`.

Because this is medical content, proposed edits should be checked against current, authoritative clinical references and reviewed by a suitably qualified person before being treated as reliable guidance. The current draft does not provide citations at chapter level.

## Status and licensing

The front matter identifies this as a draft edition under review and contains a placeholder ISBN. No open-source license is specified in this repository; unless the rights holder states otherwise, all rights are reserved as stated in the book front matter.
