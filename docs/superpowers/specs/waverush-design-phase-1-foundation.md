# WAVE RUSH: Design Phase 1, Foundation and Core Loop

**Spec:** [docs/specs/waverush-spec.md](../../specs/waverush-spec.md)
**Date:** 2026-12-18
**Phase set:** 1 Foundation · 2 Build System · 3 Enemies and World · 4 Art, Audio and Feel · 5 Meta, Menus and Release

This document has two parts. **Part A** defines the shared architecture that every phase builds on. **Part B** defines the Phase 1 deliverable: a playable, ugly-but-complete core loop.

---

# Part A: Shared Architecture (applies to all phases)

## A1. Approaches Considered

| Option | Trade-offs | Outcome |
|---|---|---|
| **Phaser 3 + TypeScript + Vite** | Built-in scenes, input, cameras, audio, particles, render textures and WebGL batching. TypeScript gives safe refactors for agent-driven development, and Vite gives a fast dev server and a static build. | **Chosen** |
| PixiJS + custom engine | A faster raw renderer, but scenes, input, audio and cameras would all have to be built by hand. More code for agents to get wrong. | Rejected |
| Vanilla Canvas 2D, no build step | Simplest setup, but no GPU batching or lighting. 150 enemies, particles and lighting at 144 FPS is at risk. | Rejected |

| Art and audio source | Outcome |
|---|---|
| **Generated in code**: pixel sprites defined in TypeScript and baked to textures at boot, and sound effects and music synthesized with Web Audio | **Chosen by the user.** Agents can produce and refine everything unattended (needed for workflow steps 6 and 8). The download stays tiny, and real assets can replace it later. |
| Free CC0 asset packs | Rejected. They need a human to curate them, and they clash with the spec's palette. |
| User-supplied art | Rejected for v1. It would block the art phase. |

## A2. Tech Stack

- **Language:** TypeScript (`strict: true`), ES modules.
- **Engine:** Phaser 3 (latest 3.x), WebGL renderer with a Canvas fallback left at Phaser's default.
- **Build:** Vite. `npm run dev` (dev server), `npm run build` (static files in `dist/` with relative paths, `base: './'`), `npm run preview` (serves `dist/` locally).
- **Tests:** Vitest for all non-Phaser code. `npm test` must pass before any task is considered done.
- **Quality:** ESLint + Prettier, plus `npm run typecheck` (`tsc --noEmit`).
- **No runtime dependencies besides Phaser.** No backend.
- **"Opened locally"** (spec section 4) means `npm run preview` or any static file server. Opening `index.html` straight from the file system (`file://`) is not supported, because ES modules require a server.

## A3. The Core Architectural Rule: Simulation Is Separate From Presentation

```
            ┌──────────────── pure TypeScript, no Phaser imports, fully unit-tested ───────────────┐
 Input ───► │  sim/  (World state + systems, fixed 60 Hz step, seeded RNG)  ──emits──► GameEvents  │
            │  data/ (all tuning: spells, enemies, waves, ranks, balance)                          │
            │  meta/ (save, rank, high scores, settings)     core/ (math, rng, grid, events)       │
            └──────────────────────────────────────────────────────────────────────────────────────┘
                        │ read-only state snapshot + events
                        ▼
            ┌──────────── Phaser layer ─────────────┐
            │ scenes/  render/  art/  audio/  ui/   │  (views, effects, sound, HUD, menus)
            └───────────────────────────────────────┘
```

- **The `sim/` layer owns all game rules.** It never imports Phaser. Given the same seed and the same inputs, it produces the same result.
- **The Phaser layer only displays.** It reads the world state every frame, interpolates positions, and reacts to `GameEvents` with visuals and sound. It never changes game state directly. It sends player intent (movement vector, Surge pressed, card chosen) into the sim through an `InputState` object.
- **Why:** game logic can be tested headlessly and quickly (balance simulations, regression tests), and the overnight Ralph loop can verify behavior without a browser.

## A4. Game Loop and Timing (144 Hz support)

- **Fixed timestep simulation at 60 Hz** (`SIM_DT = 1/60 s`) driven by an accumulator inside the Phaser `update`. There are at most 5 sim steps per frame, to avoid a spiral of death after a tab stall.
- **Render interpolation:** every moving entity stores `prevX/prevY` and `x/y`. Views draw at `lerp(prev, curr, alpha)`, where `alpha = accumulator / SIM_DT`. This gives smooth motion at 144 Hz (or any refresh rate) and **identical gameplay at every frame rate** (spec section 4).
- Phaser runs uncapped at the display's refresh rate (`fps: { target: 144, forceSetTimeOut: false }`, which follows requestAnimationFrame).
- **Pausing** (the pause menu, tab blur) stops sim steps entirely. Rendering continues so menus can animate.
- **Level-up is different:** it is a sim phase (`'levelup'`). The sim keeps stepping, but only the level-up system runs (it processes card and reroll input). Every other system is skipped, so the world is frozen. `World.resumePhase` remembers whether to return to `wave` or `breather`.

## A5. Folder Structure

```
src/
  main.ts                 Phaser game config, scene registration
  core/                   (pure) vec2 math, seeded RNG (mulberry32), SpatialGrid, EventBus<GameEvents>, pools
  data/                   (pure) balance.ts, spells.ts, passives.ts, enemies.ts, waves.ts, ranks.ts, map.ts
  sim/                    (pure) world.ts (World type + factory), systems/*.ts, runConfig.ts
  meta/                   (pure, Phase 5) save.ts, migrations.ts, rank.ts, highscores.ts, settings.ts, storage.ts
  scenes/                 Boot, MainMenu, Game, Hud, LevelUp, Pause, GameOver, HighScores, Progression, Settings
  render/                 entity views, effects, lighting, camera, layers
  art/                    (Phase 4) palette.ts, sprite definitions, texture baker
  audio/                  (Phase 4) synth engine, sfx definitions, music sequencer
  ui/                     shared pixel UI widgets (buttons, bars, cards, text)
tests/                    mirrors src/ for pure modules (vitest)
```

## A6. World Model (sim)

The design is data-oriented but stops short of a full ECS.

```ts
interface World {
  time: number; tick: number; rng: Rng;
  phase: 'wave' | 'breather' | 'levelup' | 'gameover';   // 'breather' is also used before wave 1 ("GET READY", 2 s)
  resumePhase: 'wave' | 'breather';                      // phase to return to after level-ups
  view: Rect;                     // the sim's own camera model (see A10)
  player: Player;                 // pos, prevPos, vel, hp, maxHp, iframes, stats, spells, passives, surge
  enemies: Pool<Enemy>;           // pooled; Enemy has kind, pos, prevPos, vel, hp, maxHp, radius, status, ai state
  projectiles: Pool<Projectile>;
  areas: Pool<AreaEffect>;        // flame trail segments, explosions, nova rings
  pickups: Pool<Pickup>;          // xp orbs, herbs, lodestones, flasks
  props: Prop[];                  // crystals, urns (Phase 3)
  wave: WaveState;                // number, toSpawn, alive, spawnTimer, breatherTimer
  run: RunStats;                  // kills by kind, score, level, xp, damage per spell
  config: RunConfig;              // unlocks, rerolls, starting bonuses, permanent mods (see A8)
  grid: SpatialGrid;              // rebuilt each step for enemies
  flow: FlowField;                // enemy navigation toward the player
  events: GameEvent[];            // emitted this step, drained by the Phaser layer
}
```

- **Systems** are plain functions `(world, input, dt) => void`, run in a fixed order defined in `sim/step.ts`:
  `input → player movement → spells → projectiles/areas → enemy AI → enemy movement & separation → collisions/damage → deaths & drops → pickups → status effects → surge → waves/spawning → score/xp → level-up check`.
- **Entity IDs** are numeric and stable for an entity's lifetime, so views can map an id to a sprite. Pools reuse slots and assign new IDs on reuse.

## A7. GameEvents (the contract between the sim and presentation)

A single discriminated union in `core/events.ts`, extended phase by phase. Phase 1 defines:

`RunStarted, WaveStarted{wave, spawnAreas}, WaveCleared{wave}, BreatherTick{secondsLeft}, EnemySpawned{id, kind}, EnemyHit{id, x, y, amount, element}, EnemyKilled{id, kind, x, y, killedBy}, PlayerHit{amount, sourceKind}, PlayerDied, SpellCast{spell, x, y, dir}, ProjectileExploded{x, y, radius, element}`

- **`killedBy`** is a `KillSource = SpellId | 'crystal' | 'burst' | 'flask' | 'self'` (`'self'` means a Rotbloat that burst after swelling).
- **Every death gives full rewards:** XP orb, score, Surge and Rank XP, whatever the source.
- `run.damageBySpell` records only damage from `SpellId` sources.
- Positions are included in events so the presentation layer never needs to look up an entity that may already have been returned to its pool.

Later phases add events (for example `LevelUpOffered`, `CardChosen`, `SurgeReady`, `SurgeActivated`, `PickupCollected`, `CrystalDetonated`, `BossTelegraph`, `BossSummon`). **Event names and payloads are append-only.** A phase may add fields but must not rename existing ones.

## A8. RunConfig (the contract between meta and the sim)

```ts
interface RunConfig {
  seed: number;
  unlockedSpells: SpellId[];      // the card pool
  unlockedPassives: PassiveId[];
  rerollsPerRun: number;
  startingBonuses: { surgeFill: number; fireballStartLevel: number };
  permanentMods: StatMods;        // e.g. { maxHpPct: 5, cooldownPct: 5, moveSpeedPct: 5, damagePct: 5 }
}
```

- `RunConfig.devDefault()` unlocks everything, with **2 rerolls** (so reroll UI is testable) and no starting bonuses or mods. Phases 1 to 4 run with it. Unit tests build their own configs as needed.
- In Phase 5, `meta/rank.ts` builds the real RunConfig from the save.

## A9. Coordinates, Resolution and Scaling

- **Game canvas:** 1280×720, `Phaser.Scale.FIT`, `autoCenter: CENTER_BOTH`, `pixelArt: true`, `roundPixels: true`.
- **Art scale:** pixel art is authored at 1× and displayed at **2×**, so 1 art pixel = 2 canvas pixels. The visible area is 640×360 art pixels.
- **World units are canvas pixels.** The map is **3200×1920** (2.5 × 2.67 screens), built on a **32 px tile grid** (16 art-px tiles at 2×): 100×60 tiles.

## A10. Collision and Navigation

- **Shapes:** every entity is a circle. Static obstacles are axis-aligned rectangles (from `data/map.ts`), also stamped into a tile-level `blocked` grid.
- **SpatialGrid:** uniform 64 px cells rebuilt every sim step. It is used for enemy–enemy separation, projectile and area hit queries, and "nearest enemy" targeting. A query visits only nearby cells.
- **Enemy navigation:** a **flow field** over the 32 px tile grid, recomputed by breadth-first search outward from the player's tile at about 6 Hz (and immediately when the player changes tile, rate-limited). Each enemy steers along the field direction of its tile, blended with **separation** from neighbours (boids-style) so hordes spread naturally around obstacles. With no line-of-sight obstacle between an enemy and the player, the enemy steers directly at the player.
- **Static resolution:** after moving, circles are pushed out of overlapping rectangles. The player gets the same treatment.
- **Sim camera model (`World.view`):** a 1280×720 rectangle centred on the player and clamped to the map bounds, recomputed every sim step. Sim rules that mention the screen (off-screen spawning, the Holy Flask's "on screen") use this rectangle, which keeps the sim deterministic and Phaser-free. The Phaser camera smoothly lerps toward the same rectangle, and the 64 px margin in the spawn rule absorbs the lerp lag.
- **Spawn areas** are **on-map** entry zones: a 64 px band inside the map edge at each road or gate end (N, S, E, W). Enemies spawn inside them and are subject to the normal map clamp and flow field.

## A11. Testing Strategy (all phases)

- **Unit tests** (Vitest) for every pure module: math, grid, flow field, each system, data validation (for example, every spell has 5 levels), and the card draw.
- **Headless simulation tests:** `sim/headless.ts` runs a World with a scripted bot input (circle-strafe) for N waves at maximum speed. These give regression and balance smoke tests, such as "the bot clears waves 1 to 3 with Fireball only" and "the wave 10 boss spawns".
- **Determinism test:** the same seed and inputs give an identical world hash after 3,000 ticks.
- **Browser smoke test (automated):** one Playwright test (`npm run test:e2e`) launches the built game headless in Chromium, starts a run, simulates movement keys for 20 s and asserts: no console errors, the canvas renders non-blank frames, the HUD wave counter advances, and a screenshot is saved to `test-results/`. This is the automated stand-in for "browser checks" in every phase's exit criteria.
- **Owner checkpoints:** anything that needs a person (the feel of controls, art quality, 144 FPS on the owner's RTX 4070, playtesting the difficulty targets) is **not** a blocker for unattended work. Each phase appends those items to `docs/acceptance/owner-checkpoints.md` as unchecked boxes, for the owner to verify between workflow steps. Automated exit criteria still must pass.

## A12. Debug and Performance Tooling

- `?debug=1` URL flag, or the F3 key in dev builds: an overlay showing FPS (current and the 1% low), frame time, sim step time, and entity counts by pool. Hitboxes and flow-field arrows can be toggled.
- `?stress=1`: spawns enemies up to the cap (150) with every spell at maximum level, to profile the worst case.
- `?seed=N`: a fixed RNG seed for reproducing bugs.

---

# Part B: Phase 1 Deliverable, Foundation and Core Loop

**Goal:** a playable loop. Move, Fireball kills Shamblers that come in waves, the player can die, and a run can restart. Visuals are simple placeholder shapes. The architecture in Part A is in place, with the test harness running.

## B1. Scope

1. **Project scaffold:** Vite + TypeScript + Phaser + Vitest + ESLint/Prettier, the npm scripts from A2, and the folder layout from A5. A README covers how to run it.
2. **Core modules:** `vec2`, `Rng` (seeded), `Pool<T>`, `SpatialGrid`, `EventBus`, `FlowField`.
3. **Fixed-step loop and interpolation** (A4) inside `GameScene`.
4. **Input:** WASD and arrow keys produce a normalized 8-direction vector, plus Escape (pause toggle) and Space (Surge, wired in Phase 2). It is mapped into `InputState`.
5. **Player:** movement with acceleration and deceleration (`data/balance.ts`: base speed 200 px/s, acceleration time about 0.08 s, *tunable*), collision with obstacles and the map bounds, 100 HP, 0.5 s invulnerability after a hit, knockback, death.
6. **Map, greybox:** `data/map.ts` defines the Hollow Crossroads layout as a list of obstacle rectangles (chapel center, well, stalls, carts, graveyard fences, standing stones), four spawn areas (N, S, E, W road and gate ends, each an off-map rectangle plus an entry point), and placeholder spots for crystals and urns, used in Phase 3. It is rendered as flat colored rectangles.
7. **Camera:** follows the player smoothly (lerp), clamped to the map bounds.
8. **Shambler enemy:** flow-field steering plus separation, contact damage (10, *tunable*) gated by the player's invulnerability, base HP 20, speed 70 px/s, *tunable*.
9. **Fireball, spell level 1 only:** auto-targets the nearest enemy within 450 px every 1.0 s, a projectile at 420 px/s that explodes on impact for 12 damage in a 40 px radius *(tunable)*. Phase 2 generalises it into the spell framework. Phase 1 builds it directly but places it at `sim/spells/fireball.ts` so it can be absorbed.
10. **Waves (basic):** `sim/systems/waves.ts` uses wave 1 with about 25 Shamblers, a linear count increase (+6 per wave), a gradual HP increase (+8% per wave), and a 1.5 s spawn interval decreasing per wave. The run opens with a 2 s "GET READY" breather. Spawn points are chosen inside the spawn areas (A10) and must be **outside `World.view` expanded by 64 px and more than 500 px from the player**. This is the final rule, which Phase 3 keeps. There is a concurrent cap of 150. The wave clears at 0 alive and 0 to spawn, followed by a **5 s breather** and the next wave. The full wave composition comes in Phase 3.
11. **Placeholder HUD** (Phaser text): HP, wave, enemies remaining, breather countdown.
12. **Game over (placeholder):** "YOU DIED · Wave N · Press Enter to restart". It restarts a fresh run with a new seed.
13. **Pause (placeholder):** Escape freezes the sim and shows "PAUSED". The game auto-pauses on `blur` / `visibilitychange`.
14. **Debug overlay and URL flags** (A12).

## B2. Out of Scope for Phase 1

XP, level-ups, the other spells, passives and Surge (Phase 2) · other enemies, the boss, crystals, urns and pickups (Phase 3) · real art, lighting, particles and audio (Phase 4) · menus, saving and rank (Phase 5).

## B3. Exit Criteria

- `npm test`, `npm run typecheck`, `npm run lint` and `npm run build` all pass.
- A headless test: a circle-strafing bot with Fireball clears wave 1, and the run state machine reaches `gameover` when HP hits 0.
- A determinism test passes.
- The Playwright smoke test (A11) passes.
- A headless test: the sim step with 150 Shamblers averages under 2 ms (measured in Vitest with `performance.now()`, as a regression guard).
- **Owner checkpoints added:** smooth movement, Shamblers path around the chapel and carts rather than sticking, and `?stress=1` with 150 Shamblers holds 144 FPS on the owner's machine.

## B4. Left to the Implementer

The exact acceleration curve, camera lerp factor and the greybox colors; the internal organisation of the flow-field code; the ESLint rule set (start from the recommended TypeScript rules).
