# Madison F. Von Deylen — Academic Website

This repository contains the Hugo source for Madison F. Von Deylen’s academic website. The site is a single-page website with four navigation sections: **Home**, **Publications**, **Teaching**, and **Contact**. The CV is linked from the Home section.

## Website

After GitHub Pages deployment, the site is available at:

<https://mvondeylen.github.io/MadisonFVonDeylen/>

## Repository structure

- `content/_index.md` — homepage biography content
- `layouts/index.html` — homepage sections and publication/teaching/contact content
- `layouts/partials/` — shared navigation, metadata, and footer
- `assets/css/style.css` — website styles and color palette
- `data/papers.yaml` — publication records
- `data/teaching.yaml` — teaching records
- `static/files/cv.pdf` — downloadable curriculum vitae
- `.github/workflows/deploy.yml` — GitHub Actions workflow for GitHub Pages
- `preview/` — standalone HTML preview and its local assets

## Design

The site uses a dark olive background (`#1c2915`), sandstone headings (`#af9d89`), structural accents (`#727a6b`), light text (`#ede3d9`), and pale borders (`#ccd5c4`). Headings are 30px. The homepage does not include a headshot.

## Publishing

1. In the repository, open **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. Push changes to `main`, or run the workflow manually from **Actions**.
4. Confirm the Hugo build and Pages deployment complete successfully.

The workflow builds the site with Hugo and publishes the generated `public/` directory. The Hugo `baseURL` is configured for this project repository’s GitHub Pages URL.
