# WAVE RUSH: Design Phase 3, Enemies and World

**Spec:** [docs/specs/waverush-spec.md](../../specs/waverush-spec.md), sections 6, 9, 10 and 11
**Depends on:** [Phase 1](waverush-design-phase-1-foundation.md), [Phase 2](waverush-design-phase-2-build-system.md)
**Date:** 2026-12-18

**Goal:** the full threat roster and a living map. Ghouls, Rotbloats and the Abomination; final wave composition and scaling; mana crystals, urns and pickups; score; and the fairness rules. Everything here is game logic (sim). The visual telegraphs are placeholders until Phase 4 replaces them.

---

## 1. Enemy Definitions

`data/enemies.ts`, all values *(tunable)*:

| Kind | HP (wave 1 base) | Speed px/s | Radius | Contact damage | XP value | Surge value | Score |
|---|---|---|---|---|---|---|---|
| Shambler | 20 | 70 | 12 | 10 | 1 | 1 | 10 |
| Ghoul | 14 | 240 (player base is 200) | 10 | 8 | 2 | 1.5 | 15 |
| Rotbloat | 90 | 55 | 18 | 15 (burst: 30) | 5 | 4 | 40 |
| Abomination | 2500 × appearance scaling | 60 walk / 650 charge | 44 | 25 (charge 35, slam 30) | burst of 20 × 10 | 50 | see section 6 |

**Per-wave scaling** (`data/waves.ts`): `hp × (1 + 0.08·(w−1))`, `speed × min(1 + 0.01·(w−1), cap)`. The cap for Shamblers keeps their speed **below 200 px/s × 0.95**, so they never outrun an unbuffed player (spec section 7). Ghouls are capped at ×1.15.

## 2. AI Behaviors (`sim/ai/*.ts`, small state machines)

- **Shambler:** `chase` (flow field + separation). Phase 1 behavior is unchanged.
- **Ghoul:** `chase` at its own speed with a slight lateral jitter (sinusoidal offset) for the "twitchy" feel. The jitter is purely in steering. No extra mechanics.
- **Rotbloat:**
  - `chase` → when within 70 px of the player and alive → `swell` (0.75 s, stops moving, emits `RotbloatSwell{id}`) → `burst`.
  - **Burst after a swell:** damages the **player** (30) and enemies (60) within 90 px.
  - **Death by any damage** (including during a swell) → an immediate burst that damages **enemies only** (60 in 90 px). It never hurts the player (spec section 9 fairness rule).
  - Emits `RotbloatBurst{x, y, radius, hurtsPlayer}`.
  - Burst chains: a Rotbloat killed by a burst bursts the next tick (no recursion within the same tick).
- **The Abomination** (`sim/ai/boss.ts`):

```
          ┌────────── walk (chase) ◄─────────────────────────────┐
          │   every 6–8 s pick an attack (weighted, no repeat ×3)  │
          ▼                                                       │
   chargeTelegraph 1.0 s ──► charge (straight line, ≤ 900 px) ──┬──► recover 0.6 s
   (path locked, emits BossTelegraph{kind:'charge', path})      └─ hits obstacle ─► stunned 2.0 s (takes ×1.5 dmg)
   slamTelegraph 0.8 s (ring, emits BossTelegraph{kind:'slam', r=140}) ──► slam ──► recover 0.5 s
   summon 1.2 s (howl, emits BossSummon{count}) ──► recover
```

  - **Attack choice:** charge when the player is more than 250 px away, slam when within 160 px, summon at most every 15 s.
  - **Charge collision:** the charge path is a swept circle. A player hit deals 35 plus a strong knockback. Hitting an obstacle rectangle ends the charge and stuns the boss.
  - **Summon:** 6 + 2 × appearance-index enemies (70% Shamblers, 30% Ghouls), spawned at the 2 spawn areas farthest from the player, still off-screen. They **increment `wave.alive` and the HUD counter** (spec section 9).
  - **Appearance scaling:** for the k-th appearance (k = 1 at wave 10), HP × (1 + 0.6·(k−1)) on top of the per-wave HP scaling, and the attack interval × max(0.7, 1 − 0.08·(k−1)).
  - **Freeze immunity rule:** Freeze applies as a 50% Chill to the boss (Phase 2, section 5).
  - **Boss death:** emits `BossKilled`, drops the large XP orb burst, adds score, and triggers the wave-clear check as usual.

## 3. Wave Composition (`data/waves.ts` + `sim/systems/waves.ts`)

- **Total count:** `count(w) = round(25 + 6·(w−1) + 0.25·(w−1)²)`.
- **Mix by wave** (weights):
  - Waves 1–2: Shambler 100%.
  - Waves 3–4: Ghoul 15% (Ghouls in packs of 3 to 5 spawned together from one area).
  - Waves 5+: Ghoul `min(15 + 2·(w−5), 35)%`, Rotbloat `min(5 + 1.5·(w−5), 20)%`, the rest Shamblers.
- **Boss waves** (w % 10 == 0): one Abomination plus an escort of 40% of `count(w)`.
- **Spawn pacing:** the interval `max(0.25, 1.5 × 0.93^(w−1))` s between spawn events. Each event spawns 1 to 3 enemies (packs for Ghouls). The concurrent cap of 150 holds back spawning but never drops the count.
- **Spawn areas:** at wave start, choose 2 to 4 active areas (all 4 from wave 6 on), and emit `WaveStarted{wave, spawnAreas}` so the HUD can show edge arrows for about 3 s.
- **Off-screen rule** (same as Phase 1): a spawn point inside an on-map spawn area is valid only if it lies outside `World.view` expanded by 64 px **and** is more than 500 px from the player. If no valid point exists in the chosen area, use the next-farthest area. The rule is tested.

## 4. Mana Crystals

- **Positions:** `data/map.ts` lists 6 crystal spots. All crystals regrow at `WaveStarted`.
- **Trigger:** any spell damage instance overlapping a crystal (projectile, area or orbit contact; lightning arcs may target crystals with the lowest priority) detonates it after a 0.15 s fuse, for visual readability.
- **Blast:** 80 damage to **enemies only** in a 120 px radius (scaling ×(1 + 0.05·(w−1))). The player is never damaged (spec section 6). Emits `CrystalDetonated{x, y, radius}`.
- **Collision:** crystals are small static circles that block movement for enemies and the player while intact.

## 5. Urns and Pickups

- **Positions:** `data/map.ts` lists about 14 urn spots. At each `WaveStarted`, restock about 6 random empty spots. Each restock has a 10% chance that one urn is a **golden urn** *(tunable)*.
- **Break:** an urn breaks when touched by the player or hit by any spell. Emits `UrnBroken{x, y, golden}` and spawns a pickup:
  - **Normal urn:** Healing Herb 60%, Lodestone 15%, nothing 25% *(the "nothing" result still shows a shatter)*.
  - **Golden urn:** Lodestone 50%, Holy Flask 50%.
- **Pickup effects** (collected by moving within `pickupRadius`; herbs, lodestones and flasks fade after 20 s with a blink in their last 3 s):
  - **Healing Herb:** heals 25% of maximum HP.
  - **Lodestone:** sets every orb to homing.
  - **Holy Flask:** deals 9999 damage to every enemy inside `World.view` (the boss takes 10% of its maximum HP). Emits `HolyFlask`. Kills still drop XP and count toward the wave.
- Emits `PickupCollected{kind}`.

## 6. Score (spec section 11)

`run.score += enemyScore(kind)` per regular kill, `+= 100 × w` per wave cleared, `+= 2000 × k` per boss kill (k = appearance index; this is the boss's only score), plus filler **+Score** cards (Phase 2). Score is never affected by permanent bonuses.

## 7. Events Added in Phase 3

`RotbloatSwell{id}, RotbloatBurst{x, y, radius, hurtsPlayer}, BossSpawned{id, appearance}, BossTelegraph{kind, path?|radius?}, BossCharge, BossStunned, BossSummon{count}, BossKilled, CrystalDetonated{x, y, radius}, UrnBroken{x, y, golden}, PickupSpawned{id, kind}, PickupCollected{kind}, HolyFlask`

## 8. Tests and Exit Criteria

- **Unit:**
  - **Rotbloat:** the swell after a 0.75 s delay hurts the player, and death by a spell never hurts the player. Burst chains work.
  - **Boss:** state machine transitions, charge stun on obstacles, summon increments `alive`, appearance scaling.
  - **Waves:** the composition function per wave, and spawn validity (never on screen, never within 500 px).
  - **Props:** crystals never hurt the player and regrow, the urn drop tables follow their probabilities (seeded statistical test), and the effect of each pickup.
- **Headless balance suite** (`npm run balance`, not part of `npm test` because it is slower): 50 seeded bot runs with a simple greedy card policy, reporting the distribution of waves reached. Targets: the median bot dies at waves 6 to 12, and more than 30% of runs reach wave 10. It is a smoke test for gross balance only. Real tuning happens through playtesting.
- **Kill credit:** deaths from crystals, bursts, the flask and self-bursts give full rewards and carry the correct `killedBy`.
- **Browser:** the Playwright smoke test still passes. **Owner checkpoints:** every enemy and the boss behave correctly with placeholder visuals, telegraphs are visible as simple shapes (a charge path rectangle, a slam ring, a swelling circle), and a late-wave stress run holds 144 FPS on the owner's machine.

## 9. Left to the Implementer

The exact jitter math, spawn pack sizes, the attack-choice weights and the exact urn and crystal spot coordinates (within the map design).
