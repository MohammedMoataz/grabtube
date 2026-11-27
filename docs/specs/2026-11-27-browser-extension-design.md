# GrabTube Browser Extension — MVP Design

**Date**: 2026-11-27 (revised 2026-11-28) · **Status**: Final draft, awaiting approval · **Lives in**: `grabtube` umbrella repo

## 1. Intent

A Chrome extension version of GrabTube. It runs in Chrome's **side panel**. The user pastes a
YouTube link, sees how it can be downloaded (MP4 at each available quality up to 1080p, or MP3
with embedded metadata), and downloads it. **Pasting a URL is the default flow.** Reading the
active tab's URL to skip the paste step is an **enhancement** layered on top.

**Who it's for**: the owner and a few friends. Installed with "Load unpacked" in Chrome. Not
published to any store.

**Why an extension**: downloading from the page you're already on, without opening the website.

## 2. Goals, non-goals, anti-goals

**Goals (MVP)**
- G1. The side panel accepts a URL, resolves it through the existing extraction service, and
  shows a preview: thumbnail, title, author, duration.
- G2. Choose MP4 (quality list ≤1080p) or MP3 (shows the metadata to be embedded), then download.
  The file is saved through Chrome's download manager with the server's filename.
- G3. Playlists: list the items, download all of them as one ZIP with per-item and overall
  progress, and allow cancel. This is the same behavior as the website.
- G4. Enhancement: while the panel is open, if the active tab is a YouTube video or playlist,
  fill in its URL and resolve it automatically. Switching tabs updates the panel, unless a
  download is running.
- G5. A settings page holding the backend address (default `http://localhost:8080`), with a
  "Test connection" button that calls `GET /health`.
- G6. The backend can be reached by friends through a Cloudflare quick tunnel, set up the same
  way as JARVIS.

**Non-goals (MVP)**
- Sites other than YouTube. The extension blocks non-YouTube links in **one place**
  (`classifyLink`). See §9 Future work, item B.
- Firefox, Edge, and Chrome Web Store publishing. The store policy bans YouTube downloaders, so
  the store is not an option anyway.
- Quality above 1080p. Accounts, history, or a download queue across sessions.
- Buttons injected into youtube.com pages. No content scripts.
- An access key for the backend. See §6.

**Anti-goals** (would count as failure even if it technically works)
- Changes that break the existing website or its tests.
- Changes to the extraction-service HTTP contract.
- Asking for site access beyond what the extension needs (no `<all_urls>` content scripts).

## 3. Repos and layout

The owner decided this: an umbrella repo plus git submodules. The old repos stay untouched as
independent repos, with no rename and no archive.

```
E:\Work\grabtube\                       umbrella repo  → github.com/MohammedMoataz/grabtube (new, public)
  .gitmodules
  README.md                             how the parts fit, clone with --recurse-submodules
  docs/specs/2026-11-27-browser-extension-design.md   (this file)
  youtube-downloader/                   submodule → MohammedMoataz/youtube-downloader (existing)
  grabtube-extraction-service/          submodule → MohammedMoataz/grabtube-extraction-service (existing)
  grabtube-extension/                   submodule → MohammedMoataz/grabtube-extension (new, public)
```

- The existing clones are already at `E:\Work\grabtube\<name>` (moved 2026-11-27).
  `git submodule add <url> <name>` adopts an existing clone in place, so nothing is re-cloned and
  local `.venv` and `.env` files are kept.
- The submodule folder names stay as they are, so the web repo's
  `docker-compose.yml` path `../grabtube-extraction-service` keeps working.
- The new repos match the old ones: public, default branch `main`.
- **Publishing (owner decision, 2026-11-28)**:
  - The builder creates `grabtube` and `grabtube-extension` with `gh`, both public.
  - Changes to the existing repos go in as **PRs**, matching their history: the web
    `createApi` refactor and the extractor's compose service + README.
  - The umbrella pins each submodule to the merged commit, not to a branch commit.

## 4. Approaches considered

| | Approach | Trade-off | Decision |
|---|---|---|---|
| A | New extension built with Vite + TS, no framework, Chrome side panel | Fewest new tools; reload manually during development | **Chosen** |
| B | Same, using the WXT framework | Auto-reload and easy Firefox later, but adds a framework to learn and update | Rejected: Chrome-only, friends-only |
| C | Extension shares the web's code directly instead of copying | No drift, but couples the extension to the web repo | **Chosen together with A** (shared through the umbrella, §5.2) |
| — | Popup instead of side panel | A popup closes when the user clicks away, which stops progress polling | Rejected |
| — | Monorepo merge (`apps/*`) | One history, but needs repo rename/archive and CI path rewrites | Rejected by owner in favor of submodules |

## 5. Design

### 5.1 Extension (`grabtube-extension`, new)

**Stack**: Vite + TypeScript, plain DOM (same style as the web's `downloader.ts` island),
Vitest for unit tests. Running `npm run build` produces `dist/`, which the user loads unpacked.

**Manifest (MV3)**
```json
{
  "manifest_version": 3,
  "name": "GrabTube",
  "version": "0.1.0",
  "action": { "default_title": "GrabTube" },
  "side_panel": { "default_path": "sidepanel.html" },
  "options_page": "options.html",
  "background": { "service_worker": "background.js", "type": "module" },
  "permissions": ["sidePanel", "storage", "downloads", "tabs"],
  "host_permissions": ["http://localhost/*", "http://127.0.0.1/*", "https://*.trycloudflare.com/*"],
  "optional_host_permissions": ["http://*/*", "https://*/*"]
}
```
- `tabs` is needed only for G4, which reads the active tab's URL and watches tab switches. It is
  acceptable because installs are unpacked and friends-only.
- `host_permissions` on the backend origin let Chrome skip CORS for fetches made from extension
  pages. **No backend CORS change is needed.**
- If the user saves a backend address that `host_permissions` don't cover, the settings page
  asks for that origin at runtime with `chrome.permissions.request` before saving.

**Service worker (`background.ts`)**: only
`chrome.sidePanel.setPanelBehavior({ openPanelOnActionClick: true })`. It does no polling and
holds no state. The panel owns the flow.

**Side panel (`sidepanel.html` + `sidepanel.ts`)** has four states, all in one view:
```
┌ GrabTube ─────────── ⚙ ┐
│ [ paste YouTube link ][Go]│  ← always visible, focused on open
│ ┌thumb┐ Title             │  ← preview (video) or playlist title + count + list
│ └─────┘ Author · 3:12     │
│ (•) MP4  ( ) MP3          │
│ Quality [1080p ▾]         │  ← or MP3 metadata confirmation
│ [ Download ]              │
│ ▓▓▓▓▓▓░░░ 62%  [Cancel]   │  ← progress, per-item rows for playlists
└───────────────────────────┘
```
- The flow is the web's: `classifyLink` → `resolve` → render → `createJob` → poll `getJob` every
  1 s → completed → `chrome.downloads.download({ url: api.fileUrl(jobId) })`. Chrome uses the
  server's `Content-Disposition` filename. The download is started by the panel, which counts as
  an extension page, so no `a.click()` workaround is needed.
- Errors use the existing `ApiError` messages. Retry re-resolves the URL that is still in the
  input field.
- **Resume after closing the panel**: on `createJob`, store `{ jobId, url }` in
  `chrome.storage.session` under the key `job:<windowId>`. Chrome gives each window its own
  panel, so each window has at most one running download. A panel resumes only its own window's
  job, and only that panel calls `chrome.downloads.download`, so a file is never saved twice.
  When the panel opens with a stored job, poll it again, and clear it on a terminal state. The backend keeps results for 30 minutes (`GT_RETENTION_MINUTES`), so a
  `result_expired` error is shown with its own message.
- **No backend configured / unreachable**: show "Set your GrabTube server in Settings" with a
  link to the settings page.

**URL that is both a video and a playlist** (`watch?v=X&list=Y`, which is very common on YouTube,
including auto-generated "Mix" lists `list=RD…`): `classifyLink` currently returns `playlist` for
these. The extension shows a two-choice toggle, **"This video" (default) / "Whole playlist"**, and
resolves `https://www.youtube.com/watch?v=X` for the video choice. Mix lists (`list` starting with
`RD`) are offered as "This video" only, because they are endless and auto-generated. This logic
lives in the extension and the web's `classifyLink` is not changed.
<!-- builder call: helper `videoUrlFor(link)` in the extension; web behavior untouched. -->

**Active-tab enhancement (G4)**
- When the panel opens, it reads the active tab's URL with
  `chrome.tabs.query({ active: true, currentWindow: true })`. If `classifyLink` says it is
  YouTube, the panel fills the input and resolves automatically. Otherwise the input is empty and
  focused, which is the default flow.
- It listens to `chrome.tabs.onActivated` and to `chrome.tabs.onUpdated` (changes to `url` only,
  because YouTube is a single-page app and in-page navigations change the URL). It re-resolves
  only if the URL's video or playlist id changed **and** no download is running.
- The user can always overwrite the input. A user-typed URL is never replaced by tab tracking
  until the user clicks into another tab.

**Settings (`options.html` + `options.ts`)**
- One field, `backendUrl` (default `http://localhost:8080`), with the trailing slash removed and
  stored in `chrome.storage.sync`.
- "Test connection" calls `GET {backendUrl}/health` and shows OK or the error.
- A help line: "Running locally? `docker compose up` in grabtube-extraction-service. Using a
  friend's server? Paste the trycloudflare link they sent you."

**Tests (Vitest)**
- `videoUrlFor` / choice logic: video-only, playlist-only, video+playlist, Mix `RD…`, and
  non-YouTube links.
- Normalizing the settings URL (trailing slash, missing scheme → rejected).
- Resume: a stored job is picked up on init and cleared on a terminal state, using faked
  `chrome.storage`.
- Chrome APIs are faked with small hand-written stubs, not a mocking library.

### 5.2 Shared code (web repo change, small)

The extension imports the web's pure modules through a Vite alias, with no copies:

- `grabtube-extension/vite.config.ts`: `resolve.alias['@web'] = '../youtube-downloader/src'`.
  This means the extension **builds only inside the umbrella checkout**, which the README states
  (clone with `--recurse-submodules`).
- Imported: `@web/islands/link-utils.ts`, `@web/lib/types.ts`, `@web/islands/api-client.ts`.

**The one web change**: `api-client.ts` reads its base URL from `config.ts`, which uses Astro's
`import.meta.env`, so it can't be used with a runtime base URL. The refactor:
```ts
export function createApi(getBase: () => string) { /* existing body; request() uses getBase() */ }
export const api = createApi(() => config.downloaderApiBase);   // web unchanged
```
- `getBase` is a function so the extension can pass the value from storage, which the user can
  change while the panel is open.
- `api-client.ts` must not import `config.ts` at module top level in a way that throws in the
  extension. `config.ts` throws in DEV when `PUBLIC_DOWNLOADER_API` is unset. Either move the
  `api` const into a separate `api.ts` that imports config, or make `config.ts` lazy.
  <!-- builder call: prefer moving `api` to `src/islands/api.ts`; update `downloader.ts` and the test import. -->
- The web's existing unit tests (`tests/unit/api-client.test.ts`) must still pass. Add one test
  for `createApi` with a custom base.
- The submodule pin in the umbrella moves to the web commit that contains this refactor.

### 5.3 Backend (`grabtube-extraction-service`, small)

No HTTP contract change and no code change. The only changes are in compose and docs:
- Add to `docker-compose.yml`:
  ```yaml
  cloudflared-quick:
    profiles: [quick]
    image: cloudflare/cloudflared:2026.10.1
    command: tunnel --no-autoupdate --url http://extractor:8080
    depends_on: [extractor]
  ```
- README "Share with friends" section:
  `docker compose --profile quick up -d`, then
  `docker compose logs cloudflared-quick | Select-String trycloudflare.com` (PowerShell) to get the
  address. Ignore `api.trycloudflare.com`, and take the newest line. Send the link to friends and
  they paste it into the extension's settings. The address changes on every restart of the tunnel.
- Rate limiting (`client_ip`) already reads `X-Forwarded-For`, which cloudflared sets, so each
  friend is limited separately.

### 5.4 Umbrella (`grabtube`, new)
- `README.md`: what each part is, how to clone (`--recurse-submodules`), how to run locally
  (backend `docker compose up` → extension `npm i && npm run build` → load
  `grabtube-extension/dist` unpacked), and how to share with the tunnel.
- `.gitignore` only. No CI in the umbrella. Each sub-repo keeps its own CI.
- The extension repo gets CI later if it's wanted (§9).

## 6. Security and abuse
- **No access key in the MVP** (owner's call, accepted trade-off). The protection is that the
  quick-tunnel address is random and shared privately. Quick tunnels use a wildcard certificate,
  so individual hostnames don't show up in public certificate logs. The existing per-IP rate
  limits (30 resolves/min, 10 jobs/min) still apply.
- If a stranger starts using the server, the next step is a shared key header checked by the
  backend and stored in the extension's settings. That is out of MVP scope.
- Downloads run from the host's home connection, so YouTube's bot checks apply to that IP. The
  existing `GT_COOKIES_FILE` / `GT_PROXY_URL` settings are the fallback.
- The extension renders titles with `textContent` only, never `innerHTML` with server data. The
  web code already does this; keep it.

## 7. Constraints
- Chrome desktop with side-panel support (Chrome 116+).
- Windows dev machine: run npm from PowerShell, following the user's rules for this environment.
- The backend contract (`specs/001-extraction-service/contracts/extraction-service.md`) is
  frozen for this work.
- After the move, the extractor's `.venv` editable install was re-pointed and its 37 tests pass.
  The web has no `node_modules` yet, so it needs `npm ci` before its tests can run.

## 8. Acceptance (the MVP is done when)

**Who runs the checks (owner decision, 2026-11-28)**: the builder runs all of them.
- Automated checks run in all three repos.
- Checks 2–6 are run by driving the owner's Chrome with the claude-in-chrome tools, using real
  YouTube downloads from the owner's connection. The owner accepted the risk of YouTube's bot
  checks.
- Chrome blocks automation on `chrome://extensions`. If "Load unpacked" can't be automated, the
  builder asks the owner to do that single click once and continues from there.
- For check 7, the builder confirms the tunnel address answers `/health` and that a full
  download works through it, from the same browser. A real second machine is optional.
- Each check is recorded with evidence: a screenshot, the saved file's name and size, or
  command output.
1. `git clone --recurse-submodules github.com/MohammedMoataz/grabtube` produces all three apps;
   the extension builds; `dist/` loads unpacked with no manifest errors.
2. With the backend on localhost: paste a YouTube video URL → preview → MP4 720p → file saved by
   Chrome with the correct name and plays. Same for MP3, with title, artist and cover visible in
   a player.
3. Playlist URL → item list → MP3 → ZIP saved. Cancel works mid-batch.
4. `watch?v=X&list=Y` defaults to "This video". A Mix list offers no playlist option.
5. With the panel open on a YouTube watch page, the URL fills in and resolves without typing.
   Switching to a non-YouTube tab leaves the input empty and focused.
6. Closing the panel mid-download and reopening it resumes progress and still saves the file.
7. The backend started with `--profile quick` is reachable through the trycloudflare link from
   another machine whose extension settings point at it.
8. Web unit tests are green after the `createApi` refactor. Extension unit tests are green.
   Backend tests are unchanged and green.

## 9. Future work
- **B — any site yt-dlp supports**: jobs carry the original URL instead of a YouTube id. This
  means a contract change (`POST /jobs` gets an optional `url`), changes in
  `job_manager.py:43,47` and `ytdlp_backend.py:129`, and a review of the quality and format rules
  for each site. On the extension side, the YouTube block in `classifyLink` is removed.
- Publishing the tunnel address automatically (JARVIS `publish-tunnel.mjs` style), or a named
  tunnel for a stable address.
- A shared access key (§6).
- Extension CI (lint + vitest + build) and Firefox support.

## 10. Calls made (not decided by the owner — check these)
- Side panel instead of popup (§4).
- One running download per window, stored under the key `job:<windowId>` (§5.1).
- Playlists are included in the MVP because they reuse the same API (G3).
- `watch?v&list` defaults to "This video"; Mix lists are video only (§5.1).
- Tab tracking never replaces a URL the user typed and never interrupts a running download (§5.1).
- `createApi(getBase)` refactor in the web repo instead of copying code (§5.2).
- The tunnel address is found with a log one-liner, not a script (§5.3).
- New repos are public, matching the existing ones.
