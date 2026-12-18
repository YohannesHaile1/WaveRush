# WAVE RUSH: Design Phase 4, Art, Audio and Feel

**Spec:** [docs/specs/waverush-spec.md](../../specs/waverush-spec.md), sections 6, 7, 8, 9, 12, 14 and 15
**Depends on:** Phases [1](waverush-design-phase-1-foundation.md) to [3](waverush-design-phase-3-enemies-world.md). Consumes the `GameEvents` stream only and never changes sim rules.
**Date:** 2026-12-18

**Goal:** replace every placeholder with generated pixel art, lighting, particles, a final HUD and synthesized audio, so the game looks and sounds like the spec. All art and audio is **generated in code** (user decision). No binary asset files are required.

---

## 0. Settings Model (pulled forward from Phase 5)

Phase 4 creates `meta/settings.ts`: the `Settings` type (the same shape as `SaveData.settings` in Phase 5), defaults, and an in-memory `SettingsStore` with change listeners. Screen shake, reduced flashing, the audio buses and the quality tier all read from it. Phase 5 adds persistence and the Settings screen on top. Until then, defaults apply and dev URL flags (`?shake=0`, `?flash=reduced`, `?gfx=low`) can override them.

## 1. Rendering Layers (Phaser depth order, bottom to top)

| Depth | Layer | Contents |
|---|---|---|
| 0 | Ground | Baked tilemap texture: cobbles, grass, dirt, graveyard soil |
| 10 | Decals | Scorch marks, frost patches, remains (capped and fading) |
| 20 | Ground effects | Flame trail, nova rings, crystal glow pools |
| 30 | Shadows | Soft ellipse under every entity |
| 40 | Entities | Enemies, pickups, urns, crystals, props (y-sorted within the layer) |
| 45 | Player | Always drawn above enemies, with a 1-art-px light outline |
| 50 | Projectiles and air effects | Fireballs, lightning, ice crystals, explosions |
| 60 | **Telegraphs** | Charge paths, slam rings, Rotbloat swell glow. **Always above spell effects** (spec section 14 readability). |
| 70 | Lighting | Darkness render texture with lights cut out (section 4) |
| 80 | Fog and vignette | Scrolling fog sprites and the vignette overlay |
| 90 | World UI | Edge spawn arrows, pickup labels |
| — | HUD scene | A separate overlay scene (section 6) |

The player outline (depth 45) and the telegraphs (depth 60) must stay readable after the lighting layer. They use an additive "light marker" so they're never fully dark (section 4).

## 2. Procedural Pixel Art System (`src/art/`)

- **`palette.ts`:** a fixed palette of about 32 named colors derived from spec section 14 (charcoal and slate night tones, mossy olive and brown, sickly greens for the undead, fire orange and red, ice cyan, lightning yellow-white, XP teal, health red, UI neutrals). **Every sprite must use only palette indices.** A unit test enforces this.
- **Sprite definitions:** each sprite frame is an array of strings, one character per art pixel, mapped to a palette entry via a per-sprite legend.

```ts
export const shamblerWalk: SpriteDef = {
  legend: { '.': null, 'k': 'outline', 'g': 'zombieGreen', 'G': 'zombieGreenDark', 'r': 'rotRed' },
  frames: [ [ '....kkkk....', '...kggggk...', /* … 16 rows … */ ], /* frame 2..4 */ ],
};
```

- **Baker:** `BootScene` turns every `SpriteDef` into a Phaser texture atlas (canvas → `textures.addSpriteSheet`) once at load time. Animations are registered from frame lists.
- **Helpers for code-authored art:** `mirror()`, `recolor(def, map)` (palette swaps for variants or the golden urn), `outline(def)` (adds a 1 px outline automatically), and a `shade()` that applies top-left lighting to a flat silhouette. These keep the sprites consistent and quick for agents to write.
- **Sprite sizes (art pixels):** player 16×16 (idle 2 frames, walk 4, cast flourish 2, hit 1, death 4), Shambler 16×16, Ghoul 14×16, Rotbloat 20×20 (plus 3 swell frames), Abomination 48×48 (walk 4, telegraph 2, charge 2, stunned 2, slam 3, summon 2, death 6), crystal 10×14 (+ glow), urn 10×10 (normal and golden), pickups 8×8, XP orbs 4/6/8 px.
- **Tiles:** 16×16 art-px tiles (cobble ×3 variants, grass ×3, dirt ×2, graveyard soil, edge transitions). The map's ground layer is drawn once into one large render texture at load.
- **Props:** chapel (a large multi-tile structure, with a top-down roof and walls), well, market stalls, carts, fences, gravestones, dead trees and standing stones. Each is a sprite matching its collision rectangle in `data/map.ts`.
- **Quality bar:** clean silhouettes, readable at 2×, consistent light direction and a limited palette. Each enemy type is distinct by silhouette *and* hue (spec section 9).

## 3. Visual Effects (`src/render/effects/`)

- **Particles** through Phaser particle emitters, using small generated textures (a soft dot, a spark, an ember, a shard, a puff):
  - Fireball: an ember trail and an explosion burst with smoke.
  - Ice: shard sparkle and frost burst.
  - Lightning: an animated polyline bolt redrawn each frame with jitter, plus impact sparks.
  - Flame Trail: flickering flame sprites per segment.
  - Frost Nova: an expanding ring with a shard burst.
  - Deaths: ash or bone fragment bursts per enemy kind. The Rotbloat burst is a green toxic cloud. Crystals detonate with an arcane shatter.
- **Hit feedback:** enemies flash white for 2 frames on `EnemyHit`, with a tiny knockback nudge in the view only. *(The sim already applies knockback where specified.)*
- **Screen shake** on explosions, crystal blasts, boss attacks and player hits. Scaled by event size and turned off by the setting.
- **Decal budget:** at most 120 decals. The oldest fade out first.
- **Reduced flashing** (Phase 5 setting): caps full-screen flashes, lowers particle brightness and alpha, and replaces white hit flashes with a tint.

## 4. Lighting, Fog and Vignette

- **Darkness pass:** a screen-sized `RenderTexture` filled with the night tint (about 70% dark slate). Each frame, **lights are erased into it** using pre-generated radial-gradient light stamps, then it is drawn over the world with a MULTIPLY-like blend. This is cheap (one RT plus N stamps) and gives the "magic lights up the dark" look.
- **Light sources:** the player's soft personal light (always on, so the player is always visible), lanterns near the chapel (flickering), the moonlight base level, and every spell projectile, explosion, flame trail segment, crystal, XP orb cluster and Surge aura, in their element color.
- **Light budget:** 96 lights per frame. When more exist, the dimmest and farthest are culled.
- **Fog:** 2 to 3 large, soft, generated noise sprites scrolling slowly with parallax, at low alpha.
- **Vignette:** a static generated radial overlay. On low health it pulses red (spec section 7), synced with the heartbeat sound.
- **Surge visual:** a warm golden aura light around the player, a slight color-grade tint over the screen, and motion trail afterimages on the player.

## 5. Quality Tiers

`render/quality.ts` exposes `QualityTier = 'high' | 'low'` and a numeric `effectsScale` from 0.25 to 1.

| Setting | High | Low |
|---|---|---|
| Light budget | 96 | 32 |
| Particle emit scale | 1.0 | 0.4 |
| Fog layers | 3 | 1 |
| Decal cap | 120 | 40 |

Telegraphs, the player outline, enemy sprites and the HUD are **never** reduced. Phase 5 adds the automatic FPS-based adjustment and the settings toggle. Phase 4 builds the tiers and the hooks.

## 6. HUD and Callouts (`scenes/HudScene.ts`)

The final HUD follows the spec section 12 layout:

- A full-width XP bar along the top, labelled `LV n`.
- **Top left:** a heart icon and HP bar with numbers.
- **Top center:** `WAVE n`, `ENEMIES: n`, and on boss waves a wide boss HP bar with the boss name.
- **Top right:** score with a count-up tween.
- **Bottom left:** the Surge meter, which pulses and shows a "SPACE" key glyph when full.
- **Bottom right:** spell slots (4) and passive slots (3) as generated 16×16 icons with level pips. Spells show a cooldown sweep driven by `cooldownLeft / cooldown`.
- **Callouts:** wave banners (slam-in and fade), "LEVEL UP!", "WAVE CLEARED", "BOSS INCOMING" (red, with a shake), pickup labels floating up, and edge arrows for the active spawn areas.

**Pixel font:** a generated bitmap font. Glyphs are authored as 5×7 art-px strings in `art/font.ts` and baked into a Phaser `BitmapText` font. It covers A–Z, 0–9 and the punctuation used.

**Card UI (`LevelUpScene` final look):** three large framed cards with an element-colored border, an icon, the name, "NEW" or "Lv 2 → 3", and the description. Hover and keyboard focus are highlighted. Rerolls show at the bottom.

## 7. Audio (`src/audio/`)

All audio is synthesized with the Web Audio API. There are no audio files.

- **Engine:** one `AudioContext` created or resumed on the first user input (spec section 15). Gain buses run `master → music / sfx / ambience`, with volumes from settings (Phase 5).
- **SFX synthesis:** each sound effect is a small recipe: oscillators (sine, square, saw, triangle) plus a noise buffer, ADSR envelopes, pitch sweeps, filters (low-pass, band-pass) and an optional distortion curve. Each sound plays with ±5% random pitch so repeats don't sound identical.
  - Spells: fireball whoosh and boom, ice chimes, lightning crackle, flame hiss, nova shimmer.
  - Enemies: groans, Ghoul screech, Rotbloat swell (a rising bubbling tone), burst, boss roar and slam thud.
  - Events: wave bell (a struck metallic FM tone), wave clear, level-up chime, card select, an orb tick (pitch rising with rapid pickups and resetting after 0.5 s idle), pickups, Surge ready and activation, and a heartbeat.
- **Voice limiting:** at most 32 simultaneous SFX voices, with per-sound caps (for example, at most 4 concurrent fireball booms and at most 1 orb tick per 30 ms). The oldest voice is stolen first. This stops dozens of casts from turning into noise (spec section 15).
- **Distance attenuation:** enemy sounds are quieter the farther they are from the player, and silent off-screen beyond 900 px.
- **Ambience:** a looping generated noise bed (wind, filtered) plus random one-shots (crow caw, creak, distant bell, distant moans) every 4 to 12 s.
- **Music:** a procedural sequencer (`audio/music.ts`) with a lookahead scheduler on `AudioContext.currentTime`. It plays dark minor-key patterns built from layers: drone pad, percussion, bass ostinato, lead motif.
  - **Intensity 0–3** comes from `wave number + enemies on screen`, and layers fade in and out across 2 s crossfades.
  - The breather drops to intensity 0, and the **boss theme** is a distinct pattern set used while the boss is alive.
  - Patterns are data (note arrays) so they can be tuned.
- **Mixing defaults:** music −12 dB, SFX −6 dB, ambience −18 dB relative to master *(tunable)*.

## 8. Tests and Exit Criteria

- **Unit:** every sprite uses only palette indices and has a consistent frame size per animation. Every frame row has the right width. The sprite legend characters all resolve. Sound recipes are valid (no NaN parameters). The voice-limit logic and the music intensity mapping work.
- **Automated:** the Playwright smoke test passes and saves screenshots of the menu-less run, a level-up screen and a stress frame for review.
- **Owner checkpoints (added to `docs/acceptance/owner-checkpoints.md`):**
  - Every entity, prop, tile and spell shows generated art.
  - Lighting, fog and the vignette work.
  - Telegraphs stay readable above the heaviest effects.
  - The HUD matches the spec layout.
  - Every listed sound plays, and voice limiting holds up under the stress run.
  - Music intensifies, and the boss theme triggers.
- **Performance (owner checkpoint):** `?stress=1` at **High** quality with all spells at level 5 and 150 enemies holds **144 FPS** on the owner's machine (RTX 4070, 144 Hz).

## 9. Left to the Implementer

The pixel-level art of each sprite (within the palette, sizes and quality bar above); particle parameters; exact sound recipes and music patterns; the exact light colors and radii.
