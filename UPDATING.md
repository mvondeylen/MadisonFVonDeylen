# Updating the website

Edit the Hugo source files, commit the changes to `main`, and push. The GitHub Actions workflow in `.github/workflows/deploy.yml` builds the site and deploys it to GitHub Pages.

## Common edits

- Homepage biography: `content/_index.md` and `layouts/index.html`
- Publications: `layouts/index.html` (displayed citations) and `data/papers.yaml` (structured records)
- Teaching: `layouts/index.html` (displayed course list) and `data/teaching.yaml` (structured records)
- Contact links: `layouts/index.html`
- Colors, typography, spacing: `assets/css/style.css`
- CV: replace `static/files/cv.pdf` with the updated PDF, keeping the same filename

The live site has four sections: Home, Publications, Teaching, and Contact. Do not add separate Working Papers or Awards and Funding sections unless the site owner requests them.
