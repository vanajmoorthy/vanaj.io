# vanaj.io rebuild — handoff

Last updated: 2026-12-10. This is the plan and every decision made so far for replacing the current vanaj.io with a new Astro site. Read this before doing any work on the rebuild.

## Sources

- **Current site:** GitHub `vanajmoorthy/vanaj.io`, default branch `master`, Vue 2 (Vue CLI), deployed on Netlify. 3 stars; history must be kept.
- **Design:** Figma (start of the design) and a Claude Design project: https://claude.ai/design/p/8761d76a-3277-416a-8589-ecccb6afa2f2 (migrated canvas: https://claude.ai/artifact/PVJNjMJEabFyyEiYAEecGc). Placeholder images in the design come from Unsplash and must be replaced.
- **Related chat** about lnk.vanaj.io (needs the owner's login): https://claude.ai/chat/ac3402ee-1592-4025-ac20-1ead78ac498f

## Decisions

| Topic | Decision |
|---|---|
| Repo | Same repo (`vanaj.io`), not a new one, so stars and history stay. |
| Framework | Astro (static output) with React islands only where interactive. |
| State | No state library. Theme and font live in `localStorage` plus `data-*` attributes on `<html>`. Presence data shared between islands uses nanostores. |
| Archive numbering | **Renumbered.** v1, v2 (HTML/CSS), **v3 = the "scooter" Vue site** (repo currently named `v4`, to be renamed), **v4 = the current Vue vanaj.io**. The old Gatsby v3 is dropped (it doesn't compile). The new site is the live one. |
| DNS | vanaj.io DNS is on **Cloudflare**. Hosting stays on Netlify. |
| Media hosting | Cloudflare R2 (free tier: 10 GB, no egress fees) behind a custom domain such as `media.vanaj.io`. |
| Art | Scrape Behance (behance.net/vanajmoorthy) at the **highest resolution available**, images and videos, then host on R2. |
| Music section | Links, not hosted audio: link + title + band name + album cover, shown in a **carousel**. |
| Recipes | From an Apple Notes smart folder. The owner will make the notes follow a consistent structure. Synced from the Mac (only runs while the Mac is on). |
| Eye popover | "Disable camera" is **not** a webcam. It turns off the eye/camera icon, the stats and the cursor tracking. No camera is ever used. |
| Contact form | Dropped; the hero has a mailto button. |

## 1. Repo and rollout (no downtime)

1. Create branch **`v4`** from `master`: the frozen current Vue site, which becomes the archived v4.
2. Create branch **`next`** from `master`. Delete the Vue files and scaffold Astro on it; history stays continuous.
3. Turn on Netlify branch deploys for `next` to get previews at `next--<site>.netlify.app`. Production keeps building from `master`.
   - The current build command and publish folder are set in the Netlify UI, not in `netlify.toml` (which only sets `functions = "functions-build"` and `NODE_VERSION = "20"`). Give `next` its own `[build]` block in `netlify.toml`.
4. Cutover: merge `next` into `master`. Rollback: Netlify "Publish deploy" on the previous deploy.

The local folder `~/Desktop/github/vanaj.io-new` is not a git repo yet. It should become a clone of `vanaj.io` on branch `next`; move this file into it.

## 2. Redirects and the archive

### How it works today

`redirects/apps.json` lists slugs. `redirects/prebuild.js` turns each into:

```
https://vanaj.io/<app>   https://vanaj.io/<app>/index.html  302
https://vanaj.io/<app>/* https://<app>-vanajmoorthy.netlify.app/:splat 200!
```

and writes `public/_redirects` from `redirects/_redirects-template` (which also holds `https://vanaj.io/gh/* https://github.com/vanajmoorthy/:splat 302`). Current slugs: morph, obstacles, graph, tictactoe, pi2, pi, yoda, enigma, visualise, maze, snake, clock, paint, jockycipher, v1, v2, autocats, dogs, blog, gravity, agastya, lottietest, fourier-series, fourier, tree, decision, globe, gen, split, mc. The committed `public/_redirects` is stale (it's missing split and mc), which doesn't matter because the build regenerates it.

### Why Vue and React apps break under `/vN`

The proxy returns the app's `index.html`, but the app was built with base `/` (e.g. v4's `vue.config.js` has `publicPath: "/"`). So the HTML requests `/js/app.xxx.js`, which the browser fetches from the **main** site and gets a 404. On top of that, the router (Vue Router history mode, base `/`) sees `/v4/` and matches no route.

### Fix, per child app

1. Build with the subpath as base:

   | Stack | Setting |
   |---|---|
   | Vue CLI | `publicPath: process.env.NODE_ENV === 'production' ? '/vN/' : '/'`, router `base: process.env.BASE_URL` |
   | Vite / React | `base: '/vN/'`, `<BrowserRouter basename="/vN">` |
   | CRA | `"homepage": "/vN"` |

2. Keep the main site's prefix-stripping proxy (`/vN/* → vN-site/:splat 200!`).
3. Add `_redirects` to the child, so it also works on its own `.netlify.app` URL and deep links like `/vN/code` load:
   ```
   /vN/*  /:splat      200
   /*     /index.html  200
   ```
4. Change the bare-path rule from `/vN → /vN/index.html 302` to `/vN → /vN/ 301`.
5. Write rules as paths (`/vN/*`), not full `https://vanaj.io/...` URLs, so they also work on deploy previews.

### Archive work

- **v3 (scooter Vue site):** The old Gatsby repo has been renamed to `vanajmoorthy/v3-old` and archived (2026-12-10), so the name `v3` is free. Rename GitHub repo `v4` → `v3` (GitHub redirects the old name) and Netlify site `v4-vanajmoorthy` → `v3-vanajmoorthy`. Apply the base-path fix with `/v3/`.
- **v4 (current site, `v4` branch of `vanaj.io`):** create a new Netlify site `v4-vanajmoorthy` that deploys the `v4` branch. Apply the base-path fix with `/v4/`. Also:
  - Remove the PWA plugin (`@vue/cli-plugin-pwa`, `register-service-worker`).
  - Point its Last.fm call at `/v4/.netlify/functions/get` so it hits its own function through the proxy.
- **v1 and v2:** static; check that the existing rules still work.
- **Order:** the archive fixes can ship on the current production site before the new site exists.

### Single source of truth for apps

Replace `apps.json` with a typed data file, one entry per app:

```ts
{ slug: 'morph', title: 'Morph', kind: 'sketch' | 'generative' | 'archive' | 'app', emoji, year, repo }
```

A prebuild script generates `public/_redirects` from it. The same data drives the Sketches section, the Generative section (the old "code sketches" split in two; anything generative goes to Generative) and the archive picker in the footer (v1–v4).

### Must-do at cutover

- **Service worker kill switch.** The current site registers a PWA service worker at scope `/`, so returning visitors could keep seeing the old site. The new site must serve `/service-worker.js` as a self-unregistering worker.
- **Last.fm key.** The key is hardcoded in `functions/get.js` in a public repo. Rotate it and move it to a Netlify environment variable.

## 3. Stack and structure

```
src/
  content/          projects.yaml, work.yaml, apps.ts, art/, music.yaml, recipes/*.md, photos.json
  content.config.ts Zod schemas for every collection
  components/
    ui/             Pill, Card, SectionHeader (with "See all"), Popover, Timeline, Carousel
    sections/       Hero, Work, Bento, Sketches, Generative, Art, Music, Recipes, NowPlaying
    islands/        Eye.tsx, Presence.tsx, ThemePanel.tsx, BentoShuffle, snake/ (lazy-loaded)
  layouts/          Base.astro (theme script, ClientRouter), ListPage.astro
  pages/            index, projects, sketches, generative, art, music, recipes/[slug]
  styles/           tokens.css (CSS variables per theme), global.css
scripts/            build-redirects.ts, sync-recipes, fetch-photos, behance-export
netlify/functions/  lastfm.ts
```

- **Shared list pages:** every "See all" page is the same `ListPage` with different data. Reuse components throughout.
- **Content:** projects and work experience are hand-edited YAML/JSON. Adding an entry is the only step, and the schema validates it at build.

## 4. Features

### View transitions
- Use Astro `<ClientRouter />`. Each section heading has `transition:name="title-<section>"` on both the home page and its list page, so "Projects" morphs into the page title. Items get their own `transition:name` so cards fly into place.
- The rest fades in with a staggered CSS entrance. Respect `prefers-reduced-motion`.
- The presence island uses `transition:persist`. The theme script re-runs on `astro:after-swap`.

### Theme and font switcher (pencil icon, top right)
- Themes: several, each a `[data-theme]` block of CSS variables. The final palette and names are still to be designed (the prototype's are placeholders).
- Fonts: Gabarito (default) and Lexend ("easier reading"), self-hosted.
- The choice is saved in `localStorage` and applied by a blocking inline `<head>` script before first paint, so there's no flash. With nothing saved, fall back to `prefers-color-scheme`.

### Camera logo (nav)
- The lens/iris follows the cursor, updated once per animation frame (see 6.0 and 6.7).
- Hover tooltip: "N other visitors on this site right now".
- Click popover stats:
  - cursor position
  - distance travelled (sum of pointer movements)
  - time on page (keeps counting across view transitions)
  - times visited (`localStorage` counter, once per session)
  - visitors online
- "Disable camera" turns all of it off and remembers the choice.

### Multiplayer cursors
- Use playhtml (PartyKit-backed). Confirm its cursor/presence API in a prototype first.
- Fallback: a small PartyServer on Cloudflare Durable Objects (same Cloudflare account as R2 and lnk).
- Positions are relative to the centred content column, so they line up across screen sizes.
- About 20 updates per second; show only cursors on the same page; hidden on touch devices.

### Last.fm
- A Netlify function returns one simplified response: `{ nowPlaying, recent[], topArtists[], topAlbums[] }`.
- Netlify CDN cache headers: about 60 s for recent tracks, a day for top artists and albums.

### Bento photo grid
- **Source:** an iCloud **Shared Album with "Public Website" on**. Its unofficial JSON endpoint is fetched at build time.
- **Build:** download every photo, resize with sharp (which strips EXIF, including GPS), and emit a manifest with aspect ratios.
- **Random selection:** a small inline script (not an island, to avoid a flash) picks k photos on load and fits them into a few predefined bento templates, matching portrait and landscape photos to slots of the same shape. Grid space is reserved up front.
- **Updates:** a daily GitHub Action calls a Netlify build hook.
- **Risk:** the endpoint is unofficial. Fallback: a local `osxphotos` export.

### Recipes
- Apple Notes has no API and Netlify can't reach the Mac, so a **local** JXA/AppleScript script:
  1. exports the recipe notes
  2. converts them to Markdown at `src/content/recipes/*.md`, with images
  3. commits and pushes only when something changed
- A launchd job runs it daily. **This only runs while the Mac is on**; a missed run happens on wake. The owner is fine with this.
- AppleScript likely can't see smart folders, so filter by tag (e.g. `#recipe` in the body).
- Extracting attachment images may be awkward; prototype first.
- The owner will use a consistent note structure (e.g. Ingredients / Method headings), so recipes can be parsed into structured data.

### Art (off Behance)
- Behance has no public API, so a one-time Playwright script walks each project and downloads the **highest-resolution** image variants and the original video sources.
- Upload to R2 (`media.vanaj.io`) and commit an `art.json` manifest: title, year, media list with dimensions and a tiny blurred placeholder.

### Music
- `music.yaml`, one entry per item: link, title, band name, album cover.
- Shown in a carousel component (reusable).

### Snake easter egg
- The dotted timeline lines between jobs are real DOM/SVG dots. One dot is the accent colour.
- Clicking it lazy-loads the snake module. The dots animate onto a grid, and the game runs on a fixed canvas behind the content.
- Controls: arrow keys, swipes on mobile, Esc to exit. Game logic can come from the owner's `snake` repo.

## 5. Build order

1. ✅ Setup (2026-12-10):
   - `v4` and `next` branches pushed from `master` at `861f808`.
   - Netlify branch deploys on for `next` (preview at `next--vanajmoorthy.netlify.app`).
2. Archive:
   - ✅ GitHub repo `v4` renamed to `v3`; the old Gatsby repo is now `v3-old` (archived).
   - ✅ Netlify sites: `v3-old-vanajmoorthy` (Gatsby), `v3-vanajmoorthy` (scooter; its repo link still says `vanajmoorthy/v4`, so relink it in the UI if builds fail), and a new `v4-vanajmoorthy` that deploys the `v4` branch of this repo.
   - To do: fix base paths and service workers on `v3` and on the `v4` branch, add `v3` and `v4` to the redirects on `master`, check `/v1`–`/v4` on production.
3. Astro skeleton (see section 6): tokens and themes, layout, nav, content collections, static sections from the design.
4. List pages and view transitions.
5. Interactive parts: Last.fm, eye, theme panel.
6. Prototypes for the risky integrations: shared-album photos, Notes export, playhtml cursors.
7. Media: Behance export to R2, then the Art section; Music carousel.
8. Snake, polish, cutover (service worker kill switch, rotate the Last.fm key).

## 6. Getting started: Astro setup and the navbar

Written so you can do this yourself. Checked against the Astro docs on 2026-12-10: `astro` 7.5.0, `create-astro` 5.3.3, `@astrojs/react` 7.1.10, `pnpm` 12.28.0. When something doesn't match, https://docs.astro.build wins.

### 6.0 What the design is (layout and behaviour, not code)

The Claude Design prototype (https://claude.ai/artifact/PVJNjMJEabFyyEiYAEecGc) is a reference for **layout and behaviour only**. Its code, colours and theme names are rough and will be thrown away.

- **Layout:** a single centred column (about 860px wide) with generous spacing, separated by thin hairline rules.
- **Light theme:** a soft pastel gradient glow and subtle film grain behind the content. Photo-heavy sections (Generative, Art, bento) sit on a plain band so images aren't tinted.
- **Navbar:** sticky.
  - Left: the logo, a small **security camera** whose lens follows the cursor, then "vanaj.io".
  - Middle: section links (Work, Projects, Sketches, Art, Recipes) that scroll to sections on the home page.
  - Right: a pencil button that opens the theme and font popover.
  - It gains a background or border once the page has scrolled.
- **Camera logo:**
  - The lens follows the cursor, eased and clamped. When the cursor leaves the window, it slowly pans left and right on its own.
  - Hovering shows a tooltip with a rotating "fact about your visit": others online, time on page, visit count, cursor distance, and a couple of extras after about 90 seconds.
  - Clicking opens a panel: cursor position, distance travelled, time on page, times visited, visitors online, and a "Disable camera" button. That button turns off the tracking and the stats, and the choice is remembered. No real camera is involved.
- **Theme/font popover:** a row of theme swatches with the current theme's name under it, then font cards ("Gabarito, default" and "Lexend, easier reading"). Choices are remembered.
- **Page order:**
  1. Hero: name, location, GitHub/Behance/Email pills, three overlapping circular photos, bio.
  2. Work timeline: company logo, role, dates, description, with **dotted lines between jobs**. One dot is coloured and starts the snake game.
  3. Projects (cards), with "see all".
  4. Code sketches (compact list), with "see all".
  5. Generative.
  6. Art.
  7. Recipes (cookbook-style), with "see all".
  8. Photo bento grid.
  9. Colophon and "Listening" (Last.fm), side by side.
  10. A quote.
  11. Footer, which also gets the archive picker.
- **"See all":** opens a full page with the same title, morphing via view transitions.

The prototype shows several layout variants per section; the ones it settled on are Projects "Cards", Sketches "Compact" and Recipes "Cookbook". The design is still open to change.

### 6.1 Node and pnpm

Astro needs **Node ≥ 22.23.4** (odd-numbered versions like 23 and 25 aren't supported). Your fnm default is 22.13.1, so switch to Node 24:

```sh
fnm install 24 && fnm default 24
npm i -g pnpm@latest            # global installs are per Node version, so reinstall pnpm under 24
cd ~/Desktop/github/vanaj.io-new
echo "24" > .nvmrc              # fnm --use-on-cd reads it; so does Netlify
```

### 6.2 Clear out the Vue site (on `next` only)

`vanaj.io-new` is a git worktree on `next`; `vanaj.io` is `master`. Never do this in `vanaj.io`.

```sh
cd ~/Desktop/github/vanaj.io-new
git branch --show-current       # must print: next
git rm -r --quiet src public functions redirects package.json package-lock.json .eslintrc.js
rm -rf node_modules dist functions-build
git commit -m "Remove Vue site (archived on the v4 branch)"
```

Keep `LICENSE`, `README.md`, `.gitignore`, `netlify.toml` and `docs/`.

Bring back `redirects/apps.json` later (`git show master:redirects/apps.json`): it becomes the typed apps data file.

### 6.3 Scaffold Astro (in place)

Tested on 2026-12-10: `create-astro` happily scaffolds into a non-empty folder. With pnpm there's **no `--`** before flags.

```sh
cd ~/Desktop/github/vanaj.io-new
pnpm create astro@latest . --template minimal --no-git --install
git status && git diff          # it writes its own README.md and .gitignore; merge in anything you want to keep
pnpm astro add react            # adds @astrojs/react, react, react-dom and the tsconfig JSX settings
pnpm add -D typescript prettier prettier-plugin-astro   # editor support + formatting for .astro
pnpm dev                        # http://localhost:4321
```

Add `.prettierrc` so Prettier (and Neovim's format-on-save) can format `.astro` files:

```json
{ "plugins": ["prettier-plugin-astro"], "overrides": [{ "files": "*.astro", "options": { "parser": "astro" } }] }
```

Neovim already has Astro support (dotfiles commit `d18acc7`): filetype, `astro` LSP, Treesitter parser, and Prettier on save. The LSP needs the project's own `typescript` and `astro` installed, which is why `typescript` is in the line above.

What it creates: `astro.config.mjs`, `tsconfig.json` (extends `astro/tsconfigs/strict`), `package.json` (with `"engines": { "node": ">=22.23.4" }`), `src/pages/index.astro`, `public/`, `.vscode/`, and `AGENTS.md`. Keep `AGENTS.md`.

Then:
- Add `"packageManager": "pnpm@12.28.0"` to `package.json` so Netlify and anyone else use the same pnpm.
- **No Netlify adapter.** Astro is static by default. Functions live in `netlify/functions/`, independent of Astro.
- Replace `netlify.toml` with:

  ```toml
  [build]
    command = "pnpm build"
    publish = "dist"
    functions = "netlify/functions"
  ```

  Netlify reads the Node version from `.nvmrc`.
- Commit and push `next`. The preview deploys to `next--vanajmoorthy.netlify.app`; production is unaffected.

### 6.4 Project structure

From the Astro docs:
- **Required:** `src/pages/` (it creates the routes), `public/` and `package.json`.
- **Convention only:** `src/components/`, `src/layouts/`, `src/styles/`.
- **`public/`:** copied as-is with no processing. Use it for favicon, robots.txt and PDFs.
- **Images:** keep them in `src/` so they get optimised.
- **v7 reserved files:** `src/fetch.ts` (advanced routing) and `src/middleware.ts`. Don't name anything else that.

```
src/
  pages/                 index.astro, projects.astro, sketches.astro, generative.astro, art.astro, music.astro, recipes/[id].astro
  layouts/               Base.astro (html shell, head, theme script, <ClientRouter />, Nav, Footer), ListPage.astro
  components/
    ui/                  small reusable pieces: Pill, IconButton, Popover, SectionHeader (title + "see all"), Card, Carousel
    nav/                 Nav.astro, CameraLogo.tsx, ThemePanel.tsx
    sections/            Hero, Work, Projects, Sketches, Generative, Art, Music, Recipes, Bento, Listening, Colophon, Quote, Footer
  content/               the data: projects.yaml, work.yaml, music.yaml, recipes/*.md (art.json and photos.json are generated)
  content.config.ts      collections + Zod schemas
  data/                  nav.ts, apps.ts (typed lists that aren't content collections)
  lib/                   plain TS helpers (presence store, telemetry, date formatting)
  styles/                tokens.css (theme variables), global.css (reset + base type)
  assets/                images that Astro should optimise (icons, work logos, portraits)
netlify/functions/       lastfm.ts
scripts/                 build-redirects.ts, sync-recipes, fetch-photos, behance-export
public/                  favicon, resume.pdf, og-image.png, _redirects (generated)
```

**Aliases**, per the docs (no `baseUrl` needed). In `tsconfig.json`:

```json
{
  "compilerOptions": {
    "paths": {
      "@components/*": ["./src/components/*"],
      "@layouts/*": ["./src/layouts/*"],
      "@lib/*": ["./src/lib/*"],
      "@assets/*": ["./src/assets/*"],
      "@styles/*": ["./src/styles/*"]
    }
  }
}
```

Merge this into the generated file rather than replacing it; `astro add react` also adds `jsx` settings there.

**Rule of thumb:** an `.astro` component unless it needs state or event handlers in the browser; then a React `.tsx` island with a `client:*` directive. Most of this site is `.astro`.

### 6.5 Styling, fonts and themes (the nav depends on them)

1. **CSS approach (from the docs):**
   - `<style>` in `.astro` files is **scoped by default**; use it for component styles.
   - Global CSS goes in one file, imported first in the layout frontmatter: `import '@styles/global.css';`.
   - `<style is:global>` is for rare exceptions.
2. **Tokens:**
   - `tokens.css` holds the colour, radius, spacing and type variables, with one `[data-theme="..."]` block per theme. Components only use the variables.
   - The final palette and theme names are still to be designed; start with `light` and `dark`, and add the rest later.
3. **Fonts: the built-in Fonts API** (stable since Astro 6). In `astro.config.mjs`:

   ```js
   import { defineConfig, fontProviders } from 'astro/config';
   import react from '@astrojs/react';

   export default defineConfig({
     integrations: [react()],
     fonts: [
       { provider: fontProviders.fontsource(), name: 'Gabarito', cssVariable: '--font-gabarito', weights: [400, 500, 600, 700] },
       { provider: fontProviders.fontsource(), name: 'Lexend', cssVariable: '--font-lexend', weights: [400, 500, 600, 700] },
     ],
   });
   ```

   In `Base.astro`'s `<head>`:

   ```astro
   ---
   import { Font } from 'astro:assets';
   ---
   <Font cssVariable="--font-gabarito" preload />
   <Font cssVariable="--font-lexend" />
   ```

   In `tokens.css`: `[data-font="gabarito"] { --font-body: var(--font-gabarito); }` and `[data-font="lexend"] { --font-body: var(--font-lexend); }`.
4. **No-flash theme script:** it must run before paint, so it's `is:inline` (unprocessed) in `<head>`. It re-applies on `astro:after-swap`, because ClientRouter swaps in a new `<html>` without re-running it.

   ```astro
   <script is:inline>
     const apply = () => {
       const root = document.documentElement;
       root.dataset.theme = localStorage.getItem('theme') ?? (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
       root.dataset.font = localStorage.getItem('font') ?? 'gabarito';
     };
     apply();
     document.addEventListener('astro:after-swap', apply);
   </script>
   ```

### 6.6 View transitions are built in

Astro ships view transitions, so there's no library to add.
- **Router:** put `<ClientRouter />` (from `astro:transitions`) in `Base.astro`'s `<head>`. Every internal link becomes an animated, SPA-style navigation, with graceful fallback in browsers that lack the native API.
- **Morph the "see all" title:** give the section heading the same `transition:name` on both pages, e.g. `transition:name="title-projects"` on the home section title and on `/projects`'s `<h1>`. The same goes for each card (`transition:name={`project-${id}`}`) so cards fly into place. Each name can appear only once per page.
- **Keep the nav alive:** `transition:persist` on the nav (and later the cursors island) so its state and sockets survive navigation.
- **Animations:** `transition:animate` takes `fade` (default), `slide`, `none` or `initial`, or a custom one via `fade({ duration: '0.4s' })`.
- **Scripts:**
  - Bundled `<script>` tags run **once**, so put per-page setup in `document.addEventListener('astro:page-load', ...)`, which fires on first load and after every navigation.
  - Use `astro:after-swap` for anything that must happen before paint.
  - `data-astro-rerun` makes an inline script re-run on every navigation.
- **Lifecycle order:** `astro:before-preparation`, `astro:after-preparation`, `astro:before-swap`, `astro:after-swap`, `astro:page-load`.
- **Reduced motion:** honour it with `@media (prefers-reduced-motion: reduce)`.

### 6.7 The navbar

Build it in this order, getting each step working before starting the next.

1. **`Nav.astro` (static, no JS yet):** `<header><nav>` with the logo link, the section links and the pencil button.
   - Keep the links in `src/data/nav.ts`: `[{ label: 'Work', href: '/#work' }, …]`. Using `/#...` rather than `#...` makes them work from any page.
   - Smooth scrolling: `html { scroll-behavior: smooth }`, with `scroll-margin-top` on sections equal to the nav height.
   - Sticky: `position: sticky; top: 0`. For the "scrolled" look, a small script in `Nav.astro` toggles a class on scroll, set up inside `astro:page-load`.
2. **Persist it:** in `Base.astro`, `<Nav transition:persist />`.
3. **Theme panel (`ThemePanel.tsx`, `client:idle`):**
   - Use the native popover: `<button popovertarget="theme-panel" aria-label="Customise appearance">` plus `<div id="theme-panel" popover>`. That gives outside-click and Escape handling for free.
   - Theme swatches are radio inputs inside a `<fieldset>`, and so are the font cards.
   - On change, set `document.documentElement.dataset.theme` or `.font` and `localStorage`.
   - Read the initial values from `document.documentElement.dataset`, not `localStorage`, so the island agrees with what the inline script already applied.
4. **Camera logo (`CameraLogo.tsx`, `client:load`):** an SVG or CSS camera with a lens and iris.
   - On `pointermove`, aim the iris at the cursor, scaled by distance and clamped to a few px; ease it each frame with `requestAnimationFrame`.
   - On `mouseleave` of the document, slowly pan back and forth.
   - Leave it still for `prefers-reduced-motion` and on touch devices.
5. **Camera tooltip and panel (later, after the presence prototype):**
   - Visit telemetry goes in `src/lib/telemetry.ts`: start time, cursor distance, last position, and a visit count kept in `localStorage`, counted once per session.
   - Live values go in a nanostore (`pnpm add nanostores @nanostores/react`), so the cursors island can share them.
   - "Disable camera" saves the choice to `localStorage`, stops the tracking and blanks the stats.

Check before moving on:
- Reloading in each theme shows no flash.
- Keyboard only (Tab, Enter, Escape) can reach and work everything.
- The nav doesn't re-render or flicker between pages.

### 6.8 Astro 7 gotchas (from the upgrade guides)

- **Stricter compiler:** the Rust compiler is the default. Unclosed tags are errors, and invalid nesting (e.g. a `<div>` inside a `<p>`) is no longer silently fixed.
- **Whitespace:** `compressHTML` defaults to `'jsx'`, so whitespace between inline elements disappears. Write `{" "}` where you need a space, or set `compressHTML: true`.
- **Zod 4:** import `z` from `astro/zod`, not `astro:content`. `z.string().email()` is now `z.email()`.
- **Content collections:** the config lives at `src/content.config.ts`, and every collection needs a loader (`glob()` or `file()` from `astro/loaders`).
- **Removed APIs:** `Astro.glob()` is gone (use `import.meta.glob`), and so is `<ViewTransitions />` (use `<ClientRouter />`).
- **Markdown:** the default processor is now Sätteri. Remark and rehype plugins need extra setup, so check the docs before adding any.

## Later: lnk.vanaj.io

Replaces the `mcow.ml` URL shortener (repo `vanajmoorthy/mcow.ml`, an Express app, currently at m.vanaj.io). Keep it a separate repo on its own subdomain; a Cloudflare Worker with KV or D1 suits it. It's independent of this site.

