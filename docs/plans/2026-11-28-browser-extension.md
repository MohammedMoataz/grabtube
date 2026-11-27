# GrabTube Browser Extension — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Chrome side-panel extension that downloads YouTube videos/playlists as MP4 (≤1080p) or MP3 through the existing GrabTube extraction service. The repos are gathered in a `grabtube` umbrella repo of submodules.

**Architecture:** The new `grabtube-extension` repo is a Vite + TS MV3 extension. It imports the website's pure modules (`link-utils`, `types`, `api-client`) through an `@web` alias that points at the sibling submodule. The website gets one refactor so its API client takes the base URL at runtime. The backend gets only a Cloudflare quick-tunnel compose service.

**Tech Stack:** Chrome MV3 (`sidePanel`, `storage`, `downloads`, `tabs`), Vite 6, TypeScript 5.7, Vitest 3, `@types/chrome`. The existing Astro web app, FastAPI extractor, and `cloudflare/cloudflared:2026.10.1`.

**Spec:** `docs/specs/2026-11-27-browser-extension-design.md` (read it first; §n references below point there)

## Global Constraints

- Umbrella root: `E:\Work\grabtube` (git repo). Submodule folders are `youtube-downloader/`, `grabtube-extraction-service/`, `grabtube-extension/`. Folder names are fixed.
- New GitHub repos: `MohammedMoataz/grabtube` and `MohammedMoataz/grabtube-extension`, **public**, default branch `main`.
- Changes to `youtube-downloader` and `grabtube-extraction-service` go through **PRs**: wait for green CI, then merge with `gh pr merge --merge --delete-branch`. Never push to their `main` directly.
- The extraction-service HTTP contract is frozen. No backend code change.
- The web app's behavior and its unit/e2e/a11y tests must stay green.
- Chrome 116+. Manifest exactly as in spec §5.1 (permissions `sidePanel`, `storage`, `downloads`, `tabs`; host perms `http://localhost/*`, `http://127.0.0.1/*`, `https://*.trycloudflare.com/*`; optional `http://*/*`, `https://*/*`).
- Default backend `http://localhost:8080`, stored in `chrome.storage.sync` key `backendUrl`.
- Running job stored in `chrome.storage.session` key `job:<windowId>` as `{ jobId, url }`.
- Poll interval 1000 ms. Playlist warning threshold 25 items (same as the web).
- Server data goes into the DOM with `textContent` / `setAttribute` only, never `innerHTML`.
- Windows: run npm/git/gh from **PowerShell** (5.1: no `&&`; use `;` + `if ($?)`).
- Commits end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. PR bodies end with `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
- No hard-coded absolute device paths in code or config. Derive paths with `import.meta.url` / relative paths.

## Review Focus

1. **Rapid tab switches / YouTube in-page navigation**: a slow, older resolve must never overwrite a newer one. Test `createLatest` in Task 8.
2. **CORS preflight**: if Chrome sends `OPTIONS` from `chrome-extension://…`, Starlette's `CORSMiddleware` answers 400 and every call fails. Check in Task 11 step 2. The fallback is described there.
3. **Settings input forms**: `localhost:8080` (no scheme), a trailing `/`, `ftp://x`, a trycloudflare URL with a path, and empty text must each normalize or be rejected. Tests in Task 6.
4. **Resume after the 30-min retention window**: the server answers `not_found` (404) or `result_expired` (410). The user must see "This download expired. Start it again." instead of a raw error. Test `isExpired` in Task 7.
5. **YouTube URL shapes**: `youtu.be/ID?list=…`, `shorts/ID`, `music.youtube.com`, `watch?v=…&list=…&index=3&t=42s`, `playlist?list=RD…` (Mix with no video). Tests in Task 5.

---

### Task 1: Umbrella repo (local)

**Files:**
- Create: `E:\Work\grabtube\.gitignore`, `E:\Work\grabtube\README.md` (one-paragraph stub; Task 10 completes it)
- Existing: `docs/specs/2026-11-27-browser-extension-design.md`, `docs/plans/2026-11-28-browser-extension.md`

- [ ] **Step 1:** `cd E:\Work\grabtube; git init -b main`
- [ ] **Step 2:** Adopt the existing clones in place (no re-clone; keeps `.venv`/`.env`):
  `git submodule add https://github.com/MohammedMoataz/youtube-downloader.git youtube-downloader`
  `git submodule add https://github.com/MohammedMoataz/grabtube-extraction-service.git grabtube-extraction-service`
  Expected: "Adding existing repo at '…' to the index" for each.
- [ ] **Step 3:** `.gitignore` contains `node_modules/` and `.DS_Store`.
- [ ] **Step 4:** Verify: `git submodule status` lists both folders with their current `main` SHAs (`114f4f8…`, `f93f6ef…`).
- [ ] **Step 5:** Commit `chore: umbrella repo with web + extractor submodules, extension spec and plan`.

### Task 2: Web — `createApi(getBase)` refactor (PR to `youtube-downloader`)

**Files:**
- Modify: `youtube-downloader/src/islands/api-client.ts` (drop the `config` import; export `createApi`)
- Create: `youtube-downloader/src/islands/api.ts`
- Modify: `youtube-downloader/src/islands/downloader.ts:6` (import `api` from `./api`)
- Modify: `youtube-downloader/tests/unit/api-client.test.ts` (import `api` from `../../src/islands/api`; add tests)

**Interfaces:**
- Produces: `export function createApi(getBase: () => string): { resolve(url: string, signal?: AbortSignal): Promise<ResolveResult>; createJob(req: DownloadRequest): Promise<{ jobId: string; status: string }>; getJob(jobId: string): Promise<DownloadJob>; cancelJob(jobId: string): Promise<DownloadJob>; fileUrl(jobId: string): string }`
- Produces: `export class ApiError` (unchanged, still from `api-client.ts`). `ApiError.code === 'no_config'` when `getBase()` returns `''`.
- Produces: `src/islands/api.ts`: `export const api = createApi(() => config.downloaderApiBase)`

- [ ] **Step 1:** `cd youtube-downloader; git checkout -b feat/api-client-factory; npm ci`
- [ ] **Step 2: Failing tests** in `api-client.test.ts`:
  ```ts
  it('createApi uses the base from getBase at call time', async () => {
    mockFetchOnce(200, { kind: 'video', item: { id: 'abc12345', title: 'T', author: 'A', thumbnailUrl: 'x', durationSeconds: 1, audioAvailable: true, qualities: [] } });
    let base = 'http://one:1';
    const client = createApi(() => base);
    base = 'http://two:2';
    await client.resolve('https://youtu.be/abc12345');
    expect((globalThis.fetch as any).mock.calls[0][0]).toBe('http://two:2/resolve');
    expect(client.fileUrl('j 1')).toBe('http://two:2/jobs/j%201/file');
  });
  it('createApi with empty base rejects with no_config', async () => {
    await expect(createApi(() => '').resolve('x')).rejects.toMatchObject({ code: 'no_config' });
  });
  ```
- [ ] **Step 3:** `npx vitest run`. Expected: FAIL (`createApi` not exported).
- [ ] **Step 4:** Implement. `request()` takes the base from `getBase()` on every call. `api-client.ts` has **no** import of `../lib/config` (the extension must be able to import it without Astro env).
- [ ] **Step 5:** `npx vitest run` passes. `npm run lint` passes. `npm run build` passes. `npx playwright install chromium; npm run test:e2e; npm run test:a11y` pass.
- [ ] **Step 6:** Commit `refactor(api): createApi(getBase) factory so other clients can supply the base URL`, push, `gh pr create` (body: why = browser extension reuse, link to umbrella spec name), `gh pr checks --watch`, then `gh pr merge --merge --delete-branch`. `git checkout main; git pull`.

### Task 3: Extractor — Cloudflare quick tunnel (PR to `grabtube-extraction-service`)

**Files:**
- Modify: `grabtube-extraction-service/docker-compose.yml` (add the service from spec §5.3 verbatim)
- Modify: `grabtube-extraction-service/README.md` (new "Share with friends (Cloudflare quick tunnel)" section, copy per spec §5.3)

- [ ] **Step 1:** `git checkout -b chore/quick-tunnel`. Add the `cloudflared-quick` service (`profiles: [quick]`, image `cloudflare/cloudflared:2026.10.1`, `command: tunnel --no-autoupdate --url http://extractor:8080`, `depends_on: [extractor]`).
- [ ] **Step 2:** Verify:
  - `docker compose config --services` prints only `extractor`.
  - `docker compose --profile quick config --services` prints `extractor` and `cloudflared-quick`.
- [ ] **Step 3:** The README section shows the commands `docker compose --profile quick up -d --build` and `docker compose logs cloudflared-quick | Select-String trycloudflare.com`, with the notes "ignore `api.trycloudflare.com`, take the newest line" and "address changes on every restart".
- [ ] **Step 4:** Commit `chore(compose): optional Cloudflare quick tunnel profile for sharing with friends`, then follow the PR flow from Task 2 step 6.

### Task 4: Extension scaffold + GitHub repo

**Files (all under `E:\Work\grabtube\grabtube-extension\`):**
- Create: `package.json`, `tsconfig.json`, `vite.config.ts`, `public/manifest.json`, `sidepanel.html`, `options.html`, `src/background.ts`, `src/sidepanel.ts` (stub), `src/options.ts` (stub), `src/panel.css`, `scripts/check-dist.mjs`, `.gitignore` (`node_modules/`, `dist/`), `README.md`

**Interfaces:**
- Produces: alias `@web` → `../youtube-downloader/src`, resolved with `fileURLToPath(new URL('../youtube-downloader/src', import.meta.url))`.
- Produces: build outputs `dist/sidepanel.html`, `dist/options.html`, `dist/background.js`, `dist/manifest.json`.

- [ ] **Step 1:** `package.json`: `"type": "module"`, `"private": true`. Scripts:
  - `"build": "vite build"`
  - `"check": "vite build && node scripts/check-dist.mjs"`
  - `"test": "vitest run"`
  - `"typecheck": "tsc --noEmit"`

  devDependencies: `vite@^6`, `vitest@^3`, `typescript@~5.7`, `@types/chrome`.
- [ ] **Step 2:** `vite.config.ts`:
  - `build.rollupOptions.input` = `{ sidepanel: 'sidepanel.html', options: 'options.html', background: 'src/background.ts' }`
  - `output.entryFileNames: '[name].js'`
  - `test.include: ['tests/**/*.test.ts']`
  - `test.environment: 'node'`

  `tsconfig.json`:
  - `strict`, `noEmit`, `module: ESNext`, `moduleResolution: Bundler`, `verbatimModuleSyntax`, `lib: [ES2022, DOM, DOM.Iterable]`, `types: ["chrome", "vitest/globals"]`
  - `paths: { "@web/*": ["../youtube-downloader/src/*"] }`
  - `include: ["src", "tests", "*.config.ts"]`
- [ ] **Step 3:** `public/manifest.json` exactly as spec §5.1. `src/background.ts` is one statement: `chrome.sidePanel.setPanelBehavior({ openPanelOnActionClick: true })`.
- [ ] **Step 4:** `scripts/check-dist.mjs` reads `dist/manifest.json`. It asserts that each file it references exists in `dist/`: `side_panel.default_path`, `options_page`, and `background.service_worker`. It also asserts that `manifest_version === 3`. It exits 1 with the missing name otherwise. This is the "manifest loads" gate.
- [ ] **Step 5:** `npm i; npm run check; npm run typecheck`. Expected: build OK, `check-dist: ok`, no type errors. Check that importing `@web/islands/link-utils` from `src/sidepanel.ts` compiles. This proves the alias works.
- [ ] **Step 6:** `git init -b main`, then commit `chore: scaffold GrabTube Chrome extension (MV3 side panel, Vite + TS)`.
  `gh repo create MohammedMoataz/grabtube-extension --public --source . --push --description "GrabTube Chrome side-panel extension"`.

### Task 5: Link target choice (`src/links.ts`)

**Interfaces:**
- Consumes: `classifyLink`, `extractVideoId`, `extractPlaylistId` from `@web/islands/link-utils`
- Produces:
  ```ts
  export type Target =
    | { kind: 'invalid'; reason: 'not_youtube' | 'mix_only' }
    | { kind: 'video'; videoUrl: string; key: string }
    | { kind: 'playlist'; playlistUrl: string; key: string }
    | { kind: 'both'; videoUrl: string; playlistUrl: string; key: string };
  export function chooseTarget(raw: string): Target;
  ```
  - `videoUrl` = `https://www.youtube.com/watch?v=<id>`
  - `playlistUrl` = `https://www.youtube.com/playlist?list=<id>`
  - `key` = `v:<id>|l:<id>`, with the missing part left empty, e.g. `v:abc12345|l:`

  A Mix list (`list` starts with `RD`) together with a video gives `video`. A Mix list without a video gives `invalid`/`mix_only`.

- [ ] **Step 1: Failing tests** `tests/links.test.ts`. Each case below is a separate test with a full `toEqual`:

  | Input | Expected |
  |---|---|
  | `https://www.youtube.com/watch?v=abc12345` | `video` |
  | `https://youtu.be/abc12345?list=PLxxxxxxxxxx` | `both` |
  | `https://www.youtube.com/watch?v=abc12345&list=PLxxxxxxxxxx&index=3&t=42s` | `both`; videoUrl has no `t`/`index` |
  | `https://www.youtube.com/playlist?list=PLxxxxxxxxxx` | `playlist` |
  | `https://www.youtube.com/watch?v=abc12345&list=RDabc12345xyz` | `video` |
  | `https://www.youtube.com/playlist?list=RDabc12345xyz` | `invalid`, `mix_only` |
  | `https://www.youtube.com/shorts/abc12345` | `video` |
  | `https://music.youtube.com/watch?v=abc12345` | `video` |
  | `https://vimeo.com/123` | `invalid`, `not_youtube` |
  | `''` | `invalid`, `not_youtube` |
  | `chrome://extensions` | `invalid`, `not_youtube` |
- [ ] **Step 2:** `npm test`. Expected: FAIL (module missing).
- [ ] **Step 3:** Implement `chooseTarget` in `src/links.ts`. Use `classifyLink` to reject invalid input, then the two `extract*` functions on `new URL(raw.trim())`. This is the single place that blocks non-YouTube links (spec §9 B removes it later).
- [ ] **Step 4:** `npm test` passes. `npm run typecheck` passes.
- [ ] **Step 5:** Commit `feat: link target choice (video / playlist / both, Mix lists video-only)`.

### Task 6: Settings (`src/settings.ts`, options page)

**Interfaces:**
- Produces:
  ```ts
  export const DEFAULT_BACKEND = 'http://localhost:8080';
  export function normalizeBackendUrl(raw: string): string | null; // http(s) only; strips trailing '/'; keeps path; null if invalid/empty
  export function originPattern(url: string): string;             // `${new URL(url).origin}/*`
  export async function getBackendUrl(): Promise<string>;          // chrome.storage.sync 'backendUrl' ?? DEFAULT_BACKEND
  export async function saveBackendUrl(url: string): Promise<void>;
  ```
- Files: `src/settings.ts`, `src/options.ts`, `options.html`, `tests/settings.test.ts`

- [ ] **Step 1: Failing tests** (`normalizeBackendUrl`, `originPattern`):

  | Input | Expected |
  |---|---|
  | `' http://localhost:8080/ '` | `'http://localhost:8080'` |
  | `'https://quiet-river-12.trycloudflare.com'` | unchanged |
  | `'https://x.trycloudflare.com/api//'` | `'https://x.trycloudflare.com/api'` |
  | `'localhost:8080'` | `null` |
  | `'ftp://x'` | `null` |
  | `''` | `null` |
  | `originPattern('https://a.trycloudflare.com/api')` | `'https://a.trycloudflare.com/*'` |
- [ ] **Step 2:** `npm test`. Expected: FAIL.
- [ ] **Step 3:** Implement `settings.ts`.
- [ ] **Step 4:** Build the options page:
  - One URL input and Save / Test connection buttons.
  - Save: normalize the URL (if invalid, show "Enter a full http:// or https:// address"). Then `chrome.permissions.contains({ origins: [originPattern(u)] })`; if that is false, `chrome.permissions.request(...)`. If the user denies, show "GrabTube needs access to that server to use it" and don't save. Otherwise save.
  - Test connection: `fetch(u + '/health', { signal: AbortSignal.timeout(5000) })` and show "Connected ✓" or the error text.
  - Help line copy is verbatim from spec §5.1.
- [ ] **Step 5:** `npm test`, `npm run typecheck`, `npm run check` pass.
- [ ] **Step 6:** Commit `feat: settings page with backend URL, permission request and connection test`.

### Task 7: Per-window job store (`src/job-store.ts`)

**Interfaces:**
- Produces:
  ```ts
  export interface StoredJob { jobId: string; url: string }
  export interface SessionArea {
    get(key: string): Promise<Record<string, unknown>>;
    set(items: Record<string, unknown>): Promise<void>;
    remove(key: string): Promise<void>;
  }
  export function jobStore(area: SessionArea, windowId: number): {
    load(): Promise<StoredJob | null>; save(job: StoredJob): Promise<void>; clear(): Promise<void>;
  };
  export function isExpired(code: string): boolean; // true for 'not_found' | 'result_expired'
  ```
  At runtime the area is `chrome.storage.session`. Tests use a fake `SessionArea` backed by a `Map`.

- [ ] **Step 1: Failing tests** `tests/job-store.test.ts`:
  - save on window 1, then load on window 1, returns the job.
  - load on window 2 returns `null`.
  - clear on window 1, then load, returns `null`.
  - The key used is exactly `job:1`: check the fake's map keys.
  - `isExpired('result_expired')`, `isExpired('not_found')` → true. `isExpired('network')` → false.
- [ ] **Step 2:** FAIL. **Step 3:** implement. **Step 4:** pass and typecheck pass.
- [ ] **Step 5:** Commit `feat: per-window running-job store for resume`.

### Task 8: Tab following + latest-request guard (`src/tab-follow.ts`, `src/latest.ts`)

**Interfaces:**
- Consumes: `chooseTarget` (Task 5)
- Produces:
  ```ts
  export type TabAction = { action: 'resolve'; url: string } | { action: 'clear' } | { action: 'none' };
  export interface FollowState { lastKey: string | null; busy: boolean; userTyped: boolean }
  export function decideTabAction(tabUrl: string | undefined, s: FollowState): TabAction;
  export function createLatest(): { next(): AbortSignal }; // each next() aborts the previous signal
  ```
  Rules, in order:
  1. `busy` → `none`.
  2. `userTyped` → `none`.
  3. If the target is invalid: `clear` when `s.lastKey !== null`, otherwise `none`.
  4. If `target.key === s.lastKey` → `none`.
  5. Otherwise → `resolve` with `url = tabUrl`.

  The panel sets `userTyped = false` on `chrome.tabs.onActivated` before it calls this function (spec §5.1: typed input survives until the user goes to another tab).

- [ ] **Step 1: Failing tests** `tests/tab-follow.test.ts`:
  - YouTube URL with fresh state → `resolve`.
  - Same video, different `t=` (same key) → `none`.
  - `busy: true` → `none`.
  - `userTyped: true` → `none`.
  - Non-YouTube with `lastKey` set → `clear`.
  - Non-YouTube with `lastKey: null` → `none`.
  - `undefined` URL → behaves like non-YouTube.
  - `createLatest`: `a = next(); b = next();` then `a.aborted === true` and `b.aborted === false`.
- [ ] **Step 2:** FAIL. **Step 3:** implement. **Step 4:** pass and typecheck pass.
- [ ] **Step 5:** Commit `feat: active-tab follow rules and latest-request guard`.

### Task 9: Side panel UI (`sidepanel.html`, `src/sidepanel.ts`, `src/panel.css`)

**Interfaces:**
- Consumes: `createApi`, `ApiError` (`@web/islands/api-client`), `MediaItem`/`ResolveResult` types (`@web/lib/types`), `chooseTarget`, `getBackendUrl`, `jobStore`, `isExpired`, `decideTabAction`, `createLatest`.

The layout follows the sketch in spec §5.1. Copy is fixed by this plan:

| Situation | Text |
|---|---|
| No backend / `no_config` / `network` | "Set your GrabTube server in Settings" + a link that calls `chrome.runtime.openOptionsPage()` |
| `not_youtube` | "Only YouTube video and playlist links are supported for now." |
| `mix_only` | "Mix playlists can't be downloaded as a whole — open a video from it instead." |
| Expired on resume | "This download expired. Start it again." |
| Other `ApiError` | its `message` |

- [ ] **Step 1:** Initialization:
  - `windowId = (await chrome.windows.getCurrent()).id`
  - `let base = await getBackendUrl()`; update it on `chrome.storage.onChanged` (`sync`, `backendUrl`)
  - `api = createApi(() => base)`
  - `store = jobStore(chrome.storage.session, windowId)`
  - `latest = createLatest()`
  - Focus the input.
- [ ] **Step 2:** Resolve flow: input + Go (Enter submits too) → `chooseTarget`.
  - For `both`, show the toggle **This video** (default) / **Whole playlist**; switching it re-resolves.
  - `api.resolve(url, latest.next())`, ignoring `AbortError`.
  - Render the video preview, or the playlist title + count + item list. Show the >25 warning using the web copy.
  - Show the MP4 quality `<select>`, or the MP3 metadata box (title, author, cover "embedded ✓" / "unavailable").
  - If there are no qualities but audio exists, preselect MP3.
  - Typing in the input sets `userTyped = true`.
- [ ] **Step 3:** Download flow:
  - Ignore a second click while a job runs.
  - `createJob` → `store.save({ jobId, url })` → poll `getJob` every 1000 ms. Show the overall bar, `%`, and per-item rows when `items.length > 1`.
  - Cancel is visible for playlists; it calls `cancelJob`.
  - `completed` → `chrome.downloads.download({ url: api.fileUrl(jobId) })` → `store.clear()`.
  - `failed` / `canceled` → message → `store.clear()`.
  - `busy` is true from `createJob` until the job reaches a terminal state.
- [ ] **Step 4:** Resume: on init, `store.load()`. If a job is stored, put its `url` in the input and start polling. On an `ApiError` with `isExpired(code)`, show the expired copy and `store.clear()`.
- [ ] **Step 5:** Tab following:
  - On init, use `chrome.tabs.query({ active: true, currentWindow: true })`.
  - `chrome.tabs.onActivated`: ignore events whose `windowId` isn't ours; set `userTyped = false`; then call `decideTabAction`.
  - `chrome.tabs.onUpdated`: only when `changeInfo.url` is set and the tab is active in our window.
  - `resolve` → fill the input and run the step 2 flow. `clear` → empty the input, hide the preview, focus the input.
  - Keep `lastKey` updated after each resolve, whether typed or followed.
- [ ] **Step 6:** `npm run typecheck`, `npm test`, `npm run check` pass. `grep -n innerHTML src/` shows only `innerHTML = ''` resets.
- [ ] **Step 7:** Commit `feat: side panel download flow (resolve, MP4/MP3, playlists, progress, cancel, resume, tab follow)`. Push.

### Task 10: Umbrella completion + GitHub

- [ ] **Step 1:** `cd E:\Work\grabtube`. Run `git submodule add https://github.com/MohammedMoataz/grabtube-extension.git grabtube-extension` (it adopts the existing folder).
- [ ] **Step 2:** In `youtube-downloader` and `grabtube-extraction-service`, run `git checkout main; git pull` so each submodule sits on its merged commit from Tasks 2/3. Then `git add youtube-downloader grabtube-extraction-service grabtube-extension`.
- [ ] **Step 3:** Write `README.md` with the content from spec §5.4:
  - What each part is.
  - `git clone --recurse-submodules https://github.com/MohammedMoataz/grabtube.git`
  - Local run: backend `docker compose up -d --build` in `grabtube-extraction-service`; extension `npm i; npm run build` in `grabtube-extension`; load `grabtube-extension\dist` unpacked from `chrome://extensions` with Developer mode on.
  - Sharing: point to the extractor README tunnel section.
  - Note that the extension builds only inside this checkout (`@web` alias).
- [ ] **Step 4:** Commit `docs: umbrella README; add extension submodule and pin merged web/extractor commits`.
  `gh repo create MohammedMoataz/grabtube --public --source . --push --description "GrabTube: web, extraction service and Chrome extension"`.
- [ ] **Step 5:** Verify spec acceptance #1 in a temp dir under the scratchpad:
  - `git clone --recurse-submodules https://github.com/MohammedMoataz/grabtube.git`
  - `cd grabtube\grabtube-extension; npm ci; npm run check`
  - Expected: `check-dist: ok`. Each `git -C <sub> log -1 --oneline` shows the merged SHAs.

### Task 11: Acceptance in real Chrome (spec §8, run by the builder)

Load the claude-in-chrome tools in one ToolSearch call (see the session's browser guidance). Record evidence for each check: a screenshot or GIF plus the saved file's name/size (`Get-ChildItem $env:USERPROFILE\Downloads | Sort LastWriteTime | Select -Last 3`). Use short, freely licensed test videos and a playlist of ≤5 items.

- [ ] **Step 1:** In `grabtube-extraction-service`: `docker compose up -d --build`, then `curl http://localhost:8080/health` returns 200. Load `grabtube-extension\dist` unpacked. If automation is blocked on `chrome://extensions`, ask the owner for that single click.
- [ ] **Step 2 (Review Focus 2):** In the panel, resolve one video. If it fails with a CORS/400 on `OPTIONS`:
  - Add a fixed `"key"` to the manifest so the extension ID stays stable.
  - Set `GT_CORS_ORIGINS` to include `chrome-extension://<id>` in compose (the Task 3 PR branch, or a follow-up PR).
  - Note the change in the spec.
- [ ] **Step 3:** Run spec checks #2–#6 in order: MP4 720p plays, MP3 tags + cover, playlist ZIP + cancel mid-batch, `v&list` default + Mix, tab follow + non-YouTube clear, close/reopen panel resume.
  - Verify MP3 tags with the extractor venv: `.venv\Scripts\python.exe -c "import mutagen,sys;print(mutagen.File(sys.argv[1]).tags.keys())" <file>`. If mutagen is missing, use `ffprobe` from the container: `docker compose exec extractor ffprobe -hide_banner <copied file>`.
- [ ] **Step 4 (check #7):** `docker compose --profile quick up -d`. Get the address with the README one-liner, then `curl <url>/health` returns 200. Put it in the extension settings and run one MP3 download through it.
- [ ] **Step 5:** Re-run the unit suites: web `npx vitest run`, extension `npm test`, extractor `.venv\Scripts\python.exe -m pytest`. All green. Report each check with its evidence. Stop the tunnel (`docker compose --profile quick down`).
