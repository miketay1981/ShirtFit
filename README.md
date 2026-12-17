# ShirtFit

A single-page shirt fit finder. Enter chest, waist and height, choose dress or casual and slim, regular or relaxed, and it ranks shirt brands and fits by how close their garment measurements come to your ideal. Body length and sleeve are worked out from height.

- Everything is in `index.html`: no build step, no server, no API keys.
- Brand data is the `L` array near the top of the script. Each line is
  `[brand, fit, type, sizes, first chest, chest step, chest−waist drop, first length, length step, sleeves]`.
- Measurements are approximations from published size charts and reviews; check the brand's current chart before buying.

## Deploy

Pushing to `main` runs `.github/workflows/pages.yml`, which publishes the site with GitHub Pages.
One-time setup: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
