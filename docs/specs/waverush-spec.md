# WAVE RUSH: Product Specification (Initial Release)

**Status:** Draft for approval
**Date:** 2026-12-17
**Scope:** First playable release (v1). The full vision is listed under *Future Scope* and is intentionally excluded here.

This document describes **what** the game is and **what the player experiences**. It deliberately contains no implementation details (engines, libraries, file formats, code structure). Those belong in the design phase documents.

Numbers marked *(tunable)* are starting values that set the intended feel. Playtesting is expected to adjust them. The intent behind each number matters more than the number itself.

---

## 1. Vision and Intent

WAVE RUSH is a 2D top-down, wave-based zombie survival game that runs in a web browser. It draws on Call of Duty Zombies, The Last Stand and classic arcade survival games. The player holds out at an abandoned gas station against endless, escalating waves of zombies. Between waves they earn cash, buy weapons and upgrades, and survive for as long as they can.

**The central experience is the urge to survive "just one more wave."** Every design decision should serve that loop:

- **Instant start.** Open the page and be playing within seconds. There are no long menus and no tutorial wall.
- **Satisfying kills.** Every shot, hit and kill has clear visual and audio feedback.
- **Escalation you can feel.** Each wave is noticeably more intense than the last.
- **Meaningful choices.** Every purchase and upgrade changes how the next wave plays.
- **Progress even in defeat.** XP and levels persist across runs, so a failed run still moves the player forward.

**Identity:** a polished, addictive arcade shooter with a gritty, dark, stylized pixel-art look.

## 2. Goals, Non-Goals, Anti-Goals

### Goals (v1)
- One complete, replayable endless Survival mode on one map.
- Responsive movement and shooting that feel good within the first ten seconds.
- A clear difficulty curve: early waves are approachable, and later waves become chaotic and demanding.
- A fast shop between waves that adds strategy without slowing the pace.
- Persistent XP, levels, unlocks and high scores saved in the player's browser.
- A cohesive dark pixel-art and audio atmosphere.

### Non-Goals (v1). Deferred, not rejected
See *Future Scope* (section 19).

### Anti-Goals. The release fails if any of these are true, even if everything "works"
- **Slow to play:** the player has to get through menus, cutscenes or a tutorial before they can shoot zombies.
- **Unreadable chaos:** the player loses track of their character, their cursor or incoming threats in late waves.
- **Unfair deaths:** damage from enemies the player couldn't see coming, untelegraphed boss attacks, or being trapped by spawns.
- **Grind beats skill:** persistent upgrades become so strong that progression matters more than play. Permanent bonuses must stay modest.
- **Shop fatigue:** the shop feels like a chore or stalls the rhythm between waves.
- **Lost progress:** saved levels or high scores disappear unexpectedly, including across future game updates.

## 3. Approaches Considered (Product Scope)

| Option | Description | Outcome |
|---|---|---|
| Full-vision spec | Spec all 6 weapons, 5 zombie types, 6 perks, skins and multiple maps, with a marked first release | Rejected. Too much detail on features that won't be built yet. |
| **Initial-scope spec** | Spec only the first playable release, listing everything else as future | **Chosen by the user.** Keeps v1 focused and achievable. |
| High scores only | Persistence limited to a local high-score table | Rejected. Loses the "progress even when you die" pull. |
| **XP + levels + high scores** | Runs award XP, levels unlock content and modest bonuses, and high scores persist | **Chosen by the user.** |

**Content choices for v1** (Claude's calls, made under the creative control the user granted):

- **Weapons:** Pistol, Shotgun, SMG and Assault Rifle. They cover close range, spray and all-round fire. The Sniper and Minigun are specialised power picks better suited to later unlocks.
- **Zombies:** Walker, Runner and Bloater, plus the Abomination boss. Bloaters reward positioning and chain kills, which adds more to v1 than the Brute does.
- **Perks:** Quick Hands, Juggernaut, Marathon and Scavenger. Four perks for three slots keeps the choice meaningful. Deadeye depends on a deeper critical-hit build, and Second Wind suits longer runs, so both are deferred.

## 4. Platform and Access

- Plays directly in current desktop versions of Chrome, Edge, Firefox and Safari. No installation, account or server connection required.
- Controls are keyboard and mouse only. Touch and gamepad are out of scope for v1.
- The game renders at a fixed 16:9 widescreen layout (720p-equivalent) and scales to fit the browser window. The pixel art stays crisp, the aspect ratio is preserved and nothing gets cropped.
- Target smoothness is a steady 60 frames per second on a typical mid-range laptop, including in late waves at the maximum zombie count.
- The game becomes playable within a few seconds of the page loading. The total download stays small, a few megabytes at most *(tunable)*.
- The game can be served as plain static files from any basic web host, or opened locally. Deployment specifics are left to design. *(Claude's call)*
- **Reference hardware for the 60 FPS target:** a mid-range laptop about 5 years old with integrated graphics, running a current Chrome. *(Claude's call)*
- **Playtesting:** the project owner plays builds as a first-time and a returning player. Difficulty targets (section 11) are verified by observed play, and ideally by at least one person who has never played the game. *(Claude's call)*

## 5. Core Game Loop

```
Main Menu ──► [Wave N] ──► Wave Cleared ──► Intermission (Shop) ──► [Wave N+1] ──► ...
                 │                                                       │
                 └───────────────── player dies ◄────────────────────────┘
                                         │
                                    Game Over (score, XP, level-up, unlocks)
                                         │
                              Play Again (one click)  /  Main Menu
```

1. **Wave start:** a banner ("WAVE 5") and a warning sound announce the wave. Zombies then pour in from the edges of the map.
2. **Combat:** the player moves, aims, shoots, reloads, uses the environment and avoids being surrounded. Kills earn cash, score and Adrenaline.
3. **Wave cleared:** the wave ends when every zombie in it is dead. A "WAVE CLEARED" banner shows the wave-clear cash bonus.
4. **Intermission:** a short preparation period (about 25 seconds, *tunable*). The shop opens automatically, loot crates may appear and destroyed explosive barrels are restored. A visible countdown shows when the next wave starts. The player can press **Ready** to start the next wave immediately.
5. **Repeat** until the player dies.
6. **Game over:** a run summary, XP awarded, any level-ups and new unlocks, and the high-score result. Starting a new run takes one click.

## 6. The Map: Abandoned Gas Station

A single compact night-time map, large enough to move around obstacles and small enough to keep combat intense. The playable area is roughly two to three screens across. The view follows the player and stops at the map edges.

### Layout and features
- **Central convenience store:** a solid building that blocks movement, bullets and line of sight. Players use it as cover and to kite zombies around.
- **Gas pump island under a canopy:** pumps act as solid obstacles. The canopy lights cast the brightest pool of light on the map.
- **Cracked roads** run along two sides, with **abandoned vehicles** acting as solid obstacles.
- **Fences** mark parts of the perimeter, with **dead grass** and debris filling the gaps.
- **Four zombie spawn areas**, one per side of the map: north road, south road, east field and west lot. Zombies enter from off-screen at these areas.

### Environmental interactions (v1)
- **Explosive barrels:** about 4 to 6 placed around the map. A few shots make a barrel explode, damaging every zombie *and* the player within its radius. Destroyed barrels are restored at the start of each intermission.
- **Destructible barricades:** wooden barricades block several gaps in the fence. Zombies that reach a barricade stop to tear it down, which takes several seconds and is shown by visible damage stages. Barricades also block the player's movement, but the player can shoot over them. Damaged and destroyed barricades can be repaired from the shop.
- **Loot crates:** 1 or 2 crates appear at random open spots at the start of each intermission. Occasionally one also appears mid-wave. The player opens a crate by walking over it. Contents are random: an ammo refill for the equipped weapon, a cash bundle, or a small health pack.

*Deferred:* exploding vehicles and explosive gas pumps.

## 7. Player Character

- **Health:** 100 by default *(tunable)*. Health does **not** regenerate on its own. It comes back from the shop, health packs in loot crates and the Juggernaut perk's higher maximum. Players should feel each hit.
- **Damage feedback:** a brief red flash at the screen edges, a sound and a small knockback. A short period of invulnerability after each hit (about 0.5 seconds, *tunable*) stops a crowd from killing the player instantly.
- **Low health:** below 25% health, the vignette pulses red and a heartbeat sound plays.
- **Movement:** smooth, responsive eight-direction movement with quick acceleration and stopping. At base speed, the player moves faster than Walkers and slower than Runners. Walker speed scaling is capped so Walkers never outrun an unbuffed player. Speed buffs (Marathon, Adrenaline, permanent bonuses) *are* allowed to let the player outpace Runners. That is part of what makes those buffs feel powerful. *(Claude's call)*
- **Aiming:** the character always faces the mouse cursor, independent of the direction they're moving. Moving one way while shooting another is a core skill.
- **Death:** at 0 health the run ends with a short death animation, then the game-over screen.

## 8. Controls

| Input | Action |
|---|---|
| W A S D | Move (eight directions) |
| Mouse | Aim (a visible crosshair cursor) |
| Left mouse | Fire. Hold for automatic weapons, click per shot for the Pistol and Shotgun. |
| R | Reload |
| 1 to 4 | Switch to the weapon in that slot (slot 5 is reserved for future weapons) |
| Mouse wheel | Cycle through owned weapons *(Claude's call: added for convenience)* |
| Space | Activate Adrenaline when the meter is full |
| Escape | Pause or unpause |

- Pulling the trigger on an empty magazine reloads automatically if reserve ammo remains.
- Switching weapons cancels a reload in progress.
- The game pauses automatically when the browser tab loses focus.

## 9. Weapons

The player starts every run with the **Pistol** and carries every weapon they own, switching instantly between them. Weapons are bought in the shop. Some must first be unlocked by player level (see section 14).

| Weapon | Slot | Role | Fire mode | Damage per shot | Fire rate | Magazine | Reload | Price *(tunable)* |
|---|---|---|---|---|---|---|---|---|
| Pistol | 1 | Reliable fallback | Semi-auto | Low to medium | Medium | Small (12) | Fast | Free (starting) |
| Shotgun | 2 | Close-range crowd breaker. Spread of pellets with strong knockback. | Pump (per click) | Very high up close, falls off with distance | Slow | Small (6) | Slow (shell by shell) | $750 |
| SMG | 3 | Fast spray for mobile fights | Automatic | Low | Very high | Medium (30) | Fast | $1,250 |
| Assault Rifle | 4 | All-rounder, accurate at range | Automatic | Medium | High | Medium-large (30) | Medium | $2,000 |

### Ammunition
- Each weapon has a magazine plus a reserve. The HUD shows both, for example "24 / 120".
- **The Pistol has unlimited reserve ammo**, so the player can never be left defenseless. Every other weapon has a finite reserve.
- Reserve ammo is refilled through the shop (per weapon) and through ammo drops in loot crates.

### Critical hits ("HEADSHOT")
- Every shot has a chance to land a **critical hit** (base about 5%, *tunable*). In a top-down view this stands in for the headshot.
- A critical hit deals extra damage (about ×2, *tunable*), shows a distinct "HEADSHOT" flourish and a sound, and pays bonus cash and score.

### Weapon upgrades
Each weapon has **three upgrade levels**, bought in order from the shop. Each level visibly improves the weapon and shows its level on the HUD and in the shop (for example ★★☆). Upgrade costs rise with each level (about 50%, 100% and 150% of the weapon's base price, *tunable*). For the free Pistol they are flat amounts.

| Weapon | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Pistol | +Damage | +Magazine | +Critical-hit chance, faster reload |
| Shotgun | +Pellets/damage | Faster reload | +Magazine, tighter spread |
| SMG | +Damage | +Magazine | Faster reload, +critical-hit chance |
| Assault Rifle | +Damage | Faster fire rate | +Magazine, +critical-hit chance |

A fully upgraded weapon should feel clearly stronger, roughly 1.5 to 2 times as effective as the base version, without trivialising the waves where it's first affordable.

### Weapon feel (all weapons)
Each weapon has a distinctive firing sound, a muzzle flash, visible shots or tracers, an impact effect on hits, small recoil feedback and a recognisable silhouette in the player's hands.

## 10. Zombies

Zombies chase the player, move around obstacles, attack barricades in their path and deal melee damage on contact. Each type should be identifiable **at a glance by its silhouette and color**, even in a crowd.

| Type | First appears | Speed | Health | Threat | Behavior |
|---|---|---|---|---|---|
| **Walker** | Wave 1 | Slow (well below the player's speed) | Low | Low | Shambles straight at the player. Dangerous only in numbers. |
| **Runner** | Wave 3 | Fast (faster than the player) | Lower than a Walker | Medium | Sprints at the player. Arrives in smaller numbers mixed into waves. Visually leaner, with a twitchy animation. |
| **Bloater** | Wave 5 | Slow | High | High | Swollen and glowing faintly. **Explodes when killed**, damaging nearby zombies (and the player if close). If it reaches the player alive, it swells for a short, clearly telegraphed moment (about 0.75 seconds) and then explodes. Killing one inside a crowd is a deliberate tactic. |
| **The Abomination** (boss) | Every 10th wave | Slow walk, very fast charge | Very high | Extreme | See below. |

### The Abomination (boss)
- Appears on **waves 10, 20, 30 and so on**, with a reduced escort of regular zombies. Each appearance is tougher than the last.
- A boss health bar is shown prominently at the top of the screen, along with a distinct boss warning and music.
- **Charge attack:** the Abomination roars and plants its feet (a clear telegraph of about 1 second), then charges in a straight line. A hit deals heavy damage and knocks the player back. If it slams into a solid obstacle, it is briefly stunned and takes extra damage. Dodging a charge into a wall is the intended counterplay.
- **Summon:** every so often it lets out a howl that calls a small group of Walkers and Runners in from the spawn areas. Summoned zombies count as part of the wave: the "zombies remaining" counter goes up when they arrive, and the wave ends only when the boss and every summoned zombie are dead. *(Claude's call)*
- **Melee:** a heavy swipe if the player gets too close.
- **Reward:** a large cash payout, a big score bonus and an XP bonus when killed.

### Fairness rules
- Zombies never spawn on screen or right next to the player.
- Every high-damage attack (Bloater explosion, boss charge) has a readable telegraph in both sound and visuals.
- An arrow or glow at the screen edge briefly marks spawn areas when a wave begins.

## 11. Waves and Difficulty

- **Endless.** Waves continue until the player dies. There is no win state.
- **The HUD always shows the current wave number and the number of zombies remaining.**
- Zombies trickle in over the course of a wave rather than all at once. Only a limited number are on the map at one time (about 30 to 40, *tunable*), and the rest arrive as others die. This keeps late waves chaotic but readable and smooth.

### Escalation per wave *(tunable)*
- **Zombie count** rises every wave. Wave 1 has about 8 zombies.
- **Zombie health** rises gradually.
- **Movement speed** rises slightly, up to a cap so Walkers never outrun the player.
- **The enemy mix** shifts toward more Runners and Bloaters as waves go on.
- **The spawn pace** quickens.
- **Boss waves** (10, 20 and so on) replace part of the regular count with the Abomination. Its health scales with each appearance.

### Difficulty targets (success criteria for tuning)
- A first-time player with just the Pistol can comfortably clear waves 1 to 3.
- A typical new player's first run ends around waves 6 to 9.
- A skilled player with good shop choices regularly reaches the first boss (wave 10) and can push to wave 15 to 20 and beyond.
- Waves 15 and up feel frantic. Survival depends on positioning, use of the environment, Adrenaline timing and upgrade choices.

## 12. Economy and Shop

### Earning cash *(tunable)*
| Source | Reward |
|---|---|
| Walker kill | $10 |
| Runner kill | $15 |
| Bloater kill | $30 |
| Abomination kill | $1,000 |
| Critical-hit ("headshot") kill | +50% of that kill's value |
| Kill streak (kills chained within about 3 seconds of each other) | Bonus at 5, 10 and 20 chained kills ($25, $75, $200), each with an on-screen callout |
| Wave cleared | $100 × wave number |
| Loot crate cash bundle | A modest random amount |

The **Scavenger** perk increases kill cash. Cash belongs to the current run and resets on death. It is separate from score and XP.

### The shop
- Opens automatically at the start of each intermission as an overlay that shows the countdown. It can be closed and reopened during the intermission. *(Claude's call: a key or button reopens it, chosen during design.)*
- **Quick and intuitive:** large clear tiles, prices always visible, items the player can't afford dimmed, locked items showing "Unlocks at Level X", and one click to buy. A full turn through the shop should take only a few seconds.
- The countdown keeps running while the shop is open, and **Ready** starts the next wave immediately.

| Category | Items | Price *(tunable)* |
|---|---|---|
| **Weapons** | Shotgun, SMG, Assault Rifle (if unlocked) | See section 9 |
| **Upgrades** | The next upgrade level for any owned weapon | See section 9 |
| **Ammo** | Refill reserve ammo for one owned weapon | Scales with the weapon |
| **Health** | Restore to full health | $250, rising slightly with the wave |
| **Barricades** | Repair all barricades to full | $150 |
| **Perks** | Any unlocked perk, into a free perk slot | 1st perk $1,000 · 2nd $1,750 · 3rd $2,500 |

## 13. Perks and Adrenaline

### Perks
Perks are bought in the shop and **last for the rest of the run**, ending when the player dies. A player can hold **up to three perks**. The number of available slots grows with player level (section 14). The same perk can't be bought twice, and a perk can't be removed once bought.

| Perk | Effect *(tunable)* | HUD icon |
|---|---|---|
| **Quick Hands** | Reloads about 30% faster | Yes |
| **Juggernaut** | Maximum health +50%, and the player is healed by the added amount | Yes |
| **Marathon** | Movement speed about +15% | Yes |
| **Scavenger** | About +25% cash per kill | Yes |

### Adrenaline (special ability)
- The **Adrenaline meter** fills from kills, with critical-hit kills and tougher zombies filling more. It carries over between waves within a run.
- When it's full, the meter glows and pulses and a cue sound plays. Pressing **Space** activates it.
- **For about 8 seconds:** movement speed about +30%, reload speed about +50% and weapon damage about +25% *(tunable)*.
- While active, the screen shows a strong but readable effect, such as a warm color tint, a heartbeat-synced pulse or motion trails. The meter drains visibly as the effect runs out.
- A full charge should come roughly once or twice per mid-game wave, so it feels like a power moment rather than a constant buff.

## 14. Progression (Persistent)

Progress persists across runs and browser sessions on the same device and browser. **XP is always kept, even when the player dies.**

### Earning XP *(tunable)*
XP comes from what the player achieves in a run: kills (weighted by zombie type), each wave cleared (rising with wave number), critical-hit kills, kill streaks and boss kills (a large bonus). The game-over screen shows an XP breakdown, the XP bar filling and any level-ups with their unlocks.

### Levels and unlocks
Levels need progressively more XP. **Level 20 is the cap for v1.** Early levels come quickly. A new player should reach level 2 after their first run and see a new unlock almost every run through level 6.

| Level | Unlock |
|---|---|
| 1 | Pistol and Shotgun available · Quick Hands and Juggernaut perks · **1 perk slot** |
| 2 | **SMG** available in the shop |
| 3 | **Marathon** perk · **2nd perk slot** |
| 4 | **Assault Rifle** available in the shop |
| 5 | **Scavenger** perk · Starting bonus: begin runs with +$250 cash |
| 6 | **3rd perk slot** |
| 8 | Permanent: +5% maximum health |
| 10 | Starting bonus: begin runs with the Adrenaline meter half full |
| 12 | Permanent: +5% reload speed |
| 14 | Starting bonus: begin runs with +$500 cash (replaces the +$250 bonus) |
| 16 | Permanent: +5% movement speed |
| 18 | Starting bonus: Pistol begins every run at upgrade level 1 |
| 20 | Permanent: +5% damage · A "Level 20" badge on the main menu and game-over screen |

All persistent bonuses are deliberately small (about +5% each) so skill and in-run choices always matter more (see Anti-Goals). XP keeps accumulating past level 20 and is displayed, but v1 adds no further unlocks.

### What is saved
Player level and XP, unlocks, the high-score table, lifetime stats (total kills, best wave, runs played) and settings (volume levels, screen-shake preference).

- The save carries over between game updates. Future releases must keep existing progress intact.
- Settings include a **Reset Progress** option behind a confirmation step.
- Settings include **Export Progress** and **Import Progress**: the player can copy their save out as a text code and paste it back in. Without accounts, browsers (Safari in particular) may clear stored site data, so this gives players a way to back up and move their progress. *(Claude's call)*
- No accounts, cloud saves or online leaderboards in v1.

## 15. Score and High Scores

- **Score** measures run performance, separate from cash. It comes from kills (weighted by type), critical hits, kill streaks, waves cleared and boss kills.
- The **high-score table** keeps the top 10 runs: score, wave reached, kills and date.
- The game-over screen highlights a new high score or a new best wave.
- The main menu shows the best score and best wave at a glance.

## 16. User Interface

The style is clean and modern but pixel-art inspired. Text is crisp and readable over busy action, and the HUD stays at the screen edges so it never covers the action.

### HUD layout
```
┌──────────────────────────────────────────────────────────────────┐
│ ♥ [██████████░░░] 75/100      WAVE 7          $ 2,340            │
│ [QH][JG]  (perk icons)      ZOMBIES: 18                          │
│                          [=== BOSS HEALTH ===]  (boss waves only) │
│                                                                  │
│                         (gameplay area)                          │
│                                                                  │
│ ADRENALINE [▓▓▓▓▓▓░░░░] SPACE         [1]PST [2]SHG [3]SMG [4]AR │
│                                       SHOTGUN ★★☆     6 / 24     │
└──────────────────────────────────────────────────────────────────┘
```
- Top left: health bar with numbers, and perk icons underneath.
- Top center: wave number, zombies remaining, and the boss health bar on boss waves.
- Top right: cash. Gains pop up briefly ("+$15").
- Bottom left: Adrenaline meter, which pulses when full.
- Bottom right: owned weapon slots, the current weapon's name and upgrade level, and magazine / reserve ammo. Ammo turns red when low, with a "RELOAD" prompt when the magazine is empty.
- Transient callouts: wave banners, "HEADSHOT", streak callouts and "WAVE CLEARED +$700".

### Screens
- **Main menu:** title art, a big **Play** button (the default action, so Enter or a click starts a run), High Scores, Progression (level, XP bar and the unlock list with locked items previewed), and Settings. Best score and best wave are shown at a glance.
- **First-run hints:** instead of a tutorial, the first run briefly shows a small control overlay (WASD, mouse, R, Space) during wave 1, which fades once the player has moved and fired. Short contextual tips appear the first time something happens, such as the first shop or the first full Adrenaline meter.
- **Pause menu (Escape):** Resume, Restart Run (with confirmation), Settings, Quit to Main Menu (with confirmation). The game is fully frozen and dimmed behind it.
- **Shop:** see section 12.
- **Game over:** wave reached, kills, score, a new high-score callout, the XP breakdown, the level bar animation and any new unlocks. Buttons: **Play Again** (the default) and Main Menu.
- **High scores:** the top-10 table.
- **Settings:** master, music and sound-effect volume, mute, a screen-shake toggle and Reset Progress.

## 17. Visual Direction

- **Style:** detailed, clean, stylized pixel art, more refined than basic 8-bit. Characters and zombies have recognisable sprites with simple animations: walk, attack and death, plus the player's aim and firing poses.
- **Palette:** dark charcoal backgrounds, olive and brown environments, desaturated green zombies, and **orange, red and yellow accents** reserved for lighting, muzzle flashes, health, cash and danger. Accent colors carry meaning, so they should stay scarce.
- **Atmosphere:** a night setting with pools of light from the canopy and street lights, subtle drifting fog, soft shadows and a permanent screen vignette.
- **Combat effects:** muzzle flashes, tracers, impact sparks, blood splatter and lingering decals (faded or capped so they never clutter), explosion flashes and smoke, and a short screen shake on explosions and heavy hits (it can be turned off).
- **Readability first:** the player, the cursor and dangerous enemies must stay readable against the dark background at all times, including in the heaviest late-wave scenes.

## 18. Sound Direction

- **Ambience:** night-time ambience (wind, buzzing lights, distant sirens) and distant zombie groans.
- **Weapons:** a distinct firing sound and reload sound per weapon, a dry-fire click when empty, and bullet impact sounds.
- **Zombies:** idle groans that rise as zombies get closer, attack sounds, and death sounds per type. The Bloater's swell and the boss's roar telegraph their attacks.
- **Events:** a wave-start warning (siren or horn), wave cleared, kill-streak and headshot stings, a cash pickup sound, shop purchase confirmation, the Adrenaline-ready cue and activation, and a low-health heartbeat.
- **Music:** a dynamic score that intensifies with the wave number and the number of zombies on screen, calmer during intermissions, with a distinct boss theme.
- **Controls:** separate volume for music and effects, plus mute. Audio starts after the player's first interaction, as browsers require.

## 19. Future Scope (Explicitly Out of v1)

Planned for later releases and intentionally excluded now:

- **Weapons:** Sniper Rifle, Minigun
- **Zombies:** the Brute (heavily armored melee tank)
- **Perks:** Deadeye (critical damage), Second Wind (one revive per run)
- **Environment:** exploding vehicles, explosive gas pumps
- **Progression:** character skins, additional maps, levels beyond 20
- **Game modes:** Nightmare (limited ammo, stronger zombies) and Last Stand (defend a central objective)
- **Platform:** touch and mobile controls, gamepad support, online leaderboards, accounts and cloud saves, multiplayer

v1 should leave room for these to be added naturally: weapon slot 5, more perk choices for the same three slots, more unlock rows past level 20, and additional maps reachable from the menu.

## 20. Release Acceptance Criteria

The v1 release is complete when:

1. Opening the game in a supported browser reaches the main menu within a few seconds, and one click starts a run.
2. The player can move in one direction while aiming and firing in another, and all controls in section 8 work as described.
3. All four weapons, their three upgrade levels and ammo behave as described, with distinct feel and sound.
4. Walkers, Runners, Bloaters and the Abomination appear on schedule and behave as described, with readable telegraphs.
5. Waves escalate endlessly, and the HUD always shows the wave and the zombies remaining.
6. The intermission shop sells every item category in section 12 and can be used quickly, with Ready skipping the countdown.
7. All four perks and Adrenaline work as described. Perk slots and unlocks follow player level.
8. Explosive barrels, barricades and loot crates work as described.
9. XP, levels, unlocks, high scores, lifetime stats and settings survive closing and reopening the browser, and can be exported and re-imported as a text code.
10. The main menu, pause, shop, game-over, high-score, progression and settings screens all work.
11. The game holds a steady 60 FPS at the maximum zombie count on a typical mid-range laptop.
12. Playtesting meets the difficulty targets in section 11.

## 21. Left to the Design Phase

These are deliberately not decided here: the technology choice and code organisation; exact tuning values (all *(tunable)* numbers); the exact XP curve and score formula; the art and audio production approach, including whether assets are made, generated or sourced; the exact map layout and barricade and barrel positions; how the shop is reopened during an intermission; how the save format stays compatible across updates; and the hosting and deployment target.
