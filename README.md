# GrabTube

Download YouTube videos as **MP4** (up to 1080p) or **MP3** (with title, author and cover art),
and whole playlists as one ZIP. This umbrella repo pins the three parts as git submodules:

| Folder | What it is |
|---|---|
| [`youtube-downloader/`](https://github.com/MohammedMoataz/youtube-downloader) | Static website (Astro + TS) — the original web front-end |
| [`grabtube-extraction-service/`](https://github.com/MohammedMoataz/grabtube-extraction-service) | Backend (Python, FastAPI + yt-dlp + ffmpeg) both clients call |
| [`grabtube-extension/`](https://github.com/MohammedMoataz/grabtube-extension) | Chrome side-panel extension (Vite + TS) |

The extension reuses the website's client code (`link-utils`, `types`, `api-client`) straight
from the `youtube-downloader/` checkout, so it **builds only inside this repo**.

## Get it

```powershell
git clone --recurse-submodules https://github.com/MohammedMoataz/grabtube.git
cd grabtube
```

Already cloned without submodules? `git submodule update --init`.

## Run it locally

1. **Backend** (needs Docker):
   ```powershell
   cd grabtube-extraction-service
   docker compose up -d --build        # http://localhost:8080/health
   ```
2. **Extension**:
   ```powershell
   cd grabtube-extension
   npm ci
   npm run check                       # build + manifest check
   ```
   In Chrome: `chrome://extensions` → **Developer mode** → **Load unpacked** →
   `grabtube-extension\dist`. Click the GrabTube icon to open the side panel.
3. **Website** (optional): see `youtube-downloader/README.md`.

## Share with friends

Start the Cloudflare quick tunnel on the backend (`docker compose --profile quick up -d`) and
send friends the `https://….trycloudflare.com` address; they paste it into the extension's
Settings. Details, and what it does and doesn't protect, are in
`grabtube-extraction-service/README.md` → "Share with friends".

## Docs

- Design: [`docs/specs/2026-11-27-browser-extension-design.md`](docs/specs/2026-11-27-browser-extension-design.md)
- Plan: [`docs/plans/2026-11-28-browser-extension.md`](docs/plans/2026-11-28-browser-extension.md)

## Responsible use

You are responsible for complying with copyright law and the terms of the platforms you
download from. GrabTube does not host, store or distribute content.
