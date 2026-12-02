# Madison F. Von Deylen — academic website

A lightweight, custom Hugo site for GitHub Pages. The site uses a dark olive and sandstone color palette. Content is maintained in `content/` and `data/`; styling lives in `assets/css/style.css`.

## Local preview

Install Hugo Extended (0.147.0 or later) and run `hugo server -D` from this directory.

## Updating content

- Homepage biography: `content/_index.md`
- Publications: `data/papers.yaml`
- Working papers: `data/working-papers.yaml`
- Teaching: `data/teaching.yaml`
- Awards and funding: `data/awards.yaml`
- Presentations: `data/talks.yaml`
- CV: replace `static/files/cv.pdf`

The site is configured with `params.mysite.credit: false` and `params.mysite.discovery: false`. Changes pushed to `main` can trigger the configured GitHub Pages deployment workflow.
