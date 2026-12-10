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

1. Setup: create the `v4` and `next` branches, turn on branch deploys.
2. Archive: rename v4 → v3, fix base paths and service workers, deploy the `v4` branch as its own Netlify site, check `/v1`–`/v4` on the current production site.
3. Astro skeleton: tokens and themes, layout, nav, content collections, static sections from the design.
4. List pages and view transitions.
5. Interactive parts: Last.fm, eye, theme panel.
6. Prototypes for the risky integrations: shared-album photos, Notes export, playhtml cursors.
7. Media: Behance export to R2, then the Art section; Music carousel.
8. Snake, polish, cutover (service worker kill switch, rotate the Last.fm key).

## Later: lnk.vanaj.io

Replaces the `mcow.ml` URL shortener (repo `vanajmoorthy/mcow.ml`, an Express app, currently at m.vanaj.io). Keep it a separate repo on its own subdomain; a Cloudflare Worker with KV or D1 suits it. It's independent of this site.

