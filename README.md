# The Narrative — Complete Website Package

Everything needed to preview, edit, and deploy **The Narrative** ("Your Brand, Told Better" — The Narrative 30 Design Studio) 3D animated website.

## Package Contents

- `index.html` — Ready-to-deploy copy of the standalone website (all founder photos and SVG logo are self-contained inside this single file).
- `the_narrative_3d_website.html` — Same standalone website under its original filename.
- `the_narrative_phone_preview.html` — Interactive device preview wrapper (iPhone 15 390×844, Compact 360×780, Tablet 768×1024, Desktop 100%, with Portrait/Landscape rotation and Reload).
- `videos_index.csv` — Exact `#01`–`#15` ordered catalog of all approved Google Drive videos with direct view and embed URLs (the excluded `Dont use ` folder is omitted).
- `source/the_narrative_3d_website_source.html` — Un-inlined editable HTML source referencing local image files.
- `source/the_narrative_spec.md` — Original design and content specification.
- `assets/brand/the_narrative_logo_original.webp` — Original uploaded brand logo.
- `assets/team/` — Proportionally cropped founder portraits (`nia_shah.jpg`, `dhrumil_darji.jpg`, `prisha_savla.jpg`).
- `assets/docs/The_Narrative_Website_Content_Brief.pdf` — Original website content brief.

## Quick Deployment

1. **Instant Live Hosting (Netlify / Vercel / Cloudflare Pages):**
   - Upload the folder containing `index.html` (or drag-and-drop `index.html` directly into Netlify Drop).
2. **GitHub Pages:**
   - Push `index.html` to the root of a repository and enable GitHub Pages on the main branch.
3. **Important — Google Drive Video Permissions:**
   - Before sharing your site publicly, open your **`Website videos`** Google Drive folder:
     `https://drive.google.com/drive/folders/1XpYMt9Isz-PUmaF1d2VXPP2wW3we7PGz`
   - Click **Share → General access → Anyone with the link → Viewer**.
   - While Drive files are set to Private, embedded thumbnails and video players cannot load for public visitors (the lightbox includes a fallback **Watch in Google Drive ↗** button).

## Key Website Configuration

- **Theme:** Permanent Dark Mode (`#05050d` obsidian canvas) with purple-to-pink gradient headings (`#c084fc → #a855f7 → #ec4899 → #f472b6`).
- **3D WebGL Background:** Three.js spiral galaxy nebula, cinema camera rig with spinning film reels, open storybook, and orbiting 9:16 social media reel cards.
- **Clients Order (5 Active Clients):**
  1. Angels with Sammal (`@angelswithsammal`)
  2. Tejraj Singh Anand (`@raj_bach2000`)
  3. Room to Bloom (`@room.to.bloom_`)
  4. Yash Finance Actualization Pyramid
  5. Fuschia Vegan Formula (`@veganfuschia`)
- **Work Page:** Features the numbered **Video & Reel Gallery (`#01`–`#15`)** with category filters and Cinema Lightbox modal (`z-[100]`, poster background, loading indicator, Prev/Next/Esc controls, and direct Drive link).
- **Contact Details:**
  - Email: `thenarrative30@gmail.com`
  - Instagram: `@the.narrative30`
  - Nia Shah: `9987781484`
  - Dhrumil Darji: `8779039133`
  - Prisha Savla: `9594306576`

## Editing Tips

- To change text, client details, or video links, edit `index.html` directly (or edit `source/the_narrative_3d_website_source.html`).
- Keep `assets/team/` portraits at `348×400` matching framing if you swap photos.
