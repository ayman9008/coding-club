# Code Club website

Static website for [coding club] at [Qassim University]. Built plain for easier use with HTML, CSS, and no frameworks. Hosted on GitHub Pages (HTTPS + CDN), deployed automatically on every push to `main`.

**Live site:** https://ayman9008.github.io/club-site/

## Architecture

![Architecture diagram](docs/architecture.svg)

Visitors: browser, DNS, CDN edge (HTTPS), GitHub Pages origin. Developer: git push to the GitHub repository, which deploys automatically to the origin.

## HTTPS and CDN check
<!-- not chekced yet -->

## Performance: before and after
<!-- not checked yet -->

### What I changed and why
<!-- nothing changed yet -->

## Repository structure
- `*.html`: the four pages plus `404.html`
- `assets/`: CSS and images
- `downloads/`: files linked from the Resources page
- `reports/`: Lighthouse reports (before and after)
- `docs/`: architecture diagram (SVG, with Mermaid source)
