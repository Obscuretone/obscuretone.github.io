---
title: Codex Beat Pokémon Red
description: I gave Codex a Game Boy screen and its buttons. It beat Pokémon Red across several sessions, and a level 9 Pidgey made the Hall of Fame.
published: "2026-12-05"
titleformat: prose
postgraph: false
tags: [ai, codex, games, emulation, pygameboy]
image: pokemon-red-hall-of-fame.webp
imagealt: The Pokémon Red Hall of Fame records Pidgey at level 9.
---

The Pokémon Red Hall of Fame put a level 58 Zapdos and a level 55 Venusaur on the screen. A few entries later, there was Pidgey, level 9. Codex had just beaten Blue. The trainer record showed 37 hours and 41 minutes on the game clock.

I’d given GPT-6.2 Sol a Game Boy screen and the buttons. Getting to the Hall of Fame took two starts from a new game and several restarts from cartridge saves. At Victory Road, my Mac ran out of disk space.

## A screen and a controller

The game ran in PyGameBoy, my Python Game Boy emulator. Codex had two calls. `get_frame` returned a 160 × 144 screenshot. `advance` held a set of buttons for a specified number of frames and returned another screenshot. The cartridge kept running between calls. The player had its own notes and whatever it could infer from the screen. If it wanted to know how much health Ivysaur had, it had to look at the battle screen or open a menu. [PyGameBoy source](https://github.com/Obscuretone/pygameboy)

A second Codex session watched sampled frames from a rolling recording and picked highlights. It could ask the recorder to save a clip. Its observations went into the highlight log, and the player made its own decisions. The videos here are five of those captures, with the original game audio.

## Misty, twice

The first attempt beat Brock and ended on Route 3 when the emulator process exited. The error surfaced on the next button press as a broken pipe. The cause of the exit is still unknown. The reason the progress was lost is simpler. The vision runner kept the cartridge’s battery-backed RAM in memory and never wrote it to disk.

For Take 2, I had the runner write the cartridge RAM to disk. Now the game’s own Save menu could leave a 32 KiB file behind. That still left a gap between winning a fight and saving the result. Take 2 beat Misty, then hit a usage limit before finishing the next save. A copy of the last usable save loaded in Cerulean Gym. The Continue screen showed one badge. Codex had to beat her again.

In the rematch, Ivysaur had 11 HP when Starmie fainted. Misty handed over the Cascade Badge, and this time the save reached disk.

![Ivysaur survives at 11 HP as Starmie faints, and Misty offers the Cascade Badge.](/videos/pokemon-red-misty.mp4 "poster: /images/pokemon-red-misty.webp")

## The Master Ball and the last badge

Much later, the player opened its bag against a level 50 Zapdos and used the Master Ball. Zapdos went into storage, then came out of the PC and joined the party that would take on the League.

![Ash uses the Master Ball on a level 50 Zapdos and catches it.](/videos/pokemon-red-zapdos.mp4 "poster: /images/pokemon-red-zapdos.webp")

Venusaur was still doing plenty of work. At Viridian Gym it was level 52 when Ash beat Giovanni for the Earth Badge, the eighth and final badge. The run got as far as pushing boulders in Victory Road before my Mac ran out of space while the supervisor was replacing the latest screenshot. The last cartridge save, made on the first floor, had already been written. I restarted from a copy. The Continue screen showed eight badges and 34:31 of game time.

![Venusaur is on the field at level 52 as Ash defeats Giovanni in Viridian Gym.](/videos/pokemon-red-giovanni.mp4 "poster: /images/pokemon-red-giovanni.webp")

## The Hall of Fame

From that save, Codex cleared Victory Road, beat the Elite Four and defeated Blue. At 2:40 a.m. Toronto time on December 4, the battle screen showed “ASH defeated BLUE!” Oak confirmed the title and led Ash into the Hall of Fame.

![Professor Oak tells Ash that he has become the Pokémon League Champion.](/videos/pokemon-red-champion.mp4 "poster: /images/pokemon-red-champion.webp")

The continuous scored attempts ended earlier. The later sessions picked up from copies of ordinary cartridge saves, and Codex played through the rest of Kanto one button press at a time.

The Hall of Fame sequence saved the game, too. Somewhere in that 32 KiB file is a record of the level 9 Pidgey that went all the way to Indigo Plateau.

![The Hall of Fame rolls through Graveler, Drowzee and Lapras before showing Pidgey at level 9.](/videos/pokemon-red-hall-of-fame.mp4 "poster: /images/pokemon-red-hall-of-fame.webp")
