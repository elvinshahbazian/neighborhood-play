# Neighborhood — Refactor & Platform Plan

**From one 600 KB HTML file to an online game built for Apple Music–scale traffic**

Scope: `index.html` (Soulquarians Edition) and `philly-nights.html` (Philly Nights). The two files are identical apart from three lines (the `<title>`, `const SQ`, and the `CRATE` stem list). Line numbers below point to `philly-nights.html`.

Companion file: [`docs/system-design.html`](docs/system-design.html), the architecture diagram (open it in a browser).

---

## 0. TL;DR

- **The product idea is strong, and the hard parts already work.** That means real-time time-stretch and pitch in a Web Worker, chord-lock and harmony-follow, an outboard FX rack, offline stem export, and a procedurally built three-city world. The code is messy, but the engineering underneath it is real.
- **The code can't grow as it is.** It's one 5,200-line script with 339 functions in a single global scope, around 50 mutable global state objects, a `mode` string acting as the state machine, and two "editions" produced by a Python script that flips one constant. There are no modules, no tests, no build step, no server and no accounts.
- **Refactor path:** a TypeScript monorepo split into **sim** (a pure, deterministic game core that runs on the client and the server), **render** (Three.js), **audio** (AudioWorklet + WASM DSP), **ui**, and **platform**. Music metadata comes from a **content manifest** produced once by an ingest pipeline, not parsed from filenames on every device.
- **Audio moves off Dropbox** to private masters storage, AAC/Opus renditions behind a CDN, and short-lived signed URLs (§4.4). Dropbox's daily link caps top out at 4 TB; the design target is 150–200 TB/day.
- **Scaling principle:** **sync the recipe, never the audio.** A "tape" is about 3 KB of JSON (stem IDs, key, tempo, levels, FX). Every client renders the audio locally from CDN-cached stems. That makes multiplayer jam sessions, cloud saves, sharing and remixing cheap at 100M users. Servers move kilobytes, not audio streams.
- **Before Apple sees it:** the Soulquarians edition streams about 1.35 GB of stems separated from commercial recordings by named artists, from a public Dropbox link whose keys are in the page source. It also uses real artists as in-game characters. Section 2 covers this. Demo Philly Nights, or come with a licensing plan.

---

## 1. What's there today (audit)

### 1.1 Shape of the code

| Area | Lines | What it does | Assessment |
|---|---|---|---|
| CSS | 18–685 | All styles, one block | Fine visually; needs to become design tokens + component styles |
| Markup | 687–873 | Every screen as hidden `<section>`s | Screens toggled by `hidden`; no routing or component model |
| Script | 884–6069 | Everything else, one `<script>` | 339 functions, global scope, initialised by top-level side effects |
| Dependencies | 875–883 | Three.js **r128** (2021) via jsDelivr `examples/js` globals | That non-module build was removed from Three.js long ago; pinned to a 5-year-old renderer |
| Fonts | 15–17 | Google Fonts at runtime | Fine for a prototype; self-host for privacy and offline use |

### 1.2 Subsystems, and what's good vs. what blocks scale

| Subsystem | Lines | Good | Blocks scale |
|---|---|---|---|
| Stem library & crate | 902–1086 | Background preloader with per-device caps; Cache API; retries | Metadata (BPM, key, part, section, song) is **regex-parsed from filenames** (`parseName`, 1003). Stems are fetched from **Dropbox** with the folder key and `rlkey` in source (954) |
| Audio core & watchdog | 1088–1149 | A watchdog that detects a dead/stalled `AudioContext` and rebuilds the whole graph. That's mature thinking | Rebuild logic reaches into ~10 globals (`TR`, `RADIO`, `eng`, `WARP`, `layers`…) |
| Time-stretch / pitch | 1151–1285 | WSOLA + resampling in an inline Blob **Worker**, LRU caps by device class | JS DSP is slow and memory-heavy (a decoded song is about 90 MB, per the code's own comment). Downbeat detection runs **on every device, every load** |
| FX rack | 1287–1429 | Nine modelled outboard units, loudness-matched | Fine; needs to move into an AudioWorklet-based graph |
| Session / transport | 1430–1545 | **Every loop is cued from one tape clock** (`TR.t0`), the seed of multiplayer sync | State is global; UI re-rendered with `innerHTML` on every change |
| Chord analysis / lock / follow | 1546–2178 | FFT chromagrams, chord templates, Viterbi smoothing. Genuinely differentiating | Runs on the **main thread** (`analyzeBuf`, 1567) and on every device; should be precomputed once at ingest |
| Studio console & tape shelf | 2179–2439 | Strong UX | Tapes in **`localStorage`**, capped at 24, keyed by **filename** (a renamed stem breaks old tapes) |
| Bounce / export | 2440–2526 | Offline render, 24-bit WAV, hand-written ZIP | Keep client-side; swap the hand-written ZIP for `fflate`. Remove the `window.claude` downloads hook (2504) |
| 3D world | 2623–3500, 3838–4471, 5611–5741 | Seeded procedural cities, instancing, per-city visibility groups, phone quality tier | The whole world (4 regions) is built at boot; no streaming or LOD; all geometry and logic interleaved |
| Simulation | 3501–3837, 4829–4884, 5485–5610 | Fun arcade handling, cops with line-of-sight, FUNK combo system | **Variable timestep** tied to `requestAnimationFrame`; `Math.random()` everywhere → not deterministic, can't run on a server or be verified for anti-cheat. Collision is a linear scan over every obstacle per vehicle per frame |
| Weather & clock | 4885–5012 | Real local time + solar position, live weather | **Every client calls Open-Meteo directly**. At 10M daily users that's an abuse/rate-limit problem for three cities' worth of data |
| Input | 5400–5484, 5999–6009 | Keyboard, touch, gamepad, haptics | Keys simulated through a shared `Set`; iPhone haptics hack (5449) that a native shell solves properly |
| Editions | 896–931, 6040–6059 | — | Edition is a boolean in code; `make-philly.py` forks the file. Editions should be **content packs**, not code forks |
| Persistence | 2361–2439, 4898, 5451, 5991 | Autosave on `pagehide` | Device-only; no account, no sync, no backup |

### 1.3 Smells to fix during the move (not blockers on their own)

- About 50 top-level state objects plus 46 top-level `let`s, mutated from anywhere (`car`, `FUNK`, `W`, `TR`, `SESSION`, `layers`, `LIB`, `MASTER`, `WX`, `RIDE`, `PRE`, `NET`, …).
- 45 `innerHTML` writes, some interpolating file-derived strings (`renderCrateCard`, 5364). That's an XSS risk once user-generated content (tape names, shared tapes) enters the system.
- DOM lookups with `$()` inside per-frame paths.
- No error reporting; empty `catch (e) {}` / `.catch(() => {})` handlers silently swallow failures in about 30 places.
- Build-time artefacts from the prototyping environment (`<meta name="claude:viewport-fit-sides">`, `window.claude.use('downloads')`).

---

## 2. Clear these before the Apple meeting

I'm not a lawyer. These are risks to raise with counsel, not legal conclusions.

1. **Music rights.** The `CRATE` list in `index.html` holds **624 files (~1.35 GB FLAC)** named as stems from recordings by D'Angelo, Erykah Badu, The Roots, Common, Slum Village, Mos Def, Bilal and others. A partner like Apple will ask first whether these are licensed. If they aren't, demo **Philly Nights** with your own or licensed sample packs, and present label-licensed stems as the plan rather than the current state.
2. **Exposed link.** The Dropbox folder ID and `rlkey` (line 954 plus the `CRATE` object) let anyone with the HTML download the full crate. Revoke and rotate that share link now, whatever else happens.
3. **Names and likenesses.** Real people appear as characters and named rooms: Questlove, James Poyser, Pino Palladino, Bob Power, J Dilla, Black Thought, Jill Scott, Erykah Badu and others, plus studio names such as Electric Lady, Battery and Abbey Road. Each needs clearance or a fictional replacement. Philly Nights already does this (Pudge, John, Joel, Dolly, Kev, Elvin).
4. **Content rating.** Stealing cars, police chases and wanted levels will shape the App Store age rating and how comfortable a family-friendly brand feels featuring it. Decide whether that stays in, or is softened (e.g., "racing the night patrol" rather than evading police).

---

## 3. Architecture principles

1. **Sync the recipe, never the audio.** Tapes, mixes and jam sessions are small parameter documents. Audio is always rendered on the device from cached stems. Server cost per user stays tiny, and multiplayer stays latency-tolerant.
2. **Analyse once, at ingest.** BPM, key, downbeat, bar count, per-bar chroma and chord progressions are computed by a pipeline when a stem enters the catalog, and shipped as a manifest. Devices only stretch and pitch.
3. **A deterministic simulation core.** A fixed timestep, seeded RNG, and no DOM, WebGL or Web Audio. The same code runs in the browser, in the native shell, and on authoritative game servers, and replays for score validation.
4. **Content is data.** Cities, houses, riders, vehicles, 45s, editions and copy live in versioned content packs, so new content and new editions ship without an app release.
5. **Offline-first, then sync.** Single-player works with no network. Accounts add cloud sync, sharing and multiplayer on top.
6. **Stateless services, regional data, global edge.** Everything except realtime session servers is stateless and horizontally scaled; users have a home region.

---

## 4. Recommended stack

### 4.1 Client

| Layer | Choice | Why | Alternative |
|---|---|---|---|
| Language | **TypeScript (strict)** | 5k lines of untyped globals is the root problem | — |
| Monorepo & build | **pnpm workspaces + Turborepo + Vite** | Fast dev server, code-splitting per city and per screen | Nx |
| 3D | **Three.js (current, ES modules)** with **WebGPURenderer**, WebGL2 fallback | Least rewrite from r128; WebGPU for headroom on Apple silicon | Babylon.js; native Metal/RealityKit later if Apple wants a flagship native build |
| Scene structure | City **chunks** streamed by distance, `InstancedMesh`/`BatchedMesh`, LOD, KTX2 textures | Replaces build-everything-at-boot | — |
| Audio graph | Web Audio + **AudioWorklet** | Real-time-safe processing off the main thread | — |
| DSP | **WASM (C++ or Rust)**: time-stretch/pitch via **Signalsmith Stretch** (MIT) or your WSOLA ported | 5–20× faster than JS, lower memory | Rubber Band (GPL or commercial licence) |
| UI | **React** for menus, garage, studio, shelf; **HUD updated via signals/refs**, never per-frame React renders | Hireable, component model, a11y | SolidJS (lighter, signals-native) |
| State | **Zustand** stores per domain (session, mix, progress, settings) + typed event bus | Replaces global objects; testable | Redux Toolkit |
| Local persistence | **IndexedDB** (Dexie) for tapes/progress; **Cache API/OPFS** for stems | `localStorage` is synchronous, small, and unreliable on iOS | — |
| Native shell (iOS/iPadOS/macOS) | **Capacitor** (WKWebView) with native plugins: Sign in with Apple, Game Center, Core Haptics, APNs, MusicKit | One codebase; real native integrations; resolves the iPhone haptics hack | Full Swift/Metal port (only if Apple asks for it) |
| Export | Keep offline render; `fflate` for ZIP | — | — |
| Testing | **Vitest** (sim, DSP, parsers), **Playwright** (flows, visual regression), golden-audio tests for DSP | — | — |
| Telemetry | **OpenTelemetry Web** + **Sentry** | Ship the existing audio watchdog's findings as metrics | — |

### 4.2 Backend

| Concern | Choice | Notes |
|---|---|---|
| Runtime for APIs | **TypeScript on Node 22 (Fastify)** | Shares types and validation (Zod) with the client |
| Realtime servers | **Node/Bun running the shared `sim` package** on **Agones** (Kubernetes game-server fleet), optionally **Colyseus** for rooms | The same deterministic core as the client; port the hot loop to Rust only if profiling says so |
| Transport | **WebTransport** with WebSocket fallback | Unreliable datagrams for positions, reliable streams for mix ops |
| Collaborative mix state | **Yjs** CRDT per studio session, relayed and snapshotted by the session server | Offline-tolerant merges; snapshots become saved tapes |
| Primary database | **DynamoDB** (or Spanner/CockroachDB) keyed by `userId` | Profiles, tapes and progress are key-value by user and scale to 100M without re-architecture. If Apple hosts it, map to the stores it already runs (it maintains FoundationDB and is known to run Cassandra at large scale) |
| Leaderboards, presence, rate limits | **Redis/Valkey Cluster** (sorted sets) | Weekly, city and friends boards; also mirrored to Game Center |
| Event bus | **Kafka** (MSK) | Scores, saves, publishes, telemetry → feeds, moderation, analytics |
| Object storage + CDN | **S3 + CloudFront** (or equivalent) | Stems, textures, client bundle, preview renders; immutable content-hashed URLs, signed for licensed stems |
| Search | **OpenSearch** | Tapes, songs, creators |
| Analytics | **Iceberg on S3 + Spark/Trino** | Funnel, retention, which stems get used (royalty reporting) |
| Identity | **Sign in with Apple** + OIDC; anonymous guest accounts upgraded in place | No password handling |
| Infra as code | **Terraform**, **Argo CD**, feature flags (**OpenFeature**/LaunchDarkly) | Canary and region-by-region rollout |
| Observability | **OpenTelemetry → Grafana/Prometheus/Tempo/Loki**, SLOs with paging | — |

### 4.3 Ingest pipeline (stems)

Label delivery → loudness normalise (EBU R128) → **BPM, key, downbeat, bar count, per-bar chroma, bass chroma, chord progression** (your existing algorithms, run in Python/C++ workers) → transcode to **AAC 256 kbps + Opus 160 kbps** → forensic watermark (per-licence requirement) → write **manifest** + push to object storage → CDN.

Watch licences on analysis libraries: Essentia is AGPL (commercial licence available) and madmom's trained models are non-commercial. librosa (ISC) is safe.

### 4.4 Where the audio lives (replacing Dropbox)

**Today:** each browser fetches FLAC stems straight from a Dropbox shared folder (`RemoteFile`, lines 942–968) into the Cache API. A desktop preloads up to about 4 GB, which is the whole 1.35 GB crate; a phone preloads up to 420 MB (`PRE.cap`, line 974).

**Why Dropbox can't carry this:**
- **Daily bandwidth caps, enforced with link bans.** Dropbox limits shared-link traffic per day: 20 GB on Basic, 1 TB on Plus/Business, and 4 TB on its top tiers. Over the cap, links are suspended, and repeat bans get longer. One desktop player can pull the full 1.35 GB crate, so even the top tier supports only about 3,000 new desktop players a day. The design target is 150–200 TB/day, roughly 40–50× the highest cap.
- **No access control.** Anyone with the page source has the folder key. There are no per-user or per-territory signed URLs, no expiry, and no way to revoke one user without breaking everyone.
- **No edge delivery.** No global caching layer is under your control, and there's no cache-control, origin shield or regional failover.
- **Wrong format for delivery.** FLAC is a mastering format. It's about 5–6× larger than AAC 256 kbps, and a phone has to download and decode all of it.
- **No rights model.** There's nowhere to enforce label, territory or expiry terms, or to log usage for royalty reporting.
- **Terms of use.** A consumer file-sharing link isn't a licensed distribution channel for label content.

**Target: four tiers, all owned by the Catalog & Rights service.**

| Tier | What | Where | Access |
|---|---|---|---|
| 1. Masters | Original WAV/FLAC as delivered by labels or producers, versioned, with legal hold | Private object-storage bucket, replicated to a second region | Ingest pipeline only. Never public, never on the CDN |
| 2. Renditions | Per stem: **AAC 256 kbps** (native decode on Apple devices), **Opus 160 kbps** (web), and a **64 kbps preview** for instant auditioning. Content-hashed filenames (`stems/{stemId}/{sha256}.m4a`) | Private bucket used as the CDN origin, behind an origin shield | Only the CDN can read it |
| 3. Edge | Global CDN; `Cache-Control: public, max-age=31536000, immutable`; HTTP range requests; regional failover | CDN | **Short-lived signed URLs or cookies** (about 1 hour), issued by Catalog & Rights per user, edition and territory |
| 4. Device | Renditions in Cache API/OPFS; conformed (re-cut) buffers in OPFS; LRU eviction within a storage quota | Browser or app sandbox | Local only |

**The manifest is the index.** One JSON file per edition and catalog version lists every stem ID, its rendition paths and sizes, its analysis (BPM, key, downbeat, chroma, chords) and its rights. It's served from the edge with a short TTL. Clients resolve `stemId → signed URL` through it, and filenames stop mattering.

**Playback flow:**
1. Tapping a loop in a house plays the **64 kbps preview** within about 300 ms.
2. The full AAC/Opus rendition streams in behind it and swaps in on the next bar.
3. Conform (stretch + pitch) runs on the device; the result is cached in OPFS.

Keep the existing background preloader (`preOrder`, line 975). It's a good policy; point it at renditions, prioritise the current house and the session key, and keep the per-device caps.

**Other audio paths:**
- **"Use your own crate"** (user files): stays on the device by default. If a user shares or publishes a tape built on their own stems, those files go to a **separate user-content bucket** and pass an audio-fingerprint check (e.g., a content-ID service) before anyone else can stream them. That keeps uncleared commercial audio from coming back in through uploads.
- **Bounced stems (.zip):** still rendered on the device and never uploaded. Sharing a tape uploads only the recipe; the Preview Render pipeline makes a 30-second AAC for share cards and stores it in the renditions bucket.
- **Car radio:** MusicKit for subscribers (see §7.2), not files you host.

**Rough sizes:** 624 stems as AAC 256 come to about 230 MB, versus 1.35 GB of FLAC. A typical first session touches about 20 loops, roughly 20 MB. Egress is the main running cost at scale, so negotiate committed-use CDN pricing early, or deliver through Apple's own CDN if they host.

**Migration (small code change):** `RemoteFile` already wraps every fetch behind one `url` getter (line 954). Point that getter at the manifest-resolved signed CDN URL and the rest of the client keeps working, which makes this step safe to ship in Phase 0.

---

## 5. Target repository layout

```
neighborhood/
├─ apps/
│  ├─ web/                 Vite PWA: routes, boot, service worker
│  ├─ ios/                 Capacitor shell + Swift plugins (Game Center, Haptics, MusicKit, APNs)
│  ├─ api/                 Fastify services (one deployable per service under services/)
│  └─ realtime/            Session server: city shards + studio sessions (Agones)
├─ packages/
│  ├─ sim/                 Pure TS: vehicles, physics, traffic, cops, FUNK, wanted, 45s, parking, on-foot
│  │                       fixed 60 Hz step, seeded RNG, spatial hash; zero DOM/WebGL/WebAudio imports
│  ├─ render/              Three.js: world chunks, vehicles, peds, sky/weather, style passes, minimap
│  ├─ audio/
│  │  ├─ engine/           AudioContext lifecycle, watchdog, buses, transport clock
│  │  ├─ dsp/              WASM: stretch, pitch, retune, dilla-time; AudioWorklet processors
│  │  ├─ fx/               EQP-1A, LA-2A, 1176, ATR-102, plate, spring, RE-201, CE-1…
│  │  ├─ harmony/          chord lock + harmony follow (consumes precomputed analysis)
│  │  └─ export/           offline render, WAV24, ZIP
│  ├─ ui/                  React screens: title, garage, house, studio, rack, shelf, map, hideout, HUD
│  ├─ platform/            input (keys/touch/pad), storage repos, asset loader, haptics, net client
│  ├─ content/             schemas (Zod) + loaders for content packs
│  ├─ protocol/            shared types: API DTOs, realtime messages, tape schema, versioning
│  └─ shared/              math, rng (mulberry32), time, logging
├─ content/
│  ├─ editions/philly-nights/   cities, houses, riders, vehicles, copy, tutorial text
│  ├─ editions/soulquarians/    (only once licensed)
│  └─ maps/                     city layouts as data (streets, blocks, gates, spots, AREAS, OBST)
├─ pipelines/ingest/       Python/C++: analysis, transcode, watermark, manifest publish
├─ infra/                  Terraform, Helm charts, Argo CD apps
└─ tools/                  map editor, content linter, load-test scripts (k6, bots)
```

### 5.1 Where today's code goes

| Today (lines) | Becomes |
|---|---|
| utils 885–895 | `shared/` |
| `SQ` flag 896–901, Philly Nights copy 6040–6059, city pick 6026–6039 | `content/editions/*` (no code branches) |
| houses, library, crate, `parseName` 902–1086, crate loading 5359–5399 | `content/` schema + `platform/asset-loader`; filename parsing survives only as a dev import tool |
| audio core & watchdog 1088–1149 | `audio/engine` |
| worker DSP, decode, downbeat, conform 1151–1285 | `audio/dsp` (WASM) + `pipelines/ingest` (downbeat) |
| FX 1287–1429 | `audio/fx` |
| session, layers, transport 1430–1545 | `audio/engine/transport` + `ui` session store |
| chord analysis, lock, follow 1546–1677, 1969–2178 | `pipelines/ingest` (analysis) + `audio/harmony` (runtime) |
| house UI 1678–1968, studio/rack/Bob 2179–2360, shelf 2361–2439 | `ui/house`, `ui/studio`, `ui/shelf`; tape persistence → `platform/storage` + Tape service |
| bounce 2440–2526 | `audio/export` |
| radio, warp, engine sfx 2527–2622 | `audio/radio`, `audio/sfx` |
| world, cities, vehicles, camera 2623–3500, 3838–4471, 5611–5741 | `render/*`; layout constants → `content/maps` |
| physics, effects, FUNK, wanted, cops, collisions, 45s, traffic 3501–3837 | `sim/*` (effects/particles → `render/fx`) |
| riders 4472–4592, reward ladder 4593–4626, garage 4627–4828 | `content` data + `sim/progression` + `ui/garage` |
| weather & clock 4885–5012 | City Data service + `render/sky` |
| GPS, minimap, big map, HUD helpers 5013–5340 | `sim/nav` + `ui/hud` + `render/minimap` |
| main loop 5342–5358, boot 6061–6068 | `apps/web` boot + `sim` fixed-step loop with render interpolation |
| input, haptics, touch, gamepad 5400–5484, 5999–6009 | `platform/input`, `platform/haptics` |
| power-ups, on foot, parking 5485–5610; garages, drive-through 5742–5859 | `sim/*` + `ui/hideout` |
| Donuts / Dilla 5860–5944 | edition content + `audio/dsp/dillaTime` |

---

## 6. Key refactors, with sketches

### 6.1 A fixed-step, deterministic sim

```ts
// packages/sim/src/world.ts
export interface SimInput { throttle: number; steer: number; handbrake: boolean; nitro: boolean; action?: 'exit' | 'enter' | 'pickup' | 'drop' }
export interface SimState { tick: number; rng: number; car: VehicleState; traffic: VehicleState[]; cops: CopState[]; funk: FunkState; wanted: WantedState; /* … */ }

export const STEP = 1 / 60;
export function step(s: SimState, input: SimInput, map: MapData): SimEvent[] {
  // pure: reads s + input, mutates s, returns events (crash, nearMiss, record, bust…)
}
```

The client runs `step` at 60 Hz with an accumulator and interpolates rendering. The server runs the same `step` for shared-world shards and for **replay validation** of submitted high scores. Replace `Math.random()` inside the sim with the seeded RNG carried in `SimState`, and replace the obstacle scan (`collideBlocksV`, 3502) with a uniform spatial hash built from `content/maps`.

### 6.2 Domain stores instead of globals

```ts
// packages/ui/src/stores/mix.ts
export const useMix = create<MixState>()((set, get) => ({
  session: { root: null, bpm: null },
  layers: {},            // houseId -> LayerState (stemId, oct, timeMul, level, pan, mute, solo, fx[], lock, follow)
  master: { level: 0.9, fx: [] },
  setSession: (p) => { set(s => ({ session: { ...s.session, ...p } })); bus.emit('mix/sessionChanged', get().session); },
}));
```

The audio engine subscribes to the store; the UI never calls into audio nodes directly. In multiplayer, the same store is backed by a Yjs document, and local and remote edits go through one path.

### 6.3 Tape schema: stable IDs and versioning

Today a tape stores the stem's **filename** (`tapeState`, 2370). Move to:

```ts
export interface TapeV1 {
  schema: 1;
  id: string; ownerId: string; name: string; createdAt: string; updatedAt: string;
  edition: string; catalogVersion: string;          // which manifest the stem IDs resolve against
  session: { root: number | null; bpm: number | null };
  layers: Record<HouseId, { stemId: string; oct: number; timeMul: number; level: number; pan: number;
                            mute: boolean; locked: boolean; follow: FollowSettings | null; fx: FxSlot[] }>;
  master: { level: number; fx: FxSlot[] };
  studio: string; parentTapeId?: string;            // remix lineage
  visibility: 'private' | 'unlisted' | 'public';
}
```

That's about 2–5 KB per tape. Write migrations for `schema` bumps, and import existing `localStorage` tapes on first sign-in by mapping filename → stemId through the manifest.

### 6.4 Stem manifest instead of filename regexes

```ts
export interface StemEntry {
  id: string; songId: string; part: 'drums' | 'bass' | 'keys' | 'vocals' | 'horns' | 'full';
  section?: 'intro' | 'verse' | 'prechorus' | 'chorus' | 'bridge' | 'interlude' | 'outro'; sectionIndex?: number;
  bpm: number; rootMinor: number; bars: number; downbeatSec: number;
  analysis: { chromaPerBar: number[][]; bassChromaPerBar: number[][]; chords: string[] };   // from ingest
  renditions: { aac256: string; opus160: string; bytes: number };                          // content-hashed CDN paths
  rights: { territories: string[]; label: string; expires?: string };
}
```

`findOne`, `detectOne`, `analyzeBuf`, `readDurations` and `parseName` all disappear from the client hot path.

### 6.5 Audio engine on AudioWorklet + WASM

- **Conform** (stretch + pitch to session key/tempo): a WASM call in a worker pool, with results cached in a bounded LRU (keep your device-class caps) and **persisted to OPFS**, so a re-cut survives reloads.
- **Chord lock retune / harmony follow:** runtime re-pitch per bar in WASM, using precomputed chroma.
- **FX:** keep the native nodes where they suffice (biquads, convolvers, delays) and move saturation/tape/compressor character into AudioWorklet processors.
- **Watchdog:** keep it, encapsulated in `audio/engine`, and emit `audio.recovered{reason}` telemetry so you can see real-world dropout rates by device.

### 6.6 Editions as content packs

```
content/editions/philly-nights/edition.json
{ "id": "philly-nights", "cities": ["philly"], "houses": ["pudge","john","joel","dolly","kev"],
  "studio": "elvin", "riders": "riders.json", "copy": "copy.en.json", "catalog": "catalog/philly-nights@2026-12" }
```

Remote config picks the edition and catalog version per region and entitlement. `make-philly.py` goes away.

### 6.7 World streaming

Split each city into roughly 200 m chunks, each a GLB (or a procedural-recipe JSON, since your generators are already seeded) plus its collision rects. Stream them by camera distance with a two-chunk preload ring, and unload the rest. Initial load becomes the first city's core only, which cuts boot time and memory on phones.

---

## 7. Going online: services

Each service is stateless behind the API gateway, autoscaled, and owns its tables.

| Service | Responsibilities | Store |
|---|---|---|
| **Identity** | Sign in with Apple, guest → full account upgrade, tokens, account deletion/export | DynamoDB |
| **Profile & Progress** | Garage, paints, 45s, upgrades (nitro, engine, cage, gold…), best FUNK, settings | DynamoDB |
| **Tape** | CRUD, versions, autosave reel, forks/remix lineage, import of local tapes | DynamoDB + S3 for large snapshots |
| **Catalog & Rights** | Serve the manifest per edition/region; sign stem URLs; entitlement checks; usage reporting for royalties | DynamoDB + S3 |
| **Leaderboards** | Submit runs (validated by replay), weekly/city/friends boards, Game Center mirror | Redis sorted sets + DynamoDB archive |
| **Social & Feed** | Publish tapes, like, remix, follow; fan-out via Kafka | DynamoDB + OpenSearch |
| **City Data** | Real time and weather per city, fetched server-side every 10 min and served from the edge | Redis + CDN |
| **Matchmaking** | Place players in city shards and studio sessions by region, friends and skill | Redis |
| **Notifications** | APNs / web push ("Pudge laid a beat on your tape") | — |
| **Moderation** | Tape names, session text, profile names: automated filter + review queue | Kafka consumer |

### 7.1 Multiplayer model (two modes)

**Studio jam sessions (ship first; it's the core fantasy: "three players, three cities, one tape").**
- 2–6 players share one tape. State is a Yjs document: layers, FX, session key/tempo, transport.
- **Shared transport clock:** the server owns `t0`. Clients estimate their clock offset with NTP-style ping exchanges and schedule `AudioBufferSourceNode.start()` against it. Your code already cues every voice from one clock (`TR.t0`, `startVoice` at 1472), so this extends it rather than replacing it.
- Each client renders audio locally from the same stems and the same parameters, so everyone hears the same mix. Bandwidth is about 1 KB/s per player, and there is no server-side mixing.

**Shared-city driving (second).**
- City shards of up to about 60 drivers, a server-authoritative sim at 20 Hz, client prediction and reconciliation for your own car, and interpolation for others.
- Interest management: send only entities within about 300 m.
- Traffic, cops and peds stay client-side and cosmetic per player at first. Only player cars, pickups and collectibles are authoritative. That keeps server cost low.

### 7.2 Car radio and Apple Music

The radio currently plays full songs from the crate and runs them through the "warp" rack during nitro. For subscribers, the natural integration is **MusicKit** playback (their library, stations, "Add to Library" for the songs whose stems they used). One constraint: DRM-protected playback can't be routed through Web Audio effects, so the nitro warp would apply only to stems and game audio, not to MusicKit tracks. Raise this with Apple.

---

## 8. Capacity plan (design targets)

Apple hasn't published an Apple Music subscriber count since 2019. Analyst estimates for 2026 range from about 94M to 108M. The plan therefore assumes **100M registered users**.

| Metric | Assumption | Target |
|---|---|---|
| Registered users | Apple Music–scale | **100M** |
| Daily active | 10% of registered | **10M DAU** |
| Peak concurrent | 30-min average session; peak ≈ 3× average | **~600k steady; design for 2M** (launch/feature spikes) |
| Shared-world players | 20% of design CCU | **400k → ~7–8k city shards** on a few hundred game-server nodes |
| Stem egress | ~20 loops × ~1 MB AAC on a first session, cached after | **~150–200 TB/day** via CDN |
| Progress/score writes | Batched every 60 s per active player | **~35k writes/s peak** |
| Tape storage | 2–5 KB × up to 24 per user | **≤10 TB** total |
| API latency | In-region | **p99 < 150 ms** |
| Realtime RTT | In-region | **< 80 ms** |
| Availability | Core APIs | **99.95%**; offline single-player as graceful degradation |

**Load testing:** headless bot clients built from the `sim` package (they speak the real protocol) via k6 + custom runners. Gate each phase on a load test at 2× its target.

---

## 9. Roadmap

Each phase ends in something demo-able. Sizing depends on the team; the order matters more than the dates.

**Phase 0: De-risk (now)**
- Revoke the Dropbox link. Choose the demo edition. Start rights conversations.
- **Move stems off Dropbox** (§4.4): masters into a private bucket, AAC/Opus/preview renditions behind a CDN with signed URLs, and a first manifest. Do this before any public link or press, because even modest traffic will hit Dropbox's daily caps and get the links banned.
- Put the code in git, add CI, and run it through Vite as-is (split the script mechanically along its existing `/* === */` banners into ES modules; no behaviour changes).
- Self-host Three.js and fonts. Add Sentry.

**Phase 1: Modular single-player (the refactor)**
- TypeScript + packages per §5. Extract `sim` with a fixed step and seeded RNG.
- Port DSP to WASM / AudioWorklet. Introduce the manifest and content packs. Zustand stores. Upgrade Three.js and add chunk streaming.
- *Exit:* feature parity with today; 60 fps on an iPhone 13-class device; a cold start under 5 s on 4G (first city only); sim and DSP unit-test coverage ≥ 80%.

**Phase 2: Online foundations**
- Sign in with Apple, cloud tapes and progress (with local import), the Catalog service + signed CDN stems, the ingest pipeline, leaderboards with replay validation, City Data service, telemetry, and the Capacitor iOS shell with Game Center and Core Haptics.
- *Exit:* load test at 1M simulated DAU; TestFlight build.

**Phase 3: Social**
- Publish and remix tapes, 30-second preview renders for share cards, feed, moderation, push notifications.

**Phase 4: Multiplayer**
- Studio jam sessions first, then shared-city shards.
- *Exit:* 2M-CCU load test across two regions.

**Phase 5: Scale-out and platform**
- Active-active multi-region, MusicKit radio, territory-aware catalogs, royalty usage reporting, visionOS/Mac polish.

---

## 10. Quality gates (from Phase 1 on)

- CI: typecheck, lint, unit, Playwright smoke, **bundle-size budget** (initial JS < 400 KB gzip; first city assets < 15 MB).
- **Golden-audio tests:** conform/retune output compared to reference renders within a tolerance, so DSP refactors can't silently change the sound.
- **Determinism test:** the same seed + input log → an identical `SimState` hash on Node and in a browser.
- Performance budgets tracked per device class (frame time, audio underruns, memory).
- Security: CSP, no `innerHTML` with untrusted strings, signed URLs, per-user rate limits, privacy export/delete.

---

## 11. Open questions for Apple

1. **Catalog:** can stems be licensed through Apple's label relationships, and on what terms (territories, watermarking, export of bounced stems)?
2. **DRM vs. manipulation:** licensed stems must be decoded into Web Audio/AVAudioEngine to stretch and pitch them, which FairPlay-protected playback doesn't allow. What protection model would labels accept (signed short-lived URLs + watermarking + in-app-only rendering)?
3. **Exports:** is "Print stems (.zip)" allowed for licensed material, or should export be limited to the user's own recordings and recipes?
4. **Surface:** a standalone app, an Apple Arcade title, or a feature inside Apple Music?
5. **MusicKit:** radio integration scope; attribution and "Add to Library" flows.
6. **Hosting:** run on Apple's infrastructure (map DynamoDB/Redis/Kafka to their equivalents) or on a third-party cloud under their review?
