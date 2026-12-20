# Portfolio Rift

An interactive portfolio you play instead of scroll. Pick a map, lock in, and walk through a career timeline in real-time 3D, in the browser.

**Live:** https://portfolio-zd17.vercel.app

> Source is private. This repository is the public overview.

## Highlights

- **Rust → WebAssembly, no game engine.** A custom WebGL2 renderer handles skinned characters, animation clips, multi-layer terrain blending and particle effects.
- **Effects rebuilt from original data.** Structure crystals, nexus destruction and end-of-game banners are reconstructed at runtime from the original effect definitions, not re-drawn or generated.
- **Built for every screen.** Device-aware asset selection and background loading when matchmaking begins, plus reduced-motion support.
- **Verified on every change.** Each release passes independent Rust and browser checks across desktop and mobile viewports, and is tagged so it can be rolled back in one step. The latest verified release passed 67 Rust tests and 64 browser tests.

## What keeps it smooth

- **Small app, separate models.** The compiled Rust app is about 0.9 MB, and the 3D models download separately.
- **Models wait until they're needed.** Browsing the lobby downloads no 3D models. They start when you search for a match or open a 3D chapter from a direct link.
- **Off-camera work is skipped.** I don't draw map pieces, towers or minions that are outside the camera's view.
- **Lighter on phones.** I cap the 3D resolution, with a lower cap on touch devices, and phones get a smaller modern Summoner's Rift (about 18 MB instead of 83 MB).

## How it's built

A multi-agent workflow I designed and direct:

```mermaid
flowchart LR
  D[Director<br/>requests + approval] --> B[Build agent<br/>implements one feature]
  B --> V[Verify agent<br/>tests, browser checks,<br/>asset prep]
  V -- fails --> B
  V -- passes --> R[Tagged release<br/>+ deploy]
  R --> D
```

- Every request is recorded word for word, so intent never drifts between agents.
- One feature per build turn, so any feature can be reverted on its own.
- The verifier never edits product code; the builder never deploys.

## Stack

Rust · WebAssembly · WebGL2 · wasm-bindgen · Playwright · GitHub Actions · Vercel

---

<sub>Portfolio Rift isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>
