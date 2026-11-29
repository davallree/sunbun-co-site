# Sunbun Donut Co. website

Static one-page site for Sunbun Donut Co., small-batch donuts served from Sunnie, a restored 1971 VW bus (Dunedin and Tampa Bay, Florida).

## Files

- `index.html`: the whole site (HTML, CSS, and JS in one file, with the photos embedded)
- `404.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest`: standard site files
- `favicon.*`, `apple-touch-icon.png`, `icon-*.png`, `logo.svg`, `og-image.jpg`: icons, logo, and social share image

## Deploying

No build step. GitHub Pages serves the repo root of `main` at https://sunbundonut.co/ (the custom domain is set by the `CNAME` file and in Settings → Pages), and every push to `main` redeploys.

## Things to update later

- **Domain:** the canonical, Open Graph, sitemap, and robots URLs use `https://sunbundonut.co/`. Update them and `CNAME` if the domain changes.
- **Menu, prices, and the "Find Sunnie" schedule** are plain text in `index.html`.
- **Gallery:** the carousel in the Book Sunnie section uses placeholder tiles. Swap in real photos.
- **FAQ:** the preorder and allergy answers are placeholders to confirm.
