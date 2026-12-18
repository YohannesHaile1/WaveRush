# WAVE RUSH: Design Phase 2, Build System

**Spec:** [docs/specs/waverush-spec.md](../../specs/waverush-spec.md), sections 5, 7, 8 and 12
**Depends on:** [Phase 1](waverush-design-phase-1-foundation.md) (shared architecture, Part A)
**Date:** 2026-12-18

**Goal:** the full in-run power curve. Enemies drop XP orbs, levelling up pauses for a pick-1-of-3 card draw, and all 5 spells, 4 passives, status effects and Surge work. Visuals are still placeholders. Phase 4 makes them pretty.

---

## 1. Stats and Modifiers

A single `PlayerStats` block is the only source every system reads for player-derived numbers.

```ts
interface PlayerStats {
  maxHp: number; moveSpeed: number;
  cooldownMult: number;   // multiplies every spell cooldown (lower = faster)
  damageMult: number;     // multiplies all spell damage
  pickupRadius: number;   // px
}
```

- `recomputeStats(player, config)` runs whenever passives change, Surge starts or ends, or the run starts:
  `final = base × (1 + Σ percentage mods)`, with mods coming from passives, `RunConfig.permanentMods` and active Surge.
- Cooldown percentages combine as `cooldownMult = 1 / (1 + Σ cooldownPct/100)`, so stacking never reaches zero.
- When `maxHp` rises, the player is healed by the increase (Vitality, spec section 8).
- Base values are in `data/balance.ts`: `maxHp 100, moveSpeed 200, pickupRadius 60`.

## 2. XP Orbs and In-Run Levelling

- On `EnemyKilled`, the deaths system spawns an XP orb. Its value comes from the enemy kind (`data/enemies.ts`: Shambler 1, Ghoul 2, Rotbloat 5, boss burst 20 orbs × 10). There are **three orb sizes** (value 1, 5 and 25 and up) for visual readability.
- **Orb merging:** when more than 300 orbs exist, the oldest orbs merge into their nearest neighbour (values summed). This protects performance.
- **Pickup:** orbs within `pickupRadius` accelerate toward the player and are collected on contact.
- **Wave clear vacuum:** on `WaveCleared`, every orb gets the "homing" flag and flies to the player (spec section 5).
- **Curve:** `xpToNext(level) = round(5 + 4·(level−1) + 0.35·(level−1)²)` *(tunable)*. It is tuned so a typical bot or player levels 2 or 3 times in wave 1 and fills every slot by around wave 8 with the full pool. It is validated by the headless balance test (section 9).

## 3. The Level-Up Flow

```
xp ≥ xpToNext ──► pendingLevelUps++ ──► (end of step) if pending > 0 and phase ∈ {wave, breather}
      ──► world.phase = 'levelup', draw offer, emit LevelUpOffered{cards}
      ──► LevelUpScene shows cards; player picks (1/2/3 or click) or rerolls (R)
      ──► sim applies CardChosen, pending--, emit CardChosen; next offer if pending>0 else resume previous phase
```

- The **breather countdown pauses during level-ups**.
- **Card draw** (`sim/levelup.ts`, pure and seeded):
  1. Build the eligible list:
     - **New spell:** an unlocked spell not yet owned, if a spell slot is free (maximum 4).
     - **New passive:** an unlocked passive not yet owned, if a passive slot is free (maximum 3).
     - **Upgrade:** any owned spell or passive below level 5.
  2. Weighted random pick without replacement, choosing 3. Weights: upgrade 1.0, new 1.0 *(tunable)*.
  3. If fewer than 3 are eligible, fill the gaps with filler cards: **Heal 30%** (only offered if HP is below the maximum), otherwise **+Score** (100 × wave).
- **Rerolls:** `RunConfig.rerollsPerRun` charges per run. A reroll redraws all 3 cards. Its availability is shown on the card screen.
- **Card text** is generated from data: name, "NEW" or "Lv N → N+1", and a one-line description of the *delta* (for example "+1 fireball", "Cooldown −10%"). Each data level entry carries a `desc` string.

## 4. Spell Framework

```ts
interface SpellDef {
  id: SpellId; name: string; element: 'fire' | 'ice' | 'lightning';
  levels: [SpellLevel, SpellLevel, SpellLevel, SpellLevel, SpellLevel]; // index 0 = level 1
  behavior: SpellBehaviorId;    // selects the runtime implementation
}
interface SpellLevel { desc: string; cooldown: number; damage: number; [k: string]: number | string }
interface SpellInstance { id: SpellId; level: 1|2|3|4|5; cooldownLeft: number; cooldownTotal: number; state: unknown }
// cooldownTotal = the effective cooldown set at the last reset (data cooldown × cooldownMult); used by the HUD sweep.
// Always-on spells (Ice Crystals, Flame Trail) have cooldownTotal = 0, and the HUD shows them as always active.
```

- `sim/systems/spells.ts` ticks every owned spell: `cooldownLeft -= dt`, and when it reaches ≤ 0 it calls `behaviors[def.behavior].cast(world, instance, levelData)` and resets the cooldown to `levelData.cooldown × stats.cooldownMult`. Orbiting spells (Ice Crystals) and the trail (Flame Trail) use `tick()` instead of cast cycles.
- **Spell data lives entirely in `data/spells.ts`.** Behavior code reads the numbers and never hard-codes them. A data test checks that every spell has 5 levels, that the numbers don't decrease, and that every level has a `desc`.
- **Targeting** (spec section 19 leaves it to design):

| Spell | Behavior | Targeting |
|---|---|---|
| Fireball | Projectile(s). Explodes on impact or at maximum range. Area damage. | The nearest enemy within 450 px. Additional fireballs target the next-nearest *distinct* enemies, or spread ±12° if there are too few. No target means no cast (the cooldown holds at 0 until one appears). |
| Ice Crystals | N crystals orbit at radius r, angular speed ω. Contact damage with a per-enemy hit cooldown of 0.5 s, and applies **Chill** (slow). | None (always active) |
| Chain Lightning | An instant bolt to a random enemy within 400 px, then up to `arcs` jumps to the nearest un-hit enemy within 160 px. | Random in range |
| Flame Trail | Drops a burning ground segment every 24 px travelled. Segments last `duration` and deal damage every 0.25 s to enemies inside. | The player's path |
| Frost Nova | An expanding ring from the player up to `radius`. Damages and applies **Freeze** to each enemy once per cast. | Centred on the player |

- Starting values for levels 1 to 5 follow the upgrade paths in spec section 8. All numbers live in `data/spells.ts`, are marked tunable, and level 5 is designed to be about 2.5 to 3 times as effective as level 1.

## 5. Status Effects and Elemental Interplay

| Status | Source | Effect | Stacking |
|---|---|---|---|
| **Chill** | Ice Crystals | −40% movement speed, 1.5 s (longer at higher levels) | Refreshes duration |
| **Freeze** | Frost Nova | Cannot move or attack for 1.0 s (longer at higher levels). **Bosses: Chill instead, at 50% strength.** | Refreshes. After a freeze ends, 2 s of freeze immunity (prevents permanent lock). |
| **Burn** | Flame Trail level 5 | Damage over time for 2 s after leaving the trail | Refreshes |

- **Fire-on-chilled bonus:** fire damage against a Chilled or Frozen enemy is ×1.5 *(tunable)*. Frost Nova level 5 adds ×1.25 for *all* damage against Frozen enemies. The bonuses multiply together.
- **Damage pipeline** (`sim/damage.ts`): `dmg = base × stats.damageMult × elementalBonus(target, element) × statusBonus(target)`. It emits `EnemyHit{id, amount, element}` and records damage per spell in `run.damageBySpell`, used on the game-over screen and for lifetime stats.

## 6. Passives

`data/passives.ts` defines each passive's 5 levels as stat mods, using the spec section 8 values: Swift Casting −8% cooldown per level (as `cooldownPct += 8`), Vitality +20 maximum HP per level, Fleet Foot +6% movement speed per level, Magnetism +25% pickup radius per level. Applying one triggers `recomputeStats`.

## 7. Surge

- `player.surge: { meter: 0..100, activeLeft: number }`. Kills add to the meter by enemy kind (`data/enemies.ts` `surgeValue`: Shambler 1, Ghoul 1.5, Rotbloat 4, boss 50, *tunable*), tuned to fill once or twice per mid-game wave.
- The meter does not fill while Surge is active, and it carries over between waves.
- At 100, it emits `SurgeReady` once. Space while ready emits `SurgeActivated`, sets `activeLeft = 8 s` and recomputes stats with Surge mods (`moveSpeedPct +30`, `damagePct +25`, and cooldowns 40% shorter as described below). When it runs out it emits `SurgeEnded` and recomputes stats.
- Spec section 8 rounds "40% shorter cooldowns". Following the section 1 formula, the Surge mod is defined as `cooldownMult × 0.6` *applied after* the stacking formula, so it really is 40% shorter.
- `RunConfig.startingBonuses.surgeFill` sets the initial meter (Phase 5).

## 8. Events Added in Phase 2

`SpellCast` gains an optional `points?: {x, y}[]` field (append-only extension), which Chain Lightning fills with its arc path for the presentation layer.

`XpCollected{amount}, LevelUp{level}, LevelUpOffered{cards, rerollsLeft}, CardChosen{card}, Rerolled, SpellAcquired{id}, SpellUpgraded{id, level}, PassiveAcquired{id}, PassiveUpgraded{id, level}, StatusApplied{id, status}, SurgeReady, SurgeActivated, SurgeEnded`

## 9. Tests and Exit Criteria

- **Note:** reroll tests and manual reroll testing use `RunConfig.devDefault()` (2 rerolls) or a custom test config.
- **Unit:** stat recompute (including the cooldown stacking limit), the card draw (slot limits, eligibility, filler cards, determinism with a seed, reroll), the XP curve, every spell behavior (hit counts, chaining, orbit hits with the per-enemy cooldown, nova hits each enemy once), status durations and freeze immunity, elemental bonus math, Surge state transitions, and data validation.
- **Headless:** the bot with an auto-pick policy ("first card") levels 2 or 3 times in wave 1. Across 20 seeded runs, the bot with the full pool reaches all slots filled by wave 8 to 10.
- **Browser:** a `LevelUpScene` (placeholder visuals: three rectangles with text) pauses the action. Spells are visible as placeholder shapes. A debug HUD shows owned spells and passives with their levels, the XP bar and the Surge meter. The Playwright smoke test is extended to pick a card when the level-up screen appears.
- **Performance:** a headless guard keeps the sim step under 3 ms with all spells at level 5 and 150 enemies. **Owner checkpoint:** `?stress=1` holds 144 FPS on the owner's machine.

## 10. Left to the Implementer

The exact level 2 to 5 numbers inside the spec's upgrade paths; the orbit radius and spin speed; the Flame Trail segment pooling details; the card weighting beyond equal weights.
