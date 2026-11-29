# Sunbun Donut Co. website

Static one-page site for Sunbun Donut Co., small-batch donuts served from Sunnie, a restored 1971 VW bus (Dunedin and Tampa Bay, Florida).

## Files

- `index.html`: the whole site (HTML, CSS, and JS in one file, with the photos embedded)
- `netlify.toml`: Netlify publish settings and security/caching headers
- `404.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest`: standard site files
- `favicon.*`, `apple-touch-icon.png`, `icon-*.png`, `logo.svg`, `og-image.jpg`: icons, logo, and social share image

## Deploying

No build step. Netlify publishes the repo root as-is. Connect this repo in Netlify (Add new project, Import from Git) and every push to `main` deploys.

## Things to update later

- **Domain:** the canonical, Open Graph, sitemap, and robots URLs use `https://sunbun-donut-co.netlify.app`. Search and replace it if the site gets its own domain.
- **Menu, prices, and the "Find Sunnie" schedule** are plain text in `index.html`.
- **Gallery:** the carousel in the Book Sunnie section uses placeholder tiles. Swap in real photos.
- **FAQ:** the preorder and allergy answers are placeholders to confirm.
