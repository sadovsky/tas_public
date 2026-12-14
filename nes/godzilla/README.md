# Godzilla: Monster of Monsters! – new game, all eight planets in 1:42:58.78 (371,337 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: new game, no passwords.** Power-on, NEW GAME, and every planet
from Earth to Planet X, to the ending. The published run of this game starts
from a password on the last planet; this one plays the whole game.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to learn the board rules, the stage list of each hex and
how fights are scored. They then wrote their own search programs to find the
inputs. No inputs were played or entered by a person.

## How the run works

The game is a board of hexes on each of eight planets. Every hex a monster
crosses is a side-scrolling stage, and a monster that stops next to an enemy
monster fights it. A planet ends when every living player monster has left
from the enemy base.

1. **The board.** A planner (`auto.py`) decides each turn from the board as
   it stands.
   - Godzilla moves 2 hexes a turn and Mothra 4, and only one piece moves
     per turn. Each hex costs a stage of about 1,100-2,900 frames, so the
     plan is mostly about walking as few hexes as possible.
   - Killing the enemy monsters is not required to leave a planet. But they
     come to the player and force fights, and a fight Mothra is caught in
     runs the full clock without a kill. So Godzilla goes to meet them and
     Mothra stays back until the way is clear: Mothra has no fights in this
     run.
   - A monster that dies comes back on the next planet. On Earth, Mars and
     Pluto, once the enemies are dead Godzilla walks into a nearby volcano
     stage and dies there, which saves his whole walk to the base; Mothra
     then flies to the base and leaves alone.
   - On Planet X Ghidora never leaves the base, so Godzilla walks to it and
     kills it there.
   - Each planet was planned with seven variants of these rules (how long
     Godzilla waits before going to the enemy, whether Mothra walks while he
     waits) from the same start, and the shortest was kept.
2. **Stages (about 200, roughly two thirds of the run).** A beam search
   (`stage.py`) holds one action for several frames and keeps the lines that
   are furthest right with the most life.
3. **Fights (44, all Godzilla's; 42 end in a kill).** A second search (`fight.py`) picks
   a fighting style every 16-48 frames (close in and tail-swipe from a
   crouch, kick, punch, heat ray, jump kick, back off) and keeps the lines
   that take the most life from the boss.
   - A fight ends when its clock runs out, and the boss keeps the damage
     for the next one. Most bosses die inside one fight of 1,100-2,600
     frames.
   - Baragon crawls under punches and the heat ray; crouching tail swipes
     hit it.
   - Two bosses outlast the clock once and take a second fight: Baragon
     on one planet, and Ghidora on Planet X.
4. **The ending.** After Mothra leaves Planet X the ending plays with no
   input: "War is over. Godzilla crushed the invaders from Planet X."

| Planet | Frame the next board starts |
|---|---|
| Earth | 20,760 |
| Mars | 55,469 |
| Jupiter | 105,965 |
| Saturn | 164,367 |
| Uranus | 195,915 |
| Pluto | 261,661 |
| Neptune | 306,832 |
| Planet X | 371,337 (last input) |

**Timing:** power-on to the last input; the ending follows.

**Compared to:** no full-game run has been published.
[Publication 5003M](https://tasvideos.org/5003M) (24,515 frames) enters a
password and plays only Planet X. A TASVideos user file by AngryPunk plays a
new game with Godzilla only in 281,942 frames on a different emulator core;
it is unpublished and does not sync on QuickNes, so the two are not directly
comparable, but it is about 89,000 frames shorter than this run. The best
real-time runs on speedrun.com are about 58-61 minutes. This run is a first
complete run, not an optimised one.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Godzilla - Monster of Monsters! (USA), SHA-1 9471686D4C29CE460A20FA64406DCB532A1C7E32 (as BizHawk shows it) ·
Movie file: [godzilla.bk2](godzilla.bk2)
