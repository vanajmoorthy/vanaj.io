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
- Themes: light, dark, cream, navy, sage, each a `[data-theme]` block of CSS variables.
- Fonts: Gabarito (default) and Lexend ("easier reading"), self-hosted.
- The choice is saved in `localStorage` and applied by a blocking inline `<head>` script before first paint, so there's no flash. With nothing saved, fall back to `prefers-color-scheme`.

### Nav eye (logo)
- The pupil follows the cursor, updated once per animation frame.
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

Written so you can do this yourself. Versions checked 2026-12-10: `astro` 7.5.0, `create-astro` 5.3.3, `@astrojs/react` 7.1.10. Astro moves fast, so check https://docs.astro.build when an API here doesn't match.

### 6.1 Node

Astro 7 needs **Node ≥ 22.23.4**; your fnm default is 22.13.1. Use Node 24 (LTS):

```sh
fnm install 24 && fnm default 24
cd ~/Desktop/github/vanaj.io-new
echo "24" > .node-version     # fnm --use-on-cd picks this up
```

In `netlify.toml`, set `NODE_VERSION = "24"` (step 6.3).

### 6.2 Clear out the Vue site (on `next` only)

`vanaj.io-new` is a git worktree on `next`; `vanaj.io` is `master`. Never do this in `vanaj.io`.

```sh
cd ~/Desktop/github/vanaj.io-new
git switch next      # double-check you're on next
git rm -r --quiet src public functions redirects package.json package-lock.json .eslintrc.js
rm -rf node_modules dist functions-build
git commit -m "Remove Vue site (archived on the v4 branch)"
```

Keep `LICENSE`, `README.md`, `.gitignore`, `netlify.toml` and `docs/`.

Bring back `redirects/apps.json` later (`git show master:redirects/apps.json`): it becomes the typed apps data file.

### 6.3 Scaffold Astro

`create-astro` wants an empty folder, so scaffold into a temporary one and move the files across:

```sh
cd ~/Desktop/github
npm create astro@latest astro-tmp -- --template minimal --no-install --no-git --skip-houston
rsync -a --exclude .git astro-tmp/ vanaj.io-new/ && rm -rf astro-tmp
cd vanaj.io-new
npm install
npx astro add react          # React islands; answer yes to the prompts
npm run dev                  # http://localhost:4321
```

Then:
- Merge `.gitignore` if the template's overwrote yours (keep `node_modules`, `dist`, `.astro`, `.env`).
- **No Netlify adapter.** The site is static, and Netlify Functions live in `netlify/functions/`, independent of Astro.
- Replace `netlify.toml` with:

  ```toml
  [build]
    command = "npm run build"
    publish = "dist"
    functions = "netlify/functions"

  [build.environment]
    NODE_VERSION = "24"
  ```

- Commit, then push `next`. The preview deploys to `next--vanajmoorthy.netlify.app`; production is unaffected.

### 6.4 Folders to create

```
src/
  styles/tokens.css        CSS variables per theme
  styles/global.css        reset, base type, imports tokens
  layouts/Base.astro       <html>, head, theme script, <ClientRouter />, <Nav />, <slot />
  components/ui/           small reusable pieces (IconButton, Popover, Pill)
  components/nav/          Nav.astro, Logo (eye), ThemePanel
  pages/index.astro        uses Base
```

Path aliases: in `tsconfig.json` set `"compilerOptions": { "baseUrl": ".", "paths": { "@/*": ["src/*"] } }` so imports read `@/components/...`.

### 6.5 Themes and fonts first (the nav depends on them)

1. **`tokens.css`:** one block per theme. Components only ever use the variables, never raw colours.

   ```css
   :root, [data-theme="light"] { --bg: #f7f4f5; --fg: #1b1b1b; --muted: #8a8a8a; --surface: #fff; --border: #e6e2e3; --accent: #1da7ea; }
   [data-theme="dark"]  { --bg: #161616; --fg: #f2f2f2; /* … */ }
   [data-theme="cream"] { /* … */ }
   [data-theme="navy"]  { /* … */ }
   [data-theme="sage"]  { /* … */ }
   [data-font="gabarito"] { --font-body: "Gabarito", system-ui, sans-serif; }
   [data-font="lexend"]   { --font-body: "Lexend", system-ui, sans-serif; }
   ```

   Take the exact colours from the Figma / Claude Design file.

2. **Fonts:** self-host Gabarito and Lexend. Either use Astro's built-in Fonts API (check the docs for its current config), or `npm i @fontsource-variable/gabarito @fontsource-variable/lexend` and import both in `global.css`.

3. **No-flash theme script:** in `Base.astro`'s `<head>`, a blocking inline script that runs before paint:

   ```astro
   <script is:inline>
     const apply = () => {
       const t = localStorage.getItem('theme') ?? (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
       const f = localStorage.getItem('font') ?? 'gabarito';
       document.documentElement.dataset.theme = t;
       document.documentElement.dataset.font = f;
     };
     apply();
     document.addEventListener('astro:after-swap', apply); // re-apply after view-transition navigations
   </script>
   ```

4. **View transitions:** add `<ClientRouter />` (from `astro:transitions`) to `<head>` now, so the nav can be persisted across pages from the start.

### 6.6 The navbar

What the design shows:
- **Left:** the eye logo plus "vanaj.io".
- **Right:** section links (Projects, Sketches, Art, Recipes…) and a pencil button that opens the theme/font panel.

Build it in this order, getting each step working before starting the next.

1. **`Nav.astro` (static, no JS):** a `<header><nav>` with the logo link to `/` and a `<ul>` of links.
   - Keep the links in one array, e.g. `src/data/nav.ts`: `[{ label: 'Projects', href: '/projects' }, …]`, so the footer can reuse it.
   - Mark the current page with `aria-current="page"`: compare against `Astro.url.pathname`.
   - On narrow screens, hide the links or let them scroll horizontally; the design is a single centred column.
2. **Persist it:** in `Base.astro`, render `<Nav transition:persist />` so it doesn't re-render or flash between pages.
3. **Theme panel (`ThemePanel.tsx`, React island):**
   - Render it with `client:idle`. It's a button plus a popover:
     - five theme swatches (radio-group semantics: `role="radiogroup"`, or real radio inputs)
     - the theme name under them
     - two font cards
   - On change, set `document.documentElement.dataset.theme` and `localStorage`.
   - Read the initial value from `document.documentElement.dataset` (the inline script already set it), not from `localStorage` directly, so the island and the page always agree.
   - Close on Escape and on outside click, and move focus into the panel when it opens. The HTML `popover` attribute gives you outside-click and Escape for free: `<button popovertarget="theme-panel">` plus `<div id="theme-panel" popover>`.
4. **Eye logo (`Eye.tsx`, React island, `client:load`):**
   - An SVG with an iris circle and a pupil circle.
   - On `pointermove` (on `window`), work out the angle from the eye's centre to the cursor, and move the pupil along it by at most about 30% of the iris radius. Throttle with `requestAnimationFrame`.
   - Skip the movement when `prefers-reduced-motion` is set, and leave the pupil centred on touch devices.
5. **Eye popover (after the presence prototype):**
   - Clicking the eye opens a popover with: cursor position, distance travelled, time on page, times visited, visitors online, and the "Disable camera" toggle.
   - Put the live numbers in a nanostore (`npm i nanostores @nanostores/react`), so the cursors island can share them later.
   - "Disable camera" saves `localStorage.eye = 'off'` and hides the eye, the stats and the cursors.

Check before moving on:
- Reloading in every theme shows no flash.
- Keyboard only (Tab, Enter, Escape) can reach and work everything.
- The nav doesn't flicker when navigating between pages.

## Later: lnk.vanaj.io

Replaces the `mcow.ml` URL shortener (repo `vanajmoorthy/mcow.ml`, an Express app, currently at m.vanaj.io). Keep it a separate repo on its own subdomain; a Cloudflare Worker with KV or D1 suits it. It's independent of this site.

