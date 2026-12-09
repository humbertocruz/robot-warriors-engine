# 🤖 Robot Warriors — Engine

![CI](https://github.com/humbertocruz/robot-warriors-engine/actions/workflows/ci.yml/badge.svg)

The simulation engine and programmable robot "brain" behind [Robot Warriors](https://www.robotwarriors.app), a robot-combat game where you build a robot part by part and program how it fights.

🎮 [Play it](https://www.robotwarriors.app) · 🇧🇷 [Versão em português](README.pt-BR.md)

![A fight with health bars and a smoke cloud](docs/duelo.png)

## What is in this repository

This is a **code showcase**, not a mirror of production. It holds a snapshot of the game core in TypeScript. UI, audio, store and backend live in a private repository, and the live game has moved ahead of this snapshot (see [the publication notes](docs/publication-boundary.md), in Portuguese). Code comments and identifiers are partly in Portuguese.

| File | Responsibility |
|---|---|
| `src/engine.ts` | Fixed-step simulation: physics, collisions, weapons, defenses, damage, hazards |
| `src/brain-blocks.ts` | Programmable brain: sensors, actions, interpreter, import/export |
| `src/ai.ts` | Opponent AI, parameterized by difficulty |
| `src/parts.ts` | Part catalog, mount sides, levels |
| `src/arenas.ts` | Arenas, obstacles and geometry |
| `src/story.ts` | Seeded career stage generator |
| `src/ranking.ts` | Brain ranking categories and engine version |

## Rendering: from 2D to full 3D

The game's visuals went through three stages. Renderers live in the private repository; keeping the simulation independent from drawing is the boundary that lets the presentation change.

1. **2D with PixiJS.** The first renderer.
2. **2.5D with Blender models.** Robots and parts modeled in 3D and rendered to top-down sprites, with paintable layers and leaning in turns, still drawn with PixiJS.
3. **Full 3D with Three.js.** In development, not yet in production.

## Design decisions

- **Engine separate from rendering.** The engine takes inputs and returns state plus effect events (`drainFx()`), so the same code runs in the game, in a terminal and in tests.
- **Reproducible brain fights.** The brain interpreter uses no `Math.random` or `Date.now` while deciding, and gameplay luck in the engine is seeded. This lets a server replay a fight to validate a ranking result. The opponent AI in `ai.ts` is deliberately random.
- **Seasons instead of silent ranking changes.** A change that alters fight results bumps `ENGINE_VERSION`.
- **Programs are plain data.** A brain is JSON, shared as a compact code in the URL fragment, which is not sent to the server.
- **Imports are sanitized.** `sanitizeProgram()` drops unknown sensors and actions and caps program size.
- **Frozen career formula.** A hash test fails if the stage generator changes without a version bump.
- **Balance checked by simulation.** Tests run AI-vs-AI fights to catch parts that decide a match on their own.

## Run it

Requires [Bun](https://bun.sh).

```bash
bun install
bun test
bun run typecheck
bun run duel                           # headless fight in the terminal
bun examples/duel.ts Toureiro 3 coliseu
```

## Author

**Humberto Cruz**, full-stack developer · [LinkedIn](https://www.linkedin.com/in/humbertocruz-dev/)

---

© 2026 Humberto Cruz. Published as a portfolio: you may read, run and study the code, but not use it commercially or redistribute it without permission.
