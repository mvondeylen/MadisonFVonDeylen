# Madison F. Von Deylen — academic website

A lightweight, custom Hugo site for GitHub Pages. Content is maintained in `content/` and `data/`; styling lives in `assets/css/style.css`.

## Local preview
Install Hugo Extended (0.147.0 or later) and run `hugo server -D` from this directory.

## Updating content
- Homepage biography: `content/_index.md`
- Publications: `data/papers.yaml`
- Working papers: `data/working-papers.yaml`
- Teaching: `data/teaching.yaml`
- Awards and funding: `data/awards.yaml`, `data/funding.yaml`
- Presentations: `data/talks.yaml`
- CV: replace `static/files/cv.pdf`

The site uses the selected dark olive and sandstone palette. No deployment occurs until changes are pushed to `main`.
