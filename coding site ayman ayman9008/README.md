# Code Club website

Static website for [Club Name] at [College Name]. Built with plain HTML, CSS, and no frameworks. Hosted on GitHub Pages (HTTPS + CDN), deployed automatically on every push to `main`.

**Live site:** https://ayman9008.github.io/club-site/

## Architecture

![Architecture diagram](docs/architecture.svg)

Visitors: browser, DNS, CDN edge (HTTPS), GitHub Pages origin. Developer: git push to the GitHub repository, which deploys automatically to the origin.

## HTTPS and CDN check
<!-- Fill in after deploying: padlock shown on the live URL; in Chrome DevTools > Network, note the response headers that show GitHub Pages / Fastly serving the page (e.g. server, via, x-served-by). -->

## Performance: before and after

Lighthouse in Chrome, Incognito, median of 3 runs. Full reports are in `reports/`.

| Metric | Before (mobile) | After (mobile) | Before (desktop) | After (desktop) |
|---|---|---|---|---|
| Performance score | | | | |
| Largest Contentful Paint | | | | |
| Total Blocking Time | | | | |
| Cumulative Layout Shift | | | | |
| Total page weight | | | | |

### What I changed and why
<!-- Write this in your own words: one line per change, and which metric it moved. -->

## Repository structure
- `*.html`: the four pages plus `404.html`
- `assets/`: CSS and images
- `downloads/`: files linked from the Resources page
- `reports/`: Lighthouse reports (before and after)
- `docs/`: architecture diagram (SVG, with Mermaid source)

## Tools used
<!-- List your tools here. If your course allows AI assistance, note it here, e.g. "Starter files generated with Claude and then edited by me." -->
