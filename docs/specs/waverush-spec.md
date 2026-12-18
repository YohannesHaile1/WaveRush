# WAVE RUSH: Product Specification (Initial Release)

**Status:** Draft for approval (revision 2: auto-casting spells and a dark-fantasy setting)
**Date:** 2026-12-17
**Scope:** First playable release (v1). Everything beyond it is listed under *Future Scope* and intentionally excluded.

This document describes **what** the game is and **what the player experiences**. It deliberately contains no implementation details (engines, libraries, file formats, code structure). Those belong in the design phase documents.

Numbers marked *(tunable)* are starting values that set the intended feel. Playtesting is expected to adjust them. The intent behind each number matters more than the number itself.

Items marked *(Claude's call)* were decided by Claude under the creative control the user granted, and can be overridden.

---

## 1. Vision and Intent

WAVE RUSH is a 2D top-down, wave-based horde survival game that runs in a web browser. A lone spellcaster holds out in a cursed, ruined village against endless, escalating waves of undead. **Every spell casts automatically.** The player's skill lies in *movement*: weaving through the horde, herding enemies, dodging telegraphed attacks and grabbing pickups. Meanwhile they build a stronger set of spells every time they level up.

It takes its inspiration from auto-attacking horde-survival games such as Megabonk and Vampire Survivors, and from the escalating-wave structure of Call of Duty Zombies. Like Megabonk, it builds power through level-up choices during the run. It is 2D, top-down and wave-based, and its world, characters and art are its own.

**The central experience is the urge to survive "just one more wave."** Every design decision should serve that loop:

- **Instant start.** Open the page and be playing within seconds. There are no long menus and no tutorial wall.
- **A build that grows within a run.** Every level-up is a small, exciting decision. By wave 10 the screen is full of the player's own magic.
- **Escalation you can feel.** Each wave is noticeably more intense than the last.
- **Satisfying destruction.** Hordes of undead burst, burn, freeze and shatter with clear visual and audio feedback.
- **Progress even in defeat.** Rank and unlocks persist across runs, so a failed run still moves the player forward.

**Identity:** a polished, addictive arcade horde-survival game with a dark, atmospheric pixel-art look, lit by bright spell effects.

## 2. Goals, Non-Goals, Anti-Goals

### Goals (v1)
- One complete, replayable endless Survival mode on one map.
- Movement that feels good within the first ten seconds, and spells that are satisfying to watch tear through hordes.
- In-run build-crafting through "pick 1 of 3" level-up choices, with real trade-offs from limited slots.
- A clear difficulty curve: early waves are approachable, and later waves become chaotic and demanding.
- Persistent rank, unlocks and high scores saved in the player's browser.
- A cohesive dark-fantasy pixel-art and audio atmosphere.

### Non-Goals (v1). Deferred, not rejected
See *Future Scope* (section 18).

### Anti-Goals. The release fails if any of these are true, even if everything "works"
- **Slow to play:** the player has to get through menus, cutscenes or a tutorial before the action starts.
- **Unreadable chaos:** spell effects or hordes hide the player, their health or incoming threats in late waves.
- **Unfair deaths:** damage from threats the player couldn't see coming, untelegraphed boss attacks, or being trapped by spawns.
- **Fake choices:** level-up picks that are obviously right or wrong every time, or builds that all play the same.
- **Grind beats skill:** persistent bonuses become so strong that rank matters more than play. Permanent bonuses must stay modest.
- **Lost progress:** saved rank or high scores disappear unexpectedly, including across future game updates.

## 3. Approaches Considered (Product Scope)

| Decision | Options considered | Outcome |
|---|---|---|
| Spec scope | Full vision vs initial release only | **Initial release only** (user's choice) |
| Persistence | High scores only vs persistent levels and unlocks | **Persistent rank and unlocks + high scores** (user's choice) |
| Weapons | Guns vs magic spells | **Magic spells** (user's choice, inspired by Megabonk) |
| Combat model | (A) mouse-aimed spells with a shop, as a reskin of the gun game · (B) hybrid: one aimed spell plus auto-casting extras · (C) **fully automatic casting with in-run level-up drafts** | **C** (user's choice). Movement is the core skill, and build-crafting is the core hook. Mouse aiming, ammo, reloading and the between-wave shop are removed. |
| Setting | Keep the zombies and gas station vs a setting that fits magic | **A cursed, ruined village with undead** (user's choice; specifics are Claude's call) |

## 4. Platform and Access

- Plays directly in current desktop versions of Chrome, Edge, Firefox and Safari. No installation, account or server connection required.
- Controls are keyboard only (mouse used for menus). Touch and gamepad are out of scope for v1.
- The game renders at a fixed 16:9 widescreen layout (720p-equivalent) and scales to fit the browser window. The pixel art stays crisp, the aspect ratio is preserved and nothing gets cropped.
- **High refresh rates:** the game runs at the display's native refresh rate, uncapped by any 60 FPS limit. The project owner plays on a **144 Hz monitor with an RTX 4070-class desktop**, and the game should hold a steady 144 FPS there at full visual quality, including late waves at the maximum enemy count with every spell active.
- **Frame-rate independence:** game speed, movement, spell timing and difficulty are identical at 60, 144 or any other frame rate. A higher refresh rate only makes the game look smoother.
- **Minimum target:** a steady 60 FPS on lower-end machines (see reference hardware below), so the game still plays well when shared with others. *(Claude's call)*
- **Reference hardware:**
  - **Primary (owner's machine):** a desktop with an RTX 4070-class GPU and a 144 Hz display, running a current Chrome. Target: a steady 144 FPS at High graphics.
  - **Minimum:** a mid-range laptop about 5 years old with integrated graphics, running a current Chrome. Target: a steady 60 FPS, with automatic effect reduction allowed. *(Claude's call)*
- **Visual quality can scale to protect frame rate.** Smoothness beats spectacle. If frame rate drops, the game automatically reduces costly effects (lighting detail, fog, particle density, corpse remains) to hold 60 FPS. Settings also offer a **Graphics: High / Low** choice. Gameplay, readability and telegraphs are never reduced. *(Claude's call)*
- The game becomes playable within a few seconds of the page loading. The total download stays small, a few megabytes at most *(tunable)*.
- The game can be served as plain static files from any basic web host, or opened locally. Deployment specifics are left to design. *(Claude's call)*
- **Playtesting:** the project owner plays builds as a first-time and a returning player. Difficulty targets (section 10) are verified by observed play, and ideally by at least one person who has never played the game. *(Claude's call)*

## 5. Core Game Loop

```
Main Menu ──► [Wave N] ──► Wave Cleared ──► Breather ──► [Wave N+1] ──► ...
                 │  ▲                                        │
                 │  └── Level Up! (pick 1 of 3) ◄── XP orbs ──┤
                 │                                            │
                 └──────────────── player dies ◄──────────────┘
                                        │
                     Game Over (score, Rank XP, rank-ups, unlocks)
                                        │
                           Play Again (one click) / Main Menu
```

1. **Run start:** the player appears in the village square with the Fireball spell already casting. Wave 1 begins after a moment.
2. **Wave start:** a banner ("WAVE 5") and a tolling bell announce the wave. Undead pour in from the edges of the map.
3. **Combat:** the player moves while spells fire on their own. Slain enemies drop **XP orbs**, which the player collects by moving near them.
4. **Level up:** each time the in-run XP bar fills, the game **pauses** and offers three cards. The player picks one (section 8), and play resumes.
5. **Wave cleared:** the wave ends when every enemy in it is dead. A "WAVE CLEARED" banner appears and **every XP orb left on the map flies to the player**.
6. **Breather:** a short pause of about 5 seconds *(tunable)* before the next wave, with a visible countdown. No shop, no menus.
7. **Repeat** until the player dies.
8. **Game over:** a run summary, Rank XP awarded, any rank-ups and new unlocks, and the high-score result. Starting a new run takes one click.

## 6. The Map: The Hollow Crossroads *(Claude's call)*

A ruined village at a crossroads, at night under a sickly green-tinged moon. Something beneath the old chapel keeps raising the dead. The map is compact: about two to three screens across. The view follows the player and stops at the map edges. It is open enough to circle a horde, with enough obstacles to make routing matter.

### Layout and features
- **Ruined chapel:** a solid building in the center that blocks movement. It is the main landmark, used to break up hordes and loop around.
- **Village well and market stalls:** a broken well and toppled stalls form a smaller cluster of obstacles near the square.
- **Cobbled roads** cross the map north–south and east–west. Abandoned carts and wagons along them act as solid obstacles.
- **Graveyard** on one side, with low iron fences, gravestones and dead trees. The gaps are tight, so it is risky ground.
- **Overgrown fields** with dead grass, standing stones and scattered debris fill the rest.
- **Four spawn areas**, one at each end of the crossroads: the north road, south road, east graveyard gate and west field. Undead enter from off-screen at these areas.

### Environmental interactions (v1)
- **Volatile mana crystals:** about 4 to 6 glowing crystals grow around the map. Any spell that hits one makes it detonate, damaging every enemy within its radius. The blast never hurts the player (see the fairness rules in section 9). Destroyed crystals regrow at the start of each wave.
- **Breakable urns:** urns scattered around the map shatter when a spell or the player touches them. Each drops a pickup. Urns are restocked each wave, and the occasional rare golden urn appears.

### Pickups
| Pickup | Effect | Source |
|---|---|---|
| **XP orb** | In-run experience. Larger orbs are worth more. | Every slain enemy |
| **Healing herb** | Restores about 25% of maximum health | Urns (common) |
| **Lodestone** | Pulls every XP orb on the map to the player | Urns (uncommon), golden urns |
| **Holy flask** | Damages every enemy on screen heavily (the boss takes reduced damage) | Golden urns (rare) |

Pickups are collected by moving near them. Uncollected pickups (other than XP orbs) fade after a while.

*Deferred:* destructible barricades, interactive hazards beyond the mana crystals.

## 7. The Player Character

- **One caster** in v1: the Wanderer, a hooded mage. *(Claude's call)*
- **Health:** 100 by default *(tunable)*. Health does **not** regenerate on its own. It comes back from healing herbs, the Vitality passive and the fallback level-up card. Players should feel each hit.
- **Damage feedback:** a brief red flash at the screen edges, a sound and a small knockback. A short period of invulnerability after each hit (about 0.5 seconds, *tunable*) stops a crowd from killing the player instantly.
- **Low health:** below 25% health, the vignette pulses red and a heartbeat sound plays.
- **Movement:** smooth, responsive eight-direction movement with quick acceleration and stopping. At base speed the player is faster than Shamblers and slower than Ghouls. Shambler speed scaling is capped so Shamblers never outrun an unbuffed player. Speed boosts (Fleet Foot, Surge, permanent bonuses) are allowed to let the player outpace Ghouls.
- **Facing:** the character faces the direction they are moving. Spells pick their own targets (section 8).
- **Death:** at 0 health the run ends with a short death animation, then the game-over screen.

## 8. Spells, Passives and Level-Ups

### Controls
| Input | Action |
|---|---|
| W A S D or arrow keys | Move (eight directions) |
| Space | Activate **Surge** when its meter is full |
| 1, 2, 3 (or mouse click) | Choose a card on the level-up screen |
| R | Reroll the level-up cards (once unlocked; section 13) |
| Escape | Pause or unpause |

All spells cast automatically, each on its own cooldown. Nothing needs aiming.

### Slots
- **Up to 4 spells** and **up to 3 passives** at once, chosen from a v1 pool of **5 spells** and **4 passives**. Some must first be unlocked by rank (section 13).
- Limited slots force real trade-offs. No single run can hold everything.
- Every run starts with **Fireball** at level 1 in one spell slot.

### Spells (v1 pool)
Each spell has **5 levels**: the first card adds the spell, and four more cards upgrade it. Each level visibly changes the spell (for example, more projectiles, a bigger area or a faster cooldown), and the HUD shows its level. A spell at level 5 should feel roughly 2.5 to 3 times as effective as at level 1.

| Spell | What it does | Role | Upgrade path (levels 2 to 5) *(tunable)* |
|---|---|---|---|
| **Fireball** | Fires a fireball at the nearest enemy. It explodes on impact and damages a small area. | Reliable single-target damage with a little splash | +damage → +1 fireball → bigger explosion → +1 fireball, faster cooldown |
| **Ice Crystals** | Shards of ice orbit the player, damaging and **slowing** whatever they touch | Close-range defence and crowd control | +1 crystal → +damage → wider orbit, longer slow → +1 crystal, faster spin |
| **Chain Lightning** | A bolt hits a random nearby enemy and arcs to further enemies | Thinning crowds | +1 arc → +damage → faster cooldown → +2 arcs |
| **Flame Trail** | The player leaves a burning trail that damages enemies standing in it | Rewards circling and kiting | +damage → trail lasts longer → wider trail → +damage, burn lingers on enemies |
| **Frost Nova** | Every so often, a freezing ring bursts out from the player, damaging and briefly **freezing** nearby enemies | An escape button when surrounded | +radius → +damage → longer freeze → faster cooldown, frozen enemies take extra damage |

**Elemental interplay (v1):** enemies that are slowed or frozen take extra damage from fire *(tunable)*. Combining frost and fire is the first discovery players make about building their spell set. *(Claude's call)*

### Passives (v1 pool)
Each passive has **5 levels**.

| Passive | Effect per level *(tunable)* | Replaces (original perk) |
|---|---|---|
| **Swift Casting** | Spell cooldowns about 8% shorter | Quick Hands |
| **Vitality** | Maximum health +20, and heals by the same amount | Juggernaut |
| **Fleet Foot** | Movement speed about +6% | Marathon |
| **Magnetism** | XP orb pickup radius about +25% | Scavenger |

### The level-up screen
- When the in-run XP bar fills, the action **freezes** and three cards appear. Each card shows an icon, a name, "NEW" or the upcoming level, and a one-line description of exactly what changes.
- Cards are drawn at random from the eligible options: unlocked spells or passives not yet owned (if a slot is free), and the next level of anything already owned.
- If fewer than three eligible options exist (for example, a low-rank player who has maxed everything unlocked), the empty card spots are filled with **Heal 30%** or **+Score bonus** cards.
- If several level-ups are earned at once, the screens follow one after another.
- In-run XP needs rise with each level but stay fast early. A typical player should level up 2 or 3 times in wave 1. Once the full pool is unlocked (rank 6 and up), they should fill every slot by around wave 8 *(tunable)*.
- At rank 1 the pool is deliberately small (2 spells, 2 passives), so a first run is simple to learn. Early ranks come fast (section 13), so the full pool opens within the first several runs.

### Surge (special ability)
- The **Surge meter** fills as the player kills enemies, with bigger enemies filling more. It carries over between waves within a run.
- When it's full, the meter glows and a cue sound plays. Pressing **Space** activates it.
- **For about 8 seconds:** spell cooldowns about 40% shorter, movement speed about +30% and spell damage about +25% *(tunable)*.
- While active, the screen shows a strong but readable effect, such as a bright magical aura around the player and a color shift. The meter drains visibly as the effect runs out.
- A full charge should come roughly once or twice per mid-game wave, so it feels like a power moment rather than a constant buff.

### Spell feel (all spells)
Each spell has a distinct look and sound when it casts, a bright impact effect, and a recognisable color: fire is orange and red, ice is pale cyan, lightning is yellow-white. Late-game screens should look spectacular and still let the player read where they are and what is threatening them.

## 9. Enemies (The Risen)

Undead chase the player, move around obstacles and deal damage on contact. Each type should be identifiable **at a glance by its silhouette and color**, even in a large horde.

| Type | First appears | Speed | Health | Behavior |
|---|---|---|---|---|
| **Shambler** | Wave 1 | Slow (well below the player's speed) | Low | Risen villagers that lurch straight at the player. Dangerous only in numbers. |
| **Ghoul** | Wave 3 | Fast (faster than the player) | Lower than a Shambler | Lean, hunched and twitchy. They sprint at the player and arrive in smaller packs mixed into waves. |
| **Rotbloat** | Wave 5 | Slow | High | A swollen, glowing plague corpse. **Bursts when killed**, releasing a toxic blast that damages nearby undead (but not the player). If it reaches the player alive, it swells for a short, clearly telegraphed moment (about 0.75 seconds) and then bursts. Killing one inside a horde is a deliberate tactic. |
| **The Abomination** (boss) | Every 10th wave | Slow walk, very fast charge | Very high | A towering mass of stitched-together corpses. See below. |

### The Abomination (boss)
- Appears on **waves 10, 20, 30 and so on**, with a reduced escort of regular undead. Each appearance is tougher than the last.
- A boss health bar is shown prominently at the top of the screen, along with a distinct boss warning and music.
- **Charge attack:** the Abomination roars and digs in (a clear telegraph of about 1 second, with the charge path briefly shown on the ground), then charges in a straight line. A hit deals heavy damage and knocks the player back. If it slams into a solid obstacle, it is briefly stunned and takes extra damage. Dodging a charge into the chapel wall is the intended counterplay.
- **Summon:** every so often it lets out a howl that calls a group of Shamblers and Ghouls in from the spawn areas. Summoned undead count as part of the wave: the "enemies remaining" counter goes up when they arrive, and the wave ends only when the boss and everything it summoned are dead.
- **Slam:** a heavy ground-pound with a short, visible warning ring if the player stays close.
- **Reward:** a burst of large XP orbs, a big score bonus and a Rank XP bonus when killed.
- Freeze effects only briefly slow the boss rather than stopping it.

### Fairness rules
- Enemies never spawn on screen or right next to the player.
- Every high-damage attack (a Rotbloat's swell-and-burst, boss charge, boss slam) has a readable telegraph in both sound and visuals.
- **The player's own magic never hurts the player.** Mana crystals set off by spells and Rotbloats killed by spells damage only enemies. The only Rotbloat burst that can hurt the player is the telegraphed swell when a living Rotbloat reaches them. Spells cast automatically, so the player can't prevent those blasts, and being hurt by them would be unfair. *(Claude's call)*
- Arrows at the screen edges briefly mark the active spawn areas when a wave begins.

## 10. Waves and Difficulty

- **Endless.** Waves continue until the player dies. There is no win state.
- **The HUD always shows the current wave number and the number of enemies remaining.**
- Enemies stream in over the course of a wave rather than all at once. Many can be on the map at once (up to about 150, *tunable*), and the rest arrive as others die. That supports the large hordes the genre is known for, within the performance target.

### Escalation per wave *(tunable)*
- **Enemy count** rises every wave. Wave 1 has about 25 Shamblers.
- **Enemy health** rises gradually, so the player's build has to keep up.
- **Movement speed** rises slightly, up to a cap.
- **The enemy mix** shifts toward more Ghouls and Rotbloats as waves go on.
- **The spawn pace** quickens.
- **Boss waves** (10, 20 and so on) replace part of the regular count with the Abomination. Its health scales with each appearance.

### Difficulty targets (success criteria for tuning)
- Difficulty is tuned against the full rank-6 pool. A first-time player (rank 1) can comfortably clear waves 1 to 3 just by moving and letting Fireball work.
- A typical new player's first run ends around waves 6 to 9.
- A skilled player with a well-built spell set regularly reaches the first boss (wave 10) and can push to wave 15 to 20 and beyond.
- Waves 15 and up feel frantic. Survival depends on routing, use of the crystals, Surge timing and build choices.
- With the full pool unlocked (rank 6 and up), at least three noticeably different builds can reach wave 10 for a skilled player, such as fire-heavy, frost and control, or lightning and crowd-clearing.

## 11. Score and High Scores

- **Score** measures run performance. It comes from kills (weighted by enemy type), waves cleared (rising with wave number) and boss kills.
- The **high-score table** keeps the top 10 runs: score, wave reached, kills, the spells used and the date.
- The game-over screen highlights a new high score or a new best wave.
- The main menu shows the best score and best wave at a glance.

## 12. User Interface

The style is clean and modern but pixel-art inspired. Text is crisp and readable over busy action, and the HUD stays at the screen edges so it never covers the action.

### HUD layout
```
┌──────────────────────────────────────────────────────────────────┐
│ [══════════════ LV 7  XP BAR ═════════════════════]              │
│ ♥ [██████████░░░] 75/100      WAVE 7         SCORE 18,240        │
│                             ENEMIES: 84                          │
│                         [=== BOSS HEALTH ===]  (boss waves only) │
│                                                                  │
│                         (gameplay area)                          │
│                                                                  │
│ SURGE [▓▓▓▓▓▓░░░░] SPACE      SPELLS [FB3][IC2][CL1][  ]         │
│                               PASSIVES [SW2][VT1][  ]            │
└──────────────────────────────────────────────────────────────────┘
```
- Top edge: a full-width in-run XP bar showing the current level.
- Top left: the health bar with numbers.
- Top center: wave number, enemies remaining, and the boss health bar on boss waves.
- Top right: score.
- Bottom left: the Surge meter, which pulses when full.
- Bottom right: owned spells and passives as icons with their level. Each spell icon shows a cooldown sweep. Empty slots are visible.
- Transient callouts: wave banners, "LEVEL UP!", "WAVE CLEARED", boss warnings and pickup labels.

### Screens
- **Main menu:** title art, a big **Play** button (the default action, so Enter or a click starts a run), High Scores, Progression (rank, Rank XP bar and the unlock list with locked items previewed), and Settings. Best score and best wave are shown at a glance.
- **First-run hints:** instead of a tutorial, the first run briefly shows a small overlay ("WASD to move. Your spells cast themselves.") during wave 1, which fades once the player moves. Short contextual tips appear the first time something happens, such as the first level-up or the first full Surge meter.
- **Level-up screen:** three large cards over the frozen, dimmed action (section 8).
- **Pause menu (Escape):** Resume, Restart Run (with confirmation), Settings, Quit to Main Menu (with confirmation). It shows the current build (spells and passives with their levels). The game is fully frozen and dimmed behind it.
- **Game over:** wave reached, kills, score, the final build, a new high-score callout, the Rank XP breakdown, the rank bar animation and any new unlocks. Buttons: **Play Again** (the default) and Main Menu.
- **High scores:** the top-10 table.
- **Settings:** master, music and sound-effect volume, mute, a screen-shake toggle, a **reduced-flashing** toggle that softens bright spell effects, Graphics High / Low, Export / Import Progress and Reset Progress.

## 13. Progression (Persistent)

Progress persists across runs and browser sessions on the same device and browser. **Rank XP is always kept, even when the player dies.**

Two kinds of XP exist, and the game keeps them visibly distinct:
- **In-run XP** comes from orbs, drives in-run levels and level-up cards, and resets every run.
- **Rank XP** is awarded at the end of every run, drives the persistent **Rank** and is never lost.

### Earning Rank XP *(tunable)*
Rank XP comes from what the player achieves in a run: kills (weighted by enemy type), waves cleared (rising with wave number) and boss kills (a large bonus). The game-over screen shows the breakdown, the Rank bar filling and any rank-ups with their unlocks.

### Ranks and unlocks
Ranks need progressively more Rank XP. **Rank 20 is the cap for v1.** Early ranks come quickly. A new player should reach rank 2 after their first run and see a new unlock almost every run through rank 6.

| Rank | Unlock |
|---|---|
| 1 | Spells: Fireball, Ice Crystals · Passives: Swift Casting, Vitality |
| 2 | **Chain Lightning** spell added to the pool |
| 3 | **Fleet Foot** passive added to the pool |
| 4 | **Flame Trail** spell added to the pool |
| 5 | **Magnetism** passive · **1 reroll** of level-up cards per run |
| 6 | **Frost Nova** spell added to the pool |
| 8 | Permanent: +5% maximum health |
| 10 | Starting bonus: begin runs with the Surge meter half full |
| 12 | Permanent: +5% faster spell cooldowns |
| 14 | **2 rerolls** per run |
| 16 | Permanent: +5% movement speed |
| 18 | Starting bonus: Fireball begins every run at level 2 |
| 20 | Permanent: +5% spell damage · A "Rank 20" badge on the main menu and game-over screen |

All persistent bonuses are deliberately small (about +5% each) so skill and in-run choices always matter more (see Anti-Goals). Rank XP keeps accumulating past rank 20 and is displayed, but v1 adds no further unlocks.

### What is saved
Rank and Rank XP, unlocks, the high-score table, lifetime stats (total kills, best wave, runs played, the most-used spell) and settings (volume levels, screen shake, reduced flashing).

- The save carries over between game updates. Future releases must keep existing progress intact.
- Settings include a **Reset Progress** option behind a confirmation step.
- Settings include **Export Progress** and **Import Progress**: the player can copy their save out as a text code and paste it back in. Without accounts, browsers (Safari in particular) may clear stored site data, so this gives players a way to back up and move their progress. *(Claude's call)*
- No accounts, cloud saves or online leaderboards in v1.

## 14. Visual Direction

- **Style:** detailed, clean, stylized pixel art, more refined than basic 8-bit. The caster and every undead type have recognisable sprites with simple animations: walk, attack, hit and death, plus a casting flourish for the player.
- **Palette:** dark charcoal and slate night tones, mossy olive and brown ground, and desaturated sickly-green undead. **Bright accents are reserved for magic and meaning:** fire orange and red, ice cyan, lightning yellow-white, XP orbs a distinct glowing teal, and health red. Accent colors carry meaning, so the world itself stays muted.
- **Atmosphere:** moonlight, drifting ground fog, soft shadows, flickering lantern pools near the chapel, and a permanent screen vignette. Spells cast real light onto their surroundings, so magic visibly lights up the dark.
- **Combat effects:** fire bursts and embers, ice shards and frost rings, crackling lightning arcs, enemies dissolving into ash or bone fragments, toxic green Rotbloat bursts, and a short screen shake on big impacts (it can be turned off). Remains fade or are capped so they never clutter.
- **Readability first:** the player character always has a clear outline or glow and stays visible above every spell effect and enemy. Dangerous telegraphs (charge paths, slam rings, swelling Rotbloats) draw above spell effects.

## 15. Sound Direction

- **Ambience:** night wind, creaking wood, distant crows, a far-off tolling bell and the moans of the risen in the distance.
- **Spells:** a distinct cast and impact sound for each spell, such as the whoosh and boom of a fireball, crystalline chimes for ice and a crackling snap for lightning. Sounds are mixed so dozens of casts at once don't turn into noise.
- **Enemies:** groans that rise as undead get closer, attack sounds and death sounds per type. The Rotbloat's swell and the boss's roar telegraph their attacks.
- **Events:** a wave-start bell, wave cleared, an XP orb collect tick that rises in pitch during rapid pickups, a level-up chime, card select, pickups, the Surge-ready cue and activation, and a low-health heartbeat.
- **Music:** a dynamic score that intensifies with the wave number and the number of enemies on screen, calmer during breathers, with a distinct boss theme.
- **Controls:** separate volume for music and effects, plus mute. Audio starts after the player's first interaction, as browsers require.

## 16. (Removed in revision 2)

The between-wave shop, cash economy, guns, ammo and reloading from revision 1 have been removed. Their roles move to level-up cards (build growth), urn pickups (healing) and Rank unlocks (long-term goals).

## 17. Release Acceptance Criteria

The v1 release is complete when:

1. Opening the game in a supported browser reaches the main menu within a few seconds, and one click starts a run.
2. Movement and all controls in section 8 work as described. Spells cast automatically without any aiming input.
3. All five spells and four passives work across all five levels as described, each with a distinct look and sound. The fire-on-frozen bonus works.
4. The level-up screen pauses the game, offers three valid cards, respects slot limits, handles multiple level-ups in a row and uses the fallback cards correctly. Rerolls work once unlocked.
5. Shamblers, Ghouls, Rotbloats and the Abomination appear on schedule and behave as described, with readable telegraphs.
6. Waves escalate endlessly. The HUD always shows the wave, enemies remaining, health, in-run level and XP, the Surge meter and the current build.
7. Surge works as described.
8. Mana crystals, urns and all four pickups work as described.
9. Rank, Rank XP, unlocks, high scores, lifetime stats and settings survive closing and reopening the browser, and can be exported and re-imported as a text code.
10. The main menu, level-up, pause, game-over, high-score, progression and settings screens all work.
11. At the maximum enemy count with a full late-game build, the game holds a steady 144 FPS at High graphics on the primary reference machine (144 Hz, RTX 4070-class), and a steady 60 FPS on the minimum reference laptop. Automatic effect reduction is allowed on the minimum machine only, and gameplay and readability must be unaffected. Gameplay behaves identically at both frame rates.
12. Playtesting meets the difficulty targets in section 10.

## 18. Future Scope (Explicitly Out of v1)

Planned for later releases and intentionally excluded now. Most of this carries over from the original pitch, adapted to the magic theme:

- **More spells:** for example an arcane piercing beam (in place of the Sniper) and a rapid-fire arcane barrage (in place of the Minigun)
- **Spell evolutions:** maxing certain spell-and-passive pairs transforms a spell into a stronger version
- **More enemies:** the Brute equivalent, an armored Grave Knight that resists damage and hits hard
- **More passives:** a critical-damage passive (Deadeye) and a one-time revive per run (Second Wind)
- **More characters:** additional casters with different starting spells and stats (in place of skins)
- **More maps,** more environmental hazards and destructible barricades
- **Game modes:** Nightmare (stronger undead, fewer heals) and Last Stand (defend a central objective)
- **Platform:** touch and mobile controls, gamepad support, online leaderboards, accounts and cloud saves, multiplayer

v1 should leave room for these to be added naturally: more spells and passives in the same card pool, more rank rows past 20, additional casters and maps reachable from the menu.

## 19. Left to the Design Phase

These are deliberately not decided here: the technology choice and code organisation; exact tuning values (all *(tunable)* numbers); the exact in-run XP curve, Rank XP curve and score formula; how spells pick their targets (nearest, random or densest cluster) beyond what each spell description states; the art and audio production approach, including whether assets are made, generated or sourced; the exact map layout and crystal and urn positions; how the save format stays compatible across updates; and the hosting and deployment target.
