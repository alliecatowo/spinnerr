# Spinnerr

[![CI](https://github.com/alliecatowo/spinnerr/actions/workflows/ci.yml/badge.svg)](https://github.com/alliecatowo/spinnerr/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

An ambient music player built for a second screen. A generative vinyl record spins with the track you are playing—drawn in real time with `p5.js` from live audio FFT bands—alongside a clock and your upcoming calendar events.

**Live:** [spinnerr-app.web.app](https://spinnerr-app.web.app)

## Gallery

<table>
  <tr>
    <th align="center">Desktop (1440px)</th>
    <th align="center">Mobile (375px)</th>
  </tr>
  <tr>
    <td align="center" width="72%">
      <img src="docs/media/player-1440.webp" alt="Spinnerr desktop player showing generative vinyl record, tone arm, transport controls, clock, and navigation sidebar" width="100%">
    </td>
    <td align="center" width="28%">
      <img src="docs/media/player-375.webp" alt="Spinnerr mobile view with responsive vinyl canvas and bottom navigation" width="100%">
    </td>
  </tr>
</table>

## Features

- **Generative vinyl (`p5.js` + Web Audio FFT)**: Groove rings are displaced by seeded Perlin noise unique to each album and modulated in real time by bass, mid, and high frequency bands. Drag the grooves directly with the interactive tone arm to scrub playback. Read the design notes in [docs/SONIC_GROOVES_PHILOSOPHY.md](docs/SONIC_GROOVES_PHILOSOPHY.md).
- **Local audio playback in the browser**: Load audio files directly from your computer with client-side ID3 tag and album artwork parsing (`jsmediatags`) and IndexedDB persistence (`idb-keyval`)—no account or API key required.
- **Unified multi-source search**: Search across Audius, SoundCloud, the Internet Archive, and live internet radio from a single interface, with deduplicated and ranked results plus silent fallback. (Spotify settings remain in the UI, though Spotify cannot stream.)
- **Ambient dashboard**: Features a live clock, upcoming events (sample data or proxied `.ics` calendar feeds via `ical.js`), light and dark themes, a guided tour (`react-joyride`), responsive mobile layout, and theater/fullscreen modes.

## Quickstart

Requires [mise](https://mise.jdx.dev) (installs Node 24 and pnpm 12 from `mise.toml`) or Node.js 24 and pnpm 12 installed directly.

```bash
git clone https://github.com/alliecatowo/spinnerr.git
cd spinnerr
mise install
cd web && pnpm install
pnpm dev            # http://localhost:3000
```

Firebase sign-in and cross-device tour state are optional; without a config, the app runs in local-only mode. To enable Firebase locally, create `web/.env.local` (never committed; `firebase apps:sdkconfig WEB --project spinerr-app` prints the values):

```bash
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=...
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=...
NEXT_PUBLIC_FIREBASE_APP_ID=...
```

## Stack & Architecture

- **Frontend (`web/`)**: Next.js 16 (App Router, static export to `web/out`), React 19, TypeScript, Tailwind CSS v4, shadcn/ui + Radix UI, Framer Motion, Zustand, `p5.js`, `jsmediatags`, `ical.js`, and Vitest.
- **Backend proxies (`functions/`)**: Firebase Cloud Functions v2 providing `/api/soundcloud/**` search/stream proxying, `/api/ics` calendar fetching with SSRF protection (`functions/ssrf.js`), and a Pub/Sub billing-budget guard (`functions/billing-cap.js`).
- **Hosting & Security**: Static frontend and Firestore security rules (`firestore.rules`, `firebase.json`) deployed on Firebase Hosting.

| Path | Responsibility |
| --- | --- |
| `web/src/app` | Next.js App Router pages (`/`, `/browse`, `/library`, `/settings`, `/track/[id]`) |
| `web/src/components` | `music/` (vinyl canvas, tone arm, controls), `calendar/`, `library/`, `settings/`, `layout/`, `tours/`, shadcn `ui/` |
| `web/src/lib` | Zustand stores (`store.ts`), audio player & FFT analyzer, `p5.js` sketch, and source adapters (`audius`, `soundcloud`, `archive`, `radio`, local files) |
| `functions/` | Firebase Cloud Functions (`soundcloud`, `ics` SSRF-guarded proxy, `stopBilling` budget cap) |
| `firestore.rules`, `firebase.json` | Firebase Hosting rewrites and Firestore security rules |

## Develop & Deploy

```bash
cd web
pnpm lint         # ESLint (next/core-web-vitals + TypeScript)
pnpm typecheck    # tsc --noEmit
pnpm test         # Vitest unit tests
pnpm build        # Static export to web/out (build:static is an alias)
```

CI runs lint, typecheck, tests, and build on every push and pull request. Dependabot keeps `web/` and workflows updated and auto-merges patch/minor updates once CI passes.

To deploy the static export (ensure `web/.env.local` is present so `NEXT_PUBLIC_*` values are baked in):

```bash
cd web && pnpm build:static && cd ..
pnpm dlx firebase-tools deploy --only hosting,firestore:rules --project spinerr-app
```

## License

[MIT](LICENSE)
