---
title: Codex Beat Pokémon Red
description: I gave Codex a Game Boy screen and its buttons. Watch it build its team, get stuck in Rock Tunnel and take a level 9 Pidgey to the Hall of Fame.
published: "2026-12-05"
titleformat: prose
postgraph: false
tags: [ai, codex, games, emulation, pygameboy]
image: pokemon-red-hall-of-fame.webp
imagealt: The Pokémon Red Hall of Fame records Pidgey at level 9.
---

The Pokémon Red Hall of Fame put a level 58 Zapdos and a level 55 Venusaur on the screen. A few entries later, there was Pidgey, level 9. Codex had just beaten Blue. The trainer record showed 37 hours and 41 minutes on the game clock.

I’d given GPT-6.2 Sol a Game Boy screen and the buttons. Getting to the Hall of Fame took two starts from a new game and several restarts from cartridge saves. At Victory Road, my Mac ran out of disk space.

Jump to [the catches and evolutions](#how-the-team-came-together), [the stalls](#rock-tunnel-and-snorlax), or [the battle highlights](#three-good-battle-turns).

## A screen and a controller

The game ran in PyGameBoy, my Python Game Boy emulator. Codex had two calls. `get_frame` returned a 160 × 144 screenshot. `advance` held a set of buttons for a specified number of frames and returned another screenshot. The cartridge kept running between calls. The player had its own notes and whatever it could infer from the screen. If it wanted to know how much health Ivysaur had, it had to look at the battle screen or open a menu. [PyGameBoy source](https://github.com/Obscuretone/pygameboy)

A second Codex session watched sampled frames from a rolling recording and picked highlights. It could ask the recorder to save a clip. Its observations went into the highlight log, and the player made its own decisions. The videos keep the original game audio. The reels cut between saved moments, sometimes hours apart.

## The first attempt

On the first attempt, Ash took Squirtle from Oak and caught Pidgey and Pikachu. The Pikachu catch came with Squirtle down to 8 HP. At Brock’s gym, Squirtle took out Onix with Bubble. Those catches belong to the run that ended on Route 3.

![Take 1 footage of Ash choosing Squirtle, catching Pidgey and Pikachu, and Squirtle using Bubble against Brock’s Onix.](/videos/pokemon-red-first-attempt.mp4 "poster: /images/pokemon-red-first-attempt.webp")

The emulator process exited on Route 3. The error surfaced on the next button press as a broken pipe. The cause of the exit is still unknown. The reason the progress was lost is simpler. The vision runner kept the cartridge’s battery-backed RAM in memory and never wrote it to disk.

## Misty, twice

For Take 2, I had the runner write the cartridge RAM to disk. Now the game’s own Save menu could leave a 32 KiB file behind. That still left a gap between winning a fight and saving the result. Take 2 beat Misty, then hit a usage limit before finishing the next save. A copy of the last usable save loaded in Cerulean Gym. The Continue screen showed one badge. Codex had to beat her again.

In the rematch, Ivysaur had 11 HP when Starmie fainted. Misty handed over the Cascade Badge, and this time the save reached disk.

![Ivysaur survives at 11 HP as Starmie faints, and Misty offers the Cascade Badge.](/videos/pokemon-red-misty.mp4 "poster: /images/pokemon-red-misty.webp")

## How the team came together

Take 2 started with Bulbasaur. By Victory Road the Pokédex had 13 entries, counting the three evolved forms. This reel follows all 13 in the order Ash got them. The archive caught the first evolution animation and picked up again with Ivysaur in battle.

![The 13 Pokédex additions in order, including wild catches, two gifts and three evolutions.](/videos/pokemon-red-team-and-evolutions.mp4 "poster: /images/pokemon-red-team-and-evolutions.webp")

| Time in the reel | Pokémon | How it joined |
| --- | --- | --- |
| 0:00 | Bulbasaur | Starter from Professor Oak |
| 0:19 | Rattata | Wild catch |
| 0:29 | Pidgey | Wild catch |
| 0:40 | Ivysaur | Bulbasaur evolves at level 16 |
| 0:57 | Geodude | Wild catch in Mt. Moon |
| 1:08 | Graveler | Geodude evolves at level 25 after Lt. Surge |
| 1:19 | Ekans | Wild catch |
| 1:28 | Drowzee | Wild catch |
| 1:37 | Diglett | Wild catch in Diglett’s Cave |
| 1:46 | Weedle | Wild catch and the tenth entry needed for Flash |
| 1:56 | Venusaur | Ivysaur evolves at level 32 in Rock Tunnel |
| 2:08 | Lapras | Gift at Silph Co. |
| 2:21 | Zapdos | Caught with the Master Ball |

## Rock Tunnel and Snorlax

On the way to Rock Tunnel, Codex reached a dead end below a cliff and had to double back. Inside, it used Drowzee’s Flash, then spent more than four hours getting to the far exit. “This south lane ends at a shelf too,” it logged on one pass. Thirty-seven minutes later, it was backtracking again after finding the west end closed off. At 1:02 in the reel, it finally saves outside the cave.

At 1:23 the reel cuts to a later stall. Ash woke Snorlax with the Poké Flute, chipped it down with Leech Seed and tried to catch it with Great Balls. Snorlax healed itself back to full with Rest. The encounter took about half an hour before a critical hit from Venusaur knocked it out.

![Ash doubles back under a cliff, uses Flash, and saves beyond Rock Tunnel. Later, Snorlax uses Rest before Venusaur knocks it out.](/videos/pokemon-red-rock-tunnel-and-snorlax.mp4 "poster: /images/pokemon-red-rock-tunnel-and-snorlax.webp")

## The Master Ball and the last badge

Much later, the player opened its bag against a level 50 Zapdos and used the Master Ball. Zapdos went into storage, then came out of the PC and joined the party that would take on the League.

![Ash uses the Master Ball on a level 50 Zapdos and catches it.](/videos/pokemon-red-zapdos.mp4 "poster: /images/pokemon-red-zapdos.webp")

Venusaur was still doing plenty of work. At Viridian Gym it was level 52 when Ash beat Giovanni for the Earth Badge, the eighth and final badge. The run got as far as pushing boulders in Victory Road before my Mac ran out of space while the supervisor was replacing the latest screenshot. The last cartridge save, made on the first floor, had already been written. I restarted from a copy. The Continue screen showed eight badges and 34:31 of game time.

![Venusaur is on the field at level 52 as Ash defeats Giovanni in Viridian Gym.](/videos/pokemon-red-giovanni.mp4 "poster: /images/pokemon-red-giovanni.webp")

## Three good battle turns

Geodude stayed at 58 HP while Lt. Surge’s Raichu failed to hurt it and Dig finished the fight. At 0:30, level 13 Drowzee is down to 1 HP against a level 28 Hypno. It puts Hypno to sleep, giving Venusaur time to switch in and use Razor Leaf. At 1:11, Zapdos lands the Thunder that takes out Blue’s level 63 Gyarados in one hit.

![Geodude finishes Raichu with Dig, Drowzee puts Hypno to sleep at 1 HP, and Zapdos uses Thunder against Gyarados.](/videos/pokemon-red-battle-highlights.mp4 "poster: /images/pokemon-red-battle-highlights.webp")

## The Hall of Fame

From that save, Codex cleared Victory Road, beat the Elite Four and defeated Blue. At 2:40 a.m. Toronto time on December 4, the battle screen showed “ASH defeated BLUE!” Oak confirmed the title and led Ash into the Hall of Fame.

![Professor Oak tells Ash that he has become the Pokémon League Champion.](/videos/pokemon-red-champion.mp4 "poster: /images/pokemon-red-champion.webp")

The continuous scored attempts ended earlier. The later sessions picked up from copies of ordinary cartridge saves, and Codex played through the rest of Kanto one button press at a time.

The Hall of Fame sequence saved the game, too. Somewhere in that 32 KiB file is a record of the level 9 Pidgey that went all the way to Indigo Plateau.

![The Hall of Fame rolls through Graveler, Drowzee and Lapras before showing Pidgey at level 9.](/videos/pokemon-red-hall-of-fame.mp4 "poster: /images/pokemon-red-hall-of-fame.webp")
