# Sunbun Donut Co. website

Static one-page site for Sunbun Donut Co., small-batch donuts served from Sunnie, a restored 1971 VW bus (Dunedin and Tampa Bay, Florida).

## Files

- `index.html`: the whole site (HTML, CSS, and JS in one file, with the photos embedded)
- `404.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest`: standard site files
- `favicon.*`, `apple-touch-icon.png`, `icon-*.png`, `logo.svg`, `og-image.jpg`: icons, logo, and social share image

## Deploying

No build step. GitHub Pages serves the repo root of `main` at https://davallree.github.io/sunbun-co-site/, and every push to `main` redeploys. (Settings → Pages → Deploy from a branch → `main`, `/ (root)`.)

## Things to update later

- **Domain:** the canonical, Open Graph, sitemap, and robots URLs use `https://davallree.github.io/sunbun-co-site/`, and `404.html` links to `/sunbun-co-site/`. Update both if the site gets its own domain.
- **Menu, prices, and the "Find Sunnie" schedule** are plain text in `index.html`.
- **Gallery:** the carousel in the Book Sunnie section uses placeholder tiles. Swap in real photos.
- **FAQ:** the preorder and allergy answers are placeholders to confirm.
