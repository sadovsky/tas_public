# Crystal Mines – two runs: no code in 43:06.09, debug code in 0:55.54

Tool-assisted speedruns made by AI agents (Claude) under human direction.

1. [Any%, no code: 43:06.09 (155,421 frames)](#any-no-code-levels-81-to-100-in-430609-155421-frames),
   levels 81 to 100 in order
2. [Debug code: 0:55.54 (3,338 frames)](#debug-code-in-05554-3338-frames),
   straight to level 100

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand the level select, how crushers, rolling
crystals and the spreading growth behave, when the exit opens, and (for the
debug run) how turbo mode changes the timing. They then wrote their own search
programs to find the inputs. No inputs were played or entered by a person.

# Any%, no code: levels 81 to 100 in 43:06.09 (155,421 frames)

**Category: any%, no code.** On the first level intro of a game, A adds 5 to
the starting level, up to 81. Every player has this without a code. The run
starts there and plays the last 20 levels in order to the ending, with no
title code, no turbo, no deaths and no Game Genie.

This is the second version, 12,099 frames (3:21) shorter than our first
(46:27.41, 167,520 frames). Level 83 in particular still has no better route than
the first version's.

## How the run works

1. **Start (frames 26-109).** Start, Start, then A 16 times on the first intro
   (`LevelIntro`, $bb87): level 1 to 81. The debug flag ($df) is never set, so
   the level can't go past 81 and turbo stays off.
2. **Upgrades.** The number of shots ($46) and their range ($45) last until a
   death, which is one reason the run never dies. It has 5 shots from level 85
   and the full range of 32 from level 96. It leaves the range items of levels
   81, 91 and 93 alone: from level 85 on, the first version's lines took the same
   time at either range.
3. **Making crystals.** Levels 83, 88, 92, 97 and 99 hold fewer crystals than
   they ask for. Green growth (tile $34) turns into tile $2b when shot, and
   into a crystal when that is blasted. The run leaves enough growth alive to
   spread, then harvests it.
4. **The exit.** `AddCrystal` ($df0b) draws the door when the crystal count is
   reached and the exit cell is empty. If something is in that cell, the door
   shows once the cell is cleared. On level 97 the cell also hides a trap that
   freezes the robot for 240 frames.
5. **Exit first.** On levels 88 and 97 the run blasts the exit cell free while it
   still collects, not after the last crystal.
6. **Several hits, one fuse.** Each bomb counts as a hit of its own, and bombs
   side by side go off one frame apart. A tile that needs two or three blasts is
   gone after one fuse (240 frames). This opens the exit of level 96.
7. **Cut waits.** A program looked for moments where the robot is at the same spot
   twice, dropped the inputs between, and kept the cut if the level could still be
   finished without a death.
8. **Level 98** has no creatures and no bombs, and all 52 crystals are needed.
   It was solved in a model of the falling rules (156 actions), then played
   with the map checked after every action.
9. **Level 100** needs 215 crystals: first those lying loose, then new ones
   made from the growth. Entering its exit is the last input. The tally and
   "CONGRATULATIONS! YOU DID IT!" follow by themselves.

| Level | Crystals | Control at | Exit at | Level frames | First version | TIME left |
|---|---|---|---|---|---|---|
| 81 | 12/12 | 271 | 2,034 | 1,764 | 1,864 | 86 |
| 82 | 26/25 | 2,494 | 5,109 | 2,616 | 2,764 | 182 |
| 83 | 40/40 | 5,665 | 20,105 | 14,441 | 14,442 | 75 |
| 84 | 65/65 | 20,554 | 25,531 | 4,978 | 5,181 | 168 |
| 85 | 19/19 | 26,103 | 30,832 | 4,730 | 4,759 | 66 |
| 86 | 24/24 | 31,290 | 33,829 | 2,540 | 2,678 | 108 |
| 87 | 33/33 | 34,401 | 39,669 | 5,269 | 5,740 | 88 |
| 88 | 25/25 | 40,137 | 50,853 | 10,717 | 14,633 | 111 |
| 89 | 38/38 | 51,398 | 61,188 | 9,791 | 9,794 | 137 |
| 90 | 23/23 | 61,759 | 69,749 | 7,991 | 7,995 | 17 |
| 91 | 28/28 | 70,170 | 74,620 | 4,451 | 4,451 | 46 |
| 92 | 70/70 | 75,076 | 90,297 | 15,222 | 15,336 | 31 |
| 93 | 2/2 | 90,864 | 97,198 | 6,335 | 6,547 | 35 |
| 94 | 36/36 | 97,607 | 111,601 | 13,995 | 14,045 | 47 |
| 95 | 7/7 | 112,118 | 113,588 | 1,471 | 1,582 | 6 |
| 96 | 45/45 | 113,968 | 126,778 | 12,811 | 14,994 | 162 |
| 97 | 25/25 | 127,560 | 133,159 | 5,600 | 8,702 | 57 |
| 98 | 52/52 | 133,644 | 141,902 | 8,259 | 9,597 | 203 |
| 99 | 33/31 | 142,479 | 150,196 | 7,718 | 7,890 | 111 |
| 100 | 215/215 | 150,711 | 155,420 | 4,710 | 4,759 | 187 |

Crystals are collected/needed, the two frame columns "at" count from power-on (starting at 0), the next two give each level's
length here and in the first version, and TIME is the game's own clock when the exit is entered.

**Timing:** power-on to the last input (entering the exit on level 100). The
ending picture stands still about 800 frames later.

**Compared to:** none published (TASVideos has no submission for this game).

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start · ROM: Crystal Mines (USA), SHA-1 4D068EA8F41675D3D2471211DF1B4709D07C4FE7 (as BizHawk shows it) ·
Movie file: [crystal-mines-nocode.bk2](crystal-mines-nocode.bk2)

# Debug code in 0:55.54 (3,338 frames)

**Category: debug code.** The run enters the game's hidden title-screen code,
which turns on a debug level select; on the first level intro, B then wraps
the level from 1 straight to 100, the last level. Without the code the level
intro only allows steps of 5 up to level 81; that is the run above. TASVideos
does not accept runs built on a debug code, so this is listed in our
debug-code category.

## How the run works

1. **Title code (frames 10-23).** On the title, each Select press does
   `Code_Hash = 2*Code_Hash + (buttons held & $cf)` (`Title`, $b3a3, hash at
   $dd). When the hash reaches $668, `DebugFlag` ($df) is set to $a5.
   - The run presses Select with A+B+Up+Left held ($ca), then with Down+Left
     ($19a), then twice with nothing else ($334, $668).
   - The code in the listing needs Up+Down held together, which BizHawk and
     libretro drop by default. These buttons give the same hash without it.
2. **Start, Start (frame 32).** The instructions screen, then `NewGame`
   sets level 1.
3. **Level select on the intro (frames 38-588).** With DebugFlag set,
   `LevelIntro` ($bb87) takes A/B as level +1/-1, and each press reloads the
   level.
   - B at level 1 wraps to 100.
   - A at 100 wraps to 1 and sets `NoWait` ($ff) = $a9.
   - NoWait makes `PlayLoop` skip its wait for the next frame, so the game
     logic runs as often as the CPU allows: about 1.5 logic steps a frame on
     level 100. That is turbo.
   - The run pays for it with 99 more A presses (level 1 up to 100, one every
     ~5.5 frames). That costs ~550 frames and saves well over 1,000 on level
     100.
   - Because turbo depends on exact CPU timing, the movie syncs only on
     QuickNes.
4. **Level 100 harvest (control at frame 748).** 215 of the 237 crystals are
   needed.
   - Taking a crystal from below in any even column lets the column settle,
     and its crusher (tile $1f) then eats the crystals below it, about one
     every 40 frames. Hand-made column orders all lost more than the 22
     spare.
   - So a beam search (`bot.py`) just takes crystals as fast as it can and
     lets the crushers have the rest: 180 by frame 1798.
   - It uses the touch rule (`TouchCell` $df33): the robot touches a cell 5
     px into a move, so at a half-cell offset it sweeps two rows at once.
5. **Farming the missing crystals (frames ~2200-3229).** The rest come from
   the green growth (tile $34), which spreads through the open mine.
   - A shot turns $34 into $2b, and a bomb blast turns $2b into a crystal.
   - Bombs come from boxes in row 1, among the creatures. The first pickup is
     at frame 2243.
   - A second beam (`farm.py`) picks bomb spots next to $2b cells, steps clear
     of the fuse (Fuse $0600), checks that every kept line can still escape
     the creatures, and collects what the blasts make.
   - A death would rebuild the level with 0 crystals, so no line may die.
6. **The exit cell (frames 2735-2908).** `AddCrystal` ($df0f) writes the
   exit tile only if the exit cell (column 1, row 3) is empty when the last
   crystal is taken.
   - On level 100 that cell is growth with an item under it.
   - So the run shoots and blasts it, and takes the item (frame 2908) while
     other fuses are burning, before the 215th crystal.
7. **215th crystal (frame 3229) and the exit (frame 3338).** The exit
   blinks at the top left. Entering it is the last input. The tally (time,
   bombs, lives into points) and "CONGRATULATIONS! YOU DID IT!" follow with
   no input.

**Timing:** power-on to the last input (entering the exit on level 100). The movie file runs on to the Ending screen (4,151 frames) with no further input.

**Compared to:** none published (TASVideos has no submission for this game).

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start · ROM: Crystal Mines (USA), SHA-1 4D068EA8F41675D3D2471211DF1B4709D07C4FE7 (as BizHawk shows it) ·
Movie file: [crystal-mines-any.bk2](crystal-mines-any.bk2)

The run uses the level select from the title-screen code and turbo mode, so the game logic depends on CPU timing: it syncs on QuickNes, not on other NES cores.
