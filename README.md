# Portfolio Rift

An interactive portfolio you play instead of scroll. Pick a map, lock in, and walk through a career timeline in real-time 3D, in the browser.

**Live:** https://zay-davidson.vercel.app

> Source is private. This repository is the public overview.

## Highlights

- **Rust → WebAssembly, no game engine.** A custom WebGL renderer handles skinned characters, animation clips, multi-layer terrain blending and particle effects.
- **Effects rebuilt from original data.** Structure crystals, nexus destruction and end-of-game banners are reconstructed at runtime from the original effect definitions, not re-drawn or generated.
- **Built for every screen.** Device-aware model sizes, lazy loading after the player commits to a match, and reduced-motion support.
- **Verified on every change.** Formatting, linting, unit tests and browser tests at desktop and phone sizes run before each release; each release is tagged and can be rolled back in one step.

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

Rust · WebAssembly · WebGL · wasm-bindgen · Playwright · GitHub Actions · Vercel

---

<sub>Portfolio Rift isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>
