# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-page personal portfolio for Emerson de Souza Gonçalves, a software developer. It is deployed on Vercel at portifolio-sable-eight-17.vercel.app. Everything visible on the page is in Brazilian Portuguese, so keep new copy in pt-BR.

It is plain static HTML, CSS and vanilla JS. There is no build step, package manager, framework, linter or tests. To preview it, serve the folder: `python -m http.server 5500` (also defined in `.claude/launch.json` as `portfolio`). Opening `index.html` through `file://` works in a normal browser, but the app's preview pane turns it into a static snapshot without CSS or JS.

## Structure

- `index.html`: the static sections, in order: floating pill nav, hero (giant name + interactive terminal + stack marquee), `#sobre` (bento grid), `#projetos` (the `#spotlights` case studies, then featured cases), `#arquivo` (filterable project table), `#trajetoria` (timeline), `#contato`, footer, then the command palette (`#palette`) and `#toast`. Contact and social icons are inline SVG.
- `script.js`: **project content lives here, not in the HTML.**
  - `spotlights` renders the in-depth "Em foco" case studies into `#spotlights` (Terra Viva, Projetista, Lumen Cut, Ultra Upscale), each an `<article>` whose id is its `id` (used by the palette). Blocks: `problem`, `list`, `cards`, `chips`, `metrics`, an optional `video` that replaces the screenshot, and `risk` (only Terra Viva, which adds the risk-formula block). Numbers come from each project's own docs in `F:\codigos\<repo>` (Terra Viva `docs/analise-de-risco.md` and `docs/desempenho.md`, Lumen Cut `docs/ROADMAP-V2.md`, Ultra Upscale and Projetista `README.md`); keep them in sync.
  - Videos: `videoPlayer()` + `setupVideos()`. A `video: { src, poster }` plays muted and looped only while ≥50% visible; the "Assistir com som" button restarts it with sound and native controls. Files live in `assets/videos/` (720p H.264 CRF 27, `+faststart`, AAC 96k, ~3–4 MB each) with a WebP poster. Re-encode new videos the same way: `ffmpeg -i in.mp4 -vf scale=1280:-2 -c:v libx264 -preset slow -crf 27 -pix_fmt yuv420p -movflags +faststart -c:a aac -b:a 96k out.mp4`.
  - `featured` renders the large cases into `#featured`. Each one has `video`, `shot` (a screenshot in `assets/shots/`, shown in a browser frame) or `art`, a hand-drawn cover from the `ARTS` map (`pipeline`, `cards`, `voxel`); `video` wins over `shot`.
  - `projects` renders the archive rows into `#projects`, filtered by `cat` (`web`, `jogos`, `backend`, `java`, `ia`). Rows with `shot` show a floating preview on hover. Leave `demo` out when there is no live deploy. Leave `repo` out for private repos, and the row shows a "Privado" pill instead of the code link.
  - `LANG_SHARE` feeds the language bar in the bento; it is hand-counted from each own repo's primary language.
  - Also: the terminal commands (`commands` in `setupTerminal`), the Ctrl/⌘+K palette entries (`all` in `setupPalette`), the interactive dot field on a fixed `<canvas>`, the São Paulo clock, theme toggle (saved in `localStorage`), nav scroll-spy and `.reveal` animations.
- `style.css`: design tokens are CSS variables on `:root` (dark) and `:root[data-theme="light"]`. Fonts are Geist, Geist Mono and Instrument Serif (italic `<em>` is the accent style). Breakpoints are at 960px and 720px. Any element with `.reveal` starts invisible until the IntersectionObserver adds `.visible`. Case covers (`.case-visual`) stay dark in both themes on purpose.

## Tesseract Studio

- The desktop programs (Tesseract Audio Editor, Tesseract Equalizer, Film Editor, Photo Editor, CAD, Climatic Monitoring, Music and Downloader) are installed **only through the Tesseract Studio launcher**. The only download on the site is the launcher itself (the `#tesseract` section, the "Tesseract Studio" archive row and the palette action). Programs have no download button of any kind and no `repo` code link (the public repos have releases with installers); they show a "No launcher" pill instead. Do not add either.
- `#tesseract` (section 03) lists the programs from `tesseractApps` and the launcher downloads from `LAUNCHER_FILES`. Files come from the public repo `emersonsg01/tesseract-studio-releases` through `releases/latest/download/<file>`, with fixed file names, so new launcher versions need no site change. Set `soon: true` on a platform while it has no installer published. All four (Windows, macOS Apple Silicon, AppImage, .deb) are published since launcher 0.1.2.
- Projects with `app` (spotlights and archive rows) get the program icon from `assets/icons/<app>.webp`. Only `app: 'tesseract-studio'` gets the download button (`launcherButton` → `setupLauncherLinks` → `downloadLauncher`, which picks the installer by OS). `aka` shows the old name. Spotlight ids keep the old names (`terra-viva`, `projetista`, `lumen-cut`, `ultra-upscale`) so existing links keep working.
- Each `tesseractApps` entry has `version`, copied from `F:\codigos\tesseract-laucher\catalog\catalog.json`; it shows on the program card and on the spotlight's Tesseract Studio badge (`appVersion`). Update it when a program ships a new version. The catalog's programs with `status: "desenvolvimento"` (Hypercube 3D, Fluxo, Prisma, Vértice, Eco, Órbita, Nébula) are placeholders and stay off the site.
- Icons are 256 px WebP copies of the launcher catalog icons (`F:\codigos\tesseract-laucher\public\icons`). Update both when an icon changes.

## Things to know

- The hero stats are in `index.html`. The repo count is fetched live from the GitHub API and falls back to the hardcoded number; "projetos no ar" (9) must be updated by hand.
- Screenshots in `assets/shots/` were taken with headless Chrome at 1440×900 and saved as WebP at 1200px wide. Retake them when a live project changes.
- Projetista is a public repo (no web deploy, Windows desktop app), but as Tesseract CAD it has no code link on the site (see Tesseract Studio above). Terra Viva (`monitoramento-climatico`), Lumen Cut and Ultra Upscale are private repos on GitHub, so they have no `repo` and show a "Privado" pill. Terra Viva is deployed at monitoramento-climatico.vercel.app; the other two are Windows desktop apps with no web deploy. Their screenshots were taken by running them locally (Lumen Cut: `node servidor.js` on :5173, with a demo project built through `window.lumen`; Ultra Upscale: `.venv/Scripts/python.exe -m ultra_upscale --no-window --port 7860`). Never screenshot Ultra Upscale's Biblioteca: it shows the owner's personal photos.
- `projects` with no `repo` show "Privado"; the terminal's `projetos` command lists them as "(app desktop)".
- As of Oct 2026 these deploys return 404, so they have no `demo`: site-plano-saude, projeto-fn, novo-truco-multi-jogador, pocket-monsters-backend.
- Old assets from the first layout are no longer referenced: `background-image.png`, `whatsapp.png`, `git.png`, `github.png`, `game.png`, `pokedex.png`, `roleta.png`, `1.svg`, `2.svg`, `3.svg`. Only `profile.jpg` and `assets/shots/` are used.
