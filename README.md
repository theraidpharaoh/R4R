# R4R: Repost for Repost

Static site for $R4R. No build step.

## Files
- `index.html` is the whole site: page, styles, game and scripts in one file.
- `icon.png` is the tab icon.
- `og.png` is the link-preview image.

## Cloudflare settings
Framework preset: None. Build command: empty. Output directory: `/` (repo root).
## Launch config
At the top of the `<script>` in `index.html`, fill in `CONFIG`:
- `contract`: Solana token address (enables the Copy button and live stats)
- `pumpUrl`: Pump.fun coin page (enables the BUY buttons)
- `fomoUrl`: FOMO link (enables the footer link)
- `xUrl`: reserved for a future X account

Also change `og.png` in the `og:image` and `twitter:image` meta tags to the full
address, for example `https://r4rcoin.fun/og.png` (already set), so link previews work.

Pushes to `main` redeploy the site automatically.
