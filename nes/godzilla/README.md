# Godzilla: Monster of Monsters! – new game, all eight planets in 49:42.41 (179,239 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: new game, no passwords.** Power-on, NEW GAME, and every planet
from Earth to Planet X, to the ending. The published run of this game starts
from a password on the last planet; this one plays the whole game.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to learn the board rules, the stage list of each hex and
how fights are scored. They then wrote their own search programs, most of
them running on a GPU build of the QuickNES emulator, to find the inputs. No
inputs were played or entered by a person.

## How the run works

The game is a board of hexes on each of eight planets. Every hex a monster
crosses is a side-scrolling stage, and a monster that stops next to an enemy
monster fights it. The code's exit check (`Board_AllArrived`) wants only
that every *living* player monster has left from the enemy base: enemies may
be left behind, and a monster that died comes back on the next planet.

1. **Mothra dies at once.** On every planet Mothra crosses one hex and dies
   in that stage on purpose, so Godzilla can finish the planet alone. Her
   deaths come from their own beam search (`deathbeam.py`), which looks for
   the quickest way to lose all her life without being told where the
   hazards are: 1,139 to 2,434 frames each. Walking both monsters to the base
   cost 111,192 frames more in the previous build.
2. **Godzilla's route.** A best-first search over board moves (`planner.py`)
   prices each route with measured stage, fight and turn times and picks the
   cheapest way to the base.
   - Godzilla moves 2 hexes a turn, and every hex costs a stage of about
     550-2,700 frames, so the route crosses as few hexes as it can.
   - One piece moves per turn, then one enemy. Enemies come to the player,
     so the route meets the ones in its way; passing a turn (about 500
     frames) pays only when an enemy is about to walk into the path.
   - Enemy moves barely depend on timing, so routes were scouted with the
     stages skipped and then played for real; after each turn the plan is
     checked against the board and remade if an enemy moved differently.
   - An exact plan was tried on the last four planets and lost 5,841
     frames: a route 500 frames shorter on paper left enemies roaming,
     and they drifted into Godzilla's way.
3. **Stages (131: 123 Godzilla, 8 Mothra; about three fifths of the run).**
   Three beam searches of 16,384-32,768 consoles each (`stagebeam.py`) hold
   one action for several frames and keep the lines furthest right with the
   most life; the fastest result is kept. Searches twice as big did not
   help: what a stage costs depends more on the state it starts in.
4. **Fights (27, all Godzilla's, all end in a kill).** Six settings of a GPU
   fight search (`gpuopt.py`) race for each fight, choosing a style every
   16-48 frames (close in and tail-swipe from a crouch, kick, punch, heat
   ray, jump kick) and scoring boss life taken first, then Godzilla's own
   life and power. The fight clock (`Fight_TimerLo`, 2,400 frames) is never
   drawn; a boss that outlasts it keeps its damage for the next fight.
5. **The ending.** After Godzilla leaves Planet X the ending plays with no
   input: "War is over. Godzilla crushed the invaders from Planet X." It
   runs 12,313 frames to THE END.

| Planet | Frame the next board starts |
|---|---|
| Earth | 13,996 |
| Mars | 33,559 |
| Jupiter | 54,956 |
| Saturn | 81,509 |
| Uranus | 96,962 |
| Pluto | 122,335 |
| Neptune | 145,246 |
| Planet X | 179,239 (last input) |

The first complete run took 564,794 frames (2:36:38); 371,337 and 290,431
came between.

**Timing:** power-on to the last input; the ending follows.

**Compared to:** TASVideos has no full-game run. On YouTube, AngryPunk 2077 has
TASes of the whole game with Godzilla only, another goal:
[1:08:33](https://www.youtube.com/watch?v=72bqq9pnIIo) from a new game (May 2026) and
[1:05:24](https://www.youtube.com/watch?v=fVxESVckn-s) in New Game+ (July 2026).
[Publication 5003M](https://tasvideos.org/5003M) (24,515 frames) enters a
password and plays only Planet X. A TASVideos user file by AngryPunk plays a
new game with Godzilla only in 281,942 frames (1:18:11) on BizHawk's NesHawk
core; it is unpublished and does not sync on QuickNes, but this run is
102,703 frames shorter. The best real-time runs on speedrun.com are about
58-61 minutes.

**Verify it:** BizHawk 2.11.1 (checked: the same RAM as our core 1,500
frames after the last input), QuickNes core, default settings, power-on
start · ROM: Godzilla - Monster of Monsters! (USA), SHA-1 9471686D4C29CE460A20FA64406DCB532A1C7E32 (as BizHawk shows it) ·
Movie file: [godzilla.bk2](godzilla.bk2)

# Password mode ("Destr0y All M0nsters") in 6:38.64 (23,958 frames)

**Category: the password mode of [publication 5003M](https://tasvideos.org/5003M)
by SpaceColonizer.** A password starts Earth with all eight enemy monsters on
the board and both player monsters at level 8; the run ends when Godzilla
leaves Earth with every enemy dead. 557 frames faster than 5003M (24,515).

**Credit:** the first 431 frames, power-on through typing the password to
the first board, are SpaceColonizer's inputs from 5003M, unchanged. Its
author's notes (submission 7836S) were the main source of stage and fight
technique: the heat ray opening, the jump-kick rhythm and the death warps.
Everything after frame 431 was found by the agents' searches.

**How it is faster:** the same plan as 5003M (Mothra dies in her first stage,
Godzilla waits near the middle while the enemies come to him one per turn,
death warps in stages 09 and 16), but every stage and fight was searched on
the GPU, 11 to 22 searches raced per scene. Against an earlier build of
ours, the gains came from stage 16's warp (219 frames), Gezora (215),
Mecha-Godzilla (101), Baragon (82), Hedorah (50) and Ghidora (45). No single
search setting won: the biggest search won four of the eight fights.

**Timing:** power-on to the last input.

**Verify it:** BizHawk 2.11.1 (checked: the same RAM as our core on planet
1, 200 frames after the last input), QuickNes core, default settings,
power-on start · same ROM as above · Movie file:
[godzilla-password.bk2](godzilla-password.bk2)
