# WAVE RUSH: Design Phase 5, Meta, Menus and Release

**Spec:** [docs/specs/waverush-spec.md](../../specs/waverush-spec.md), sections 4, 11, 12, 13 and 17
**Depends on:** Phases [1](waverush-design-phase-1-foundation.md) to [4](waverush-design-phase-4-art-audio-feel.md)
**Date:** 2026-12-18

**Goal:** turn the game into a finished product. Persistent Rank and unlocks feed real `RunConfig`s, saving is robust with export and import, high scores and stats are recorded, every menu screen exists, first-run hints and automatic quality scaling are in place, and the release build is verified against the spec's acceptance criteria.

---

## 1. Save System (`src/meta/`)

- **Settings:** Phase 4 created the `Settings` model and in-memory store (`meta/settings.ts`). Phase 5 persists it inside `SaveData.settings` and builds the Settings screen.
- **Storage adapter:** `storage.ts` wraps `localStorage` behind `{ load(): string|null; save(s: string): void }`. Every call is wrapped in try/catch. If storage is unavailable (private mode or blocked), the game runs with an in-memory save and shows a small "Progress can't be saved in this browser" notice in Settings.
- **Key:** `waverush.save.v1` (this key stays fixed; versioning is inside the data).
- **Schema:**

```ts
interface SaveData {
  version: number;                 // schema version, starts at 1
  rankXp: number;                  // total lifetime Rank XP (rank is derived from it)
  highScores: HighScore[];         // top 10: { score, wave, kills, spells: SpellId[], date: ISO }
  stats: { totalKills: number; bestWave: number; runsPlayed: number; spellDamage: Record<SpellId, number> };
  settings: { master: number; music: number; sfx: number; muted: boolean;
              screenShake: boolean; reducedFlashing: boolean; graphics: 'high'|'low'|'auto' };
  flags: { seenHints: string[] };  // first-run hint IDs already shown
}
```

- **Derived data, not stored:** rank (from `rankXp` through the rank curve), unlocks (from rank through `data/ranks.ts`) and the most-used spell (the maximum of `spellDamage`). Storing only primary data means future rank-table changes can't corrupt saves.
- **Migrations:** `migrations.ts` holds an ordered list `[{from: 1, to: 2, migrate(d)}, …]`. On load: parse, then apply migrations until the current version, then validate with a hand-written schema guard that fills defaults for missing fields. **Saves are never deleted on failure.** A corrupt save is copied to `waverush.save.corrupt.<timestamp>` and the game starts fresh with a notice. This meets the spec section 2 "lost progress" anti-goal.
- **When it writes:** at game over (after awarding Rank XP), on every settings change, and when hints are dismissed. There are no writes mid-run.
- **Export:** `base64(JSON) + "." + checksum` (FNV-1a hash of the JSON, in hex), shown in a selectable text box with a "Copy" button (Clipboard API, with a select-all fallback).
- **Import:** paste, verify the checksum, parse, migrate and validate, then a confirmation dialog ("Replace your current progress (Rank n) with this save (Rank m)?"). Invalid codes show a friendly error and never touch the existing save.
- **Reset:** a two-step confirmation that replaces the save with defaults (settings are kept).

## 2. Rank and Unlocks (`meta/rank.ts`, `data/ranks.ts`)

- **Rank XP awarded per run:** `kills by kind × xp weights (Shambler 1, Ghoul 2, Rotbloat 5) + Σ waves cleared (10 × w) + 500 per boss kill` *(tunable)*. Every kill counts, whatever its `killedBy` source.
- **Rank curve:** `rankXpToReach(r) = round(400·(r−1)^1.5)` *(tunable)*: rank 2 = 400, rank 3 ≈ 1,131, rank 4 ≈ 2,078, rank 6 ≈ 4,472, rank 20 ≈ 33,130. A first run dying around wave 7 earns about 600 Rank XP, which reaches rank 2. Rank 6 arrives within roughly 5 to 8 runs as runs improve. A unit test checks these anchor values.
- **Rank cap:** level 20 for unlocks. Rank XP keeps accumulating and is displayed.
- **`data/ranks.ts`** holds the spec section 13 table as data: `{ rank, unlocks: { spells?, passives?, rerolls?, surgeFill?, fireballStartLevel?, mods? }, label }`.
- **`buildRunConfig(save, seed)`** folds every row up to the current rank into a `RunConfig` (Phase 1, A8). Rows that replace earlier values use explicit replacement, for example rerolls 1 → 2.
- **Game-over Rank flow:** compute the awarded XP breakdown, add it to `rankXp`, find the ranks crossed, list the new unlocks, save, and show them.

## 3. High Scores and Stats

- **Insert:** sort by score descending, keep the top 10. A run qualifies if it beats the 10th entry or the table has fewer than 10 entries.
- **New-best detection** compares against the previous best score and best wave *before* updating.
- **Stats update** at game over: `totalKills += run kills`, `bestWave = max(...)`, `runsPlayed++`, and `spellDamage += run.damageBySpell`.

## 4. Scenes and Flow

```
Boot (bake art, init audio-on-gesture) ──► MainMenu ──Play/Enter──► Game (+Hud overlay)
   MainMenu ──► HighScores | Progression | Settings ──Back──► MainMenu
   Game ──Esc──► Pause (Resume | Restart* | Settings | Quit to Menu*)    * = confirm dialog
   Game ──levelup──► LevelUp overlay ──► Game
   Game ──PlayerDied──► GameOver (Play Again ⏎ | Main Menu)
```

- **MainMenu:** the title "WAVE RUSH" in a large generated pixel logo over a slowly animated, dim view of the Hollow Crossroads (the real map with a few wandering Shamblers and fog). It has a **Play** button (focused by default, and Enter starts), a best score and best wave line, a rank badge with a mini XP bar, and High Scores, Progression and Settings buttons. Reaching it from load takes under 2 s *(spec section 17, criterion 1)*.
- **Progression:** the current rank, a Rank XP bar showing "n / m to next", and the unlock table (spec section 13) with reached rows lit and future rows dimmed with a lock icon. It also lists lifetime stats.
- **HighScores:** the top-10 table, with the spell icons used in each run.
- **Settings:** sliders (master, music, SFX), mute, screen shake, reduced flashing, Graphics `Auto / High / Low` (default **Auto**), Export, Import, Reset. Changes apply immediately and save.
- **Pause:** a dimmed, frozen game with the current build (spell and passive icons with levels), the current wave and score, and the menu buttons.
- **GameOver:** "YOU DIED", then a staged reveal: wave reached, kills, score with a NEW BEST callout, final build with damage per spell, Rank XP breakdown lines counting up, the Rank bar filling (looping through rank-ups) and unlock cards popping in. **Play Again** is focused (Enter starts) and Main Menu is also available. Pressing Enter while the animation is still running skips it to the end.
- **Keyboard and mouse:** every menu supports mouse and keyboard (arrows or WASD to move focus, Enter to confirm, Esc to go back).
- **Shared UI kit** (`src/ui/`): pixel buttons, sliders, toggles, panels, the confirm dialog and focus handling. Everything uses the Phase 4 bitmap font and palette.

## 5. First-Run Hints and Contextual Tips

- **Hint IDs:** `move` (wave 1 of the first run: "WASD to move · Your spells cast themselves", fades after 2 s of movement), `firstLevelUp` ("Pick one. Spells and passives stack."), `firstSurge` ("SURGE ready! Press SPACE"), `firstBoss` ("Dodge the charge into a wall to stun it").
- Each hint shows once ever and is stored in `flags.seenHints`. Hints never block input or pause the game. The level-up hint appears on the card screen.

## 6. Automatic Quality Scaling

- **Graphics `auto`:** `render/quality.ts` (Phase 4) is driven by an FPS monitor sampling a 2 s rolling average frame time.
  - If the average stays below 55 FPS for 3 s, `effectsScale` drops one step (1.0 → 0.75 → 0.5 → 0.25, then the Low tier).
  - If it stays above (display refresh × 0.95) for 10 s, it raises one step back toward High.
  - Hysteresis prevents oscillation.
- **On the owner's machine** (144 Hz, RTX 4070), auto must stay at High throughout the stress test (spec section 17, criterion 11).
- **High and Low** fix the tier and turn the monitor off. Gameplay, telegraphs and readability are never touched (spec section 4).

## 7. Release and Deployment

- `npm run build` produces `dist/` with relative paths. It is checked by serving it with `npm run preview` and with a plain static server.
- **Size budget:** total `dist/` under 3 MB, gzip under 1.5 MB (it will mostly be Phaser, since there are no binary assets).
- **Deployment target:** the README documents hosting the static files on any host. A GitHub Pages GitHub Actions workflow (`.github/workflows/deploy.yml`) is included, triggered manually or on tags, not on every push.
- **Browser checks:** current Chrome, Edge, Firefox and Safari. The game boots, audio resumes after the first input, saves persist, and export and import work.

## 8. Acceptance Verification

The final task in this phase also consolidates `docs/acceptance/owner-checkpoints.md` from every phase. It walks spec section 17's criteria 1 to 12 and records the results in `docs/acceptance/v1-checklist.md`, marked pass or fail with notes:

- Criteria 1 to 10 are checked by automated tests where possible, and the rest manually.
- Criterion 11 (performance) uses a Playwright run with Chrome CPU throttling (4× slowdown) and `?stress=1` as an automated stand-in for the minimum laptop, verifying that Auto quality settles at or above 60 FPS. The 144 FPS check on the owner's machine is an owner checkpoint.
- Criterion 12 (difficulty targets) uses `npm run balance` for gross balance, then **owner playtesting**, recorded in the checklist.

## 9. Events and Tests

- **Events consumed:** `RunStarted, PlayerDied, WaveCleared, BossKilled, SurgeReady, LevelUpOffered` (for hints) plus run stats from `World.run`.
- **Unit:** save round-trip, every migration path (including a synthetic v0 → v1 fixture), corrupt-save quarantine, the storage-unavailable fallback, export and import with checksum (good, tampered and garbage input), the rank curve, `buildRunConfig` for every rank 1 to 20 (matching the spec table exactly), high-score insertion and ties, stats update, the hint once-only logic, and the quality controller state machine (fed with synthetic frame times).
- **Exit criteria:** everything in section 8 passes, `npm test`, `typecheck`, `lint` and `build` are green, and the checklist is committed.

## 10. Left to the Implementer

Menu animation timings, exact slider styling, the main-menu background composition, and the copy wording beyond what's specified here.
