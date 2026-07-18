# Unity Bangla — Website

Static landing page for **Unity Bangla**, a Bangladeshi Minecraft community server.

Live at: **<https://unitybangla.qzz.io>** (or your deployed URL)

## What's in here

- `index.html` — the whole site (self-contained: markup, CSS, JS in one file)
- Assets (`*.png`, `*.jpg`, `*.webp`, `*.svg`, `*.gif`, `*.mp3`) — images, favicon, background, sounds
- `fonts/` — Minecraft-style web fonts (MinecraftTen, BlockCraft)
- `minecraft-mp.jpg` — vote badge image for the Minecraft-MP listing

## Deploy

This is a **static site** — no build step. Any static host works:

### Render (recommended)
1. Connect this repo as a new **Static Site** on Render
2. Build command: *(none)*
3. Publish directory: `.` (root)
4. Done.

### Other static hosts
- **Cloudflare Pages** — Framework preset: None, Build output: `/`
- **Netlify** — Build command: empty, Publish directory: `.`
- **GitHub Pages** — Serve from `main` root
- **Vercel** — Framework: Other, no build command

## Local preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Live leaderboard (optional)

The leaderboard polls `https://unity-bangla-api.zamanrahid0.workers.dev` (a Cloudflare Worker that proxies to the Minecraft server plugin). If you don't run the bridge, the leaderboard shows "Connecting…" / "No data yet" — the rest of the site works fine without it.

To wire up your own leaderboard bridge, deploy the `plugin/` (Java) and `worker/` (Cloudflare Worker) components and update `window.LB_API` near the top of the `<script>` block in `index.html`.

## Vote link

The vote badge points to a placeholder URL. To set the real one, find **`UNITY-BANGLA-VOTE-LINK`** in `index.html` (appears twice — on the badge `<a>` and the CTA button `<a>`) and replace with your Minecraft-MP server vote URL.

## Credits

Website created by **[123itsfree](https://github.com/123itsfree)**.
