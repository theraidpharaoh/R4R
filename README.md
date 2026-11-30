# R4R: Repost for Repost

Static site for $R4R. No build step.

## Files
- `public/` holds everything the site serves. `wrangler.jsonc` points Cloudflare at it.
- `public/index.html` is the whole site: page, styles, game and scripts in one file.
- `public/icon.png` is the tab icon.
- `public/og.png` is the link-preview image.

## Cloudflare settings
This deploys as the Worker `r4r` with static assets. Build command: empty.
Deploy command: `npx wrangler deploy`. Pushes to `main` deploy automatically.

## Launch config
At the top of the `<script>` in `public/index.html`, fill in `CONFIG`:
- `contract`: Solana token address (enables the Copy button and live stats)
- `pumpUrl`: Pump.fun coin page (enables the BUY buttons)
- `fomoUrl`: FOMO link (enables the footer link)
- `xUrl`: reserved for a future X account

Also change `og.png` in the `og:image` and `twitter:image` meta tags to the full
address, for example `https://r4rcoin.fun/og.png` (already set), so link previews work.

Pushes to `main` redeploy the site automatically.
