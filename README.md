# Sama — Sufi Poetry Reader

A reading app for Sufi poetry, built in the design language of **Noor — Quran Reader**:
pure-black surfaces, SF system type, Amiri for Arabic-script text, a floating translucent
tab bar, grouped lists and a sticky blurred reader header.

97 poems · 14 poets · 4 languages (Arabic, Persian, Punjabi, Sindhi, Saraiki)

**This repo is a single self-contained `index.html`.** No build step, no dependencies,
no server — the whole app (HTML, CSS, JS, all 97 poems) is inside that one file.

## Put it online with Vercel

**Live:** <https://sufi-poetry.vercel.app>

This site is published on Vercel as a static site — no build command needed, because
`index.html` is served directly from the repo root.

> **One-time Git connection:** the Vercel project was created via API, so it is not
> yet linked to this repo for automatic deploys. In the Vercel dashboard open the
> `sufi-poetry` project → **Settings → Git → Connect Repository**, select
> `MohammadRayAli/sufi-poetry`, and approve the GitHub prompt (this adds the repo
> to the Vercel GitHub app). After that, pushes to `main` deploy to production
> automatically and other branches get preview deployments.

- **Framework Preset:** Other
- **Build Command:** *(empty — leave default)*
- **Output Directory:** *(empty / repo root)*
- **Production Branch:** `main` — every push to `main` redeploys production
  automatically; other branches get preview deployments.
- **`vercel.json`** (in this repo) enables clean URLs (`/index.html` → `/`) and sets
  basic security/cache headers.

To deploy it yourself: import `MohammadRayAli/sufi-poetry` at
[vercel.com/new](https://vercel.com/new), keep the defaults above, and click **Deploy**.

## Put it online with GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html`, `.nojekyll` and this `README.md` (drag-and-drop on the repo page
   works, or `git add . && git commit -m "Sama" && git push`).
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   then pick **`main`** and **`/ (root)`** and save.
4. Wait a minute — your app is live at `https://<your-username>.github.io/<repo-name>/`.

`.nojekyll` is included so GitHub serves the file as-is. Renaming the HTML to `index.html`
is what makes the Pages root show the app.

## What's inside

- **Library** — 14 poets in chronological order, from Rabia al-Adawiyya to Khwaja Ghulam Farid.
  Poets are named first in their own script (بلھے شاہ, سلطان باہو, شاہ عبداللطیف بھٹائی).
- **Every verse** shows the original script (Persian, Arabic, Shahmukhi, Sindhi-Arabic),
  a transliteration, and an English rendering.
- **Browse** by poet, by all poems, or by 9 themes.
- **Search** across titles, poets, themes, translations, transliterations and original-script
  text — so بلھے شاہ or عشق both work.
- **Favorites & verse bookmarks**, saved in `localStorage`.
- **Immersive reading** — text size, show/hide original text and transliteration, dark/light.
- **Audio narration** — reads verse by verse with the browser's speech synthesis
  (listen/pause, prev/next verse, speed, floating player, auto-scroll).
- **Continue reading** — remembers where you stopped.

## Note on the text

The poems are excerpts from well-attested texts — Masnavi couplets, ghazal openings, the
Hadiqat and Mantiq-ut-Tayr passages, and traditional Punjabi and Sindhi kalams. English
renderings are new. Each poem carries its source and credit line in the reader, under
"About the poet".

To change the content, edit the TypeScript files in the source version of the project,
not this build.
