# Robin Hood: Prince of Thieves – the whole game in 22:32.09, debug code in 1:51.77

Tool-assisted speedruns made by AI agents (Claude) under human direction.

| Run | Category | Time | Frames | What is played |
|---|---|---|---|---|
| [The whole game](robin-hood-full.bk2) | any%, no codes, no passwords | 22:32.09 | 81,259 | all eight chapters from power-on |
| [Last chapter](robin-hood-castlein.bk2) | debug code, password CASTLEIN | 1:51.77 | 6,717 | the castle battle, the guardian and the Sheriff |
| [Straight to the ending](robin-hood-wedding.bk2) | debug code, password WEDDING | 0:14.99 | 901 | nothing: only the code and the password |

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the battles, duels, map events and passwords work. Programs they wrote
searched for the walks, the battles and the duels. No inputs were played or
entered by a person.

# The whole game in 22:32.09 (81,259 frames)

**Category: any%.** A new game from power-on to the ending. No codes, no
passwords, no Reset, no Game Genie, RAM edits or emulator tricks.

This is the second version, 3,940 frames (65.6 seconds) shorter than our first
(23:37.65, 85,199 frames). Most of that came from better walks, the rest from
the battles and duels.

## How the run works

| Part | Starts at | First version | What happens |
|---|---|---|---|
| Dungeon | 0 | 0 | sword, two keys, Azeem joins, duel with the axeman, out by the hatch |
| 1 Catacombs | 4,249 | 4,309 | detour to a red potion, battle against 32 |
| 2 Forest | 7,787 | 8,634 | past four battle triggers at potion speed |
| 3 Locksley | 9,416 | 10,333 | Duncan and the medallion |
| 4 Marian's house | 14,243 | 15,190 | the medallion opens it; horse ride |
| 5 The bridge | 17,722 | 18,779 | duel with Little John |
| 6 Ten errands | 23,423 | 24,541 | one camp, ten trips: 59% of the run |
| 7 The town | 71,754 | 74,986 | the gatekeeper, battle against 32 |
| 8 The castle | 74,121 | 77,520 | the guards, the guardian, the Sheriff |

1. **Walking is about 59% of the run.** At level 1 Robin walks 1.5 to 1.7
   pixels a frame, less the more he carries. A red potion or the pond's healing
   water gives 2.99 for about 1,020 frames, so drinks go to the longest walks.
2. **Levels are ignored.** Level 2 needs 100 experience and a guard gives 2.
   Robin finishes the game at level 1.
3. **Four skipped battles.** At the forest's west exit, four strips one tile
   wide each start a battle against 64 men. The game tests one map event a
   frame, eight in turn, and at potion speed Robin crosses each strip between
   two tests.
4. **Big battles** send one enemy every 24 frames while fewer than eight are
   out (six in the camp). When the last ally falls early, everyone crowds
   Robin and the battle takes hundreds of frames longer. Frames for the fight,
   first version in brackets: catacombs 941 (1,200), Celts 1,105 (1,332),
   gatekeeper 1,055 (1,228), castle 1,059 (1,413).
5. **The gatekeeper** is struck with the sword from a distance, which starts
   his battle 233 frames sooner than walking into him.
6. **Mortianna's two talks are taken.** The CASTLEIN run skips them, but Robin
   is too slow for that at level 1. A potion would cost more menu time (about
   480 frames) than both talks (423).
7. **The guardian** has 250 HP and only the Druid's dagger hurts him: 32 stabs
   of 8 at level 1, one every 22 frames.
8. **Frame 81,259, the last input:** the last press the closing talk needs. The
   wedding and THE END then play by themselves.

Battles, duels and walks are the best the searches found, not proven minimums.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** TASVideos has no published run of this game. The only
submission, [#1524 by Cardboard](https://tasvideos.org/1524S) (2007,
cancelled), plays the whole game in 85,332 frames, also up to its last input:
4,073 frames (67.8 seconds) longer. It is still faster in two duels, the axeman
(492 frames against 546) and the weapons master (828 against 832).

**Credit:** Cardboard's movie was studied as a guide. These ideas come from it:
the order of places, drinking red potions for speed, the hit rhythm on the
boar, fighting duels from a fixed spot near the wall, the pond fight, striking
the gatekeeper from a distance, and the saddle spot. No inputs were copied.

**Verify it:** as for the runs below; movie file
[robin-hood-full.bk2](robin-hood-full.bk2)

# The debug-code runs in 1:51.77 and 0:14.99

**Category: debug code.** These two runs use a hidden title-screen code (A eight
times, then B eight times) that opens the game's password screen. No Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

| Run | Password | Time | Frames | What is played |
|---|---|---|---|---|
| [Last chapter](robin-hood-castlein.bk2) | CASTLEIN | 1:51.77 | 6,717 | the castle battle, the guardian and the Sheriff |
| [Straight to the ending](robin-hood-wedding.bk2) | WEDDING | 0:14.99 | 901 | nothing: only the code and the password |

CASTLEIN is the last password that still has to be played.

## How the CASTLEIN run works

1. **Code and password:** done by frame 929.
2. **The Druid's dagger** comes out of Friar Tuck's bag into Robin's hand.
   Nothing else can hurt the guardian later.
3. **The battle:** 32 guards, at most eight at a time, with a new one every 24
   frames. The run keeps them coming on schedule.
4. **Two skipped talks:** the game checks one map event per frame, six in
   turn. The steps are timed so that Mortianna's two triggers are crossed
   between checks, and she never appears.
5. **The guardian** stays in front of Robin at Robin's own speed. The searches
   found no way past, so he falls to 12 stabs.
6. **The Sheriff:** 31 energy, one point a thrust, and he is safe for 24 frames
   after every hit. The duel takes 1,367 frames.
7. **Frame 6,717, the last input:** Robin's last words are too long for their
   box and wait for a button. The wedding and THE END then play by themselves.

The battle and the duel are the best the searches found, not proven minimums.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** TASVideos has no published run of this game. The only
submission, [#1524 by Cardboard](https://tasvideos.org/1524S) (2007, cancelled),
plays the whole game without codes. None of its inputs are used here. The code
and both passwords were known before: cheat lists have CASTLEIN for the
Sheriff's castle and WEDDING for the end
([Console Database](https://www.consoledatabase.com/cheats/nes/robinhoodpriceofthieves/),
[GameGenie.com](https://gamegenie.com/cheats/nes/RobinHoodPrinceThieves.html)).

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Robin Hood -
Prince of Thieves (USA), SHA-1 6F00BFE52A221BDD75FE80FF08A6EA5159E545BC (as
BizHawk shows it)
