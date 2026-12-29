# WaveRush

A fast top-down horde-survival game that runs in the browser. You play a pixel knight fighting swarms of monsters across five castle arenas. Your weapons fire automatically while you move and dash. Between waves you grow your build from chests and level-ups. After the last arena you face a boss in outer space, and beating it unleashes the Endless Swarm.

> **Status: playable prototype.** The current build is a single self-contained HTML file, [`spike/castle.html`](spike/castle.html). There's nothing to install and no build step.

## Play it

Open `spike/castle.html` in a modern desktop browser (Chrome, Edge or Firefox). You can double-click it in your file explorer.

**Jump ahead for testing:** add `?wave=N` to the end of the address, for example `castle.html?wave=4`. You start at that wave with some free level-up picks.

## Controls

| Input | Action |
|---|---|
| **W A S D** / arrow keys | Move |
| **Left click** | Dash toward the cursor (0.25 s cooldown; you can't be hit while dashing) |
| **Mouse wheel** | Zoom in and out (smooth) |
| **E** | Toggle auto-aim / manual aim (manual aims the gun weapons at your cursor) |
| **1 / 2 / 3** or click | Pick a card on the chest / level-up screen |
| **R** | Reroll the cards (2 per run) |
| **Esc** | Pause. Click anywhere to resume |
| **Enter** | Play again after dying |
| **T** | Toggle **autopilot**: a bot plays the game while you watch (press T again to take over) |
| **M** | Sound on / off |

## How a run works

1. **Choose a starting weapon** from 3 random options, then open the 3 chests around you.
2. **Survive the wave.** Monsters pour in through the four gates, with **huge swarms** every few seconds (each one announced 2 s ahead, with its gate flashing red). Waves start short and get longer.
3. **Clear every monster.** The last few rush toward you and red arrows point to any off-screen.
4. **Walk into the portal** that opens in the middle of the map to start the next wave on a new map. Until you step in, an **after-wave swarm** keeps coming and ramps up hard, so you can farm extra XP. After 1 minute it gets drastically harder, by about 75 s it overwhelms you, and nobody survives past about 90 s. Swarms only send Berserkers and Slime Kings.
5. After the final wave, the portal takes you to **The Void** for the **boss fight**.
6. Beat the boss and the **Endless Swarm** begins. It escalates nonstop and always ends your run within about a minute. Your score is how long you last.

XP gems fly to you as soon as monsters drop them.

**Surge** fills as you kill monsters and fires automatically when the bar is full: +67% attack speed, +25% damage and +30% movement speed for 8 seconds.

**Enemy health adapts to you.** After each wave, your build's DPS (shown top-right) is compared with an average build at the same number of picks. If you're stronger, the next wave's monsters, mini-bosses and boss get tougher (up to 2.5×). If you're weaker, they get a little easier (down to 0.75×).

### Building your knight

- **Weapons:** you can hold **3**. Once you have 3, your loadout is locked and you only roll upgrades for those weapons.
- **Weapon upgrades** add a small rolled boost: **+3–8% Damage and Size**, plus one bonus (**+1 Projectile**, **+3–8% Attack Speed** or **+3–8% Crit Chance**). Weapons go up to level 20.
- **Abilities** stack up to level 10 and boost your whole build. Weapon upgrade cards come up more often than ability cards.
- **Movement speed** grows by itself as you level (+1.5% per level, up to +45%).
- Picks come from **chests** (3 at the start, one per wave, sometimes dropped by ogres and golems) and **level-ups**.

| Weapons (10) | |
|---|---|
| Laser Gun | Rapid laser bolts at the nearest monster |
| Uzi SMG | Very fast spray of small bullets |
| Fireball | Exploding fireballs (cast from a floating fire staff) |
| Lightning Staff | Lightning that arcs between monsters |
| Holy Spear | Piercing spear throws |
| Boomerang Axe | Flies out and back, cutting through everything |
| Rocket Launcher | Slow rockets with a big explosion |
| Holy Aura | A glowing circle around you that pulses damage into everything inside (about every 0.4 s) |
| Orbiting Blades | Swords that spin around you |
| Spinning Shields | Shields that circle well out from you and knock monsters back |

| Abilities | Effect per level |
|---|---|
| Attack Speed | +10% attack speed (all weapons) |
| Projectiles | +1 projectile / blade / shield / arc (all weapons) |
| Damage | +10% damage (all weapons) |
| Crit Chance | +4% crit chance (all weapons) |
| XP Gain | +12% XP |
| Regeneration | +0.8 health per second |

### Monsters

| Monster | Notes |
|---|---|
| Slime | Common, bouncy |
| Bat | Fast and fragile, flies over obstacles |
| Boom Shroom | Explodes when it dies, or swells up and bursts next to you |
| Ogre | Slow and tough. Sometimes drops a chest |
| Goblin | Small, fast, with a dagger |
| Spider | Skitters at you in a jittery zig-zag |
| Imp | Little winged devil that flies over obstacles |
| Skeleton | Bony runner, also raised by Necromancers |
| Voidling | The boss's minions |

**Mini-bosses (elites)** show up several times per wave: 1 in wave 1, rising to about 6 by wave 5 (up to 12 in the full game). Each one gains **+18% health and +10% damage per wave**, and its name tag shows its level. They have a glowing aura and their own health bar.

| Mini-boss | Ability |
|---|---|
| **Dark Wizard** | **Blinks next to you**, glows, then lets off an **arcane burst**. Step or dash out of the ring |
| **Berserker** | Flashes a warning line, then **charges** straight through where you stood |
| **Stone Golem** | Huge and tanky. When it reaches you it **slams the ground**. Get out of the red ring |
| **Slime King** | Oozes out slimes as it moves and **splits into 4 slimes** when killed |
| **Necromancer** | Walks at you and **raises skeletons** around itself |

No monster except the final boss has a ranged attack. Most mini-bosses have a chance to drop a chest.

### Arenas

Each arena is a walled castle space with four gates, pillars, big towers and wall sections that block your path.

1. The Courtyard
2. The Crypt
3. The Throne Hall
4. The Frozen Battlements
5. The Burning Keep
6. **The Void**: the boss arena in outer space, with stars, nebulas and planets

### The boss: The Dread Colossus

A three-phase fight. It cycles through all of its attacks before repeating any:

- **Charge combos:** telegraphed charges that re-aim between dashes. Bait it into a pillar or wall to **stun** it, and stunned it takes extra damage.
- **Meteor rain:** red circles mark where meteors will land.
- **Shockwave slam:** an expanding ring. Dash through it or outrun it.
- **Void spiral** (phase 2+): a rotating spray of orbs.
- **Teleport strike** (phase 2+): vanishes and reappears beside you.
- **Phase 3:** enraged, faster and more aggressive. Voidling minions pour in throughout.

## Test mode vs full game

The prototype currently runs in **test mode**: **5 waves**, a **new map every wave**, then the boss (with its health scaled down to match). To play the full-length game, open `spike/castle.html` and change:

```js
const FINAL_WAVE = 5;   // TESTING: boss after wave 5 (full game: 50)
```

to `50`. The full game changes map every 10 waves and uses the full-strength boss.

## Project layout

| Path | What it is |
|---|---|
| `spike/castle.html` | **The current game prototype** |
| `spike/knight.html`, `chests.html`, `prototype.html`, `puzzle.html` | Earlier throwaway prototypes (kept for reference) |
| `docs/specs/waverush-spec.md` | Product spec, **out of date**: it describes an earlier direction (dark-fantasy undead, spell cards) |
| `docs/superpowers/specs/waverush-design-phase-*.md` | Implementation designs for that earlier spec (Phaser 3 + TypeScript + Vite), **also out of date** |

All art and sound is generated in code. Pixel sprites are defined as text grids and drawn at runtime, and every sound effect is synthesized with the Web Audio API, so there are no image or audio files. Sound starts after your first key press or click (a browser rule).

## What's next

The prototype now defines the game. The next step is to rewrite the spec and the phase designs to match it, then build the real version from those (Phaser 3 + TypeScript + Vite, with tests), following the project's spec → design → plan → build workflow.
