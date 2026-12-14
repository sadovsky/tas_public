# Crystal Mines – debug code in 0:55.54 (3,338 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** The run enters the game's hidden title-screen code,
which turns on a debug level select; on the first level intro, B then wraps
the level from 1 straight to 100, the last level. Without the code the level
intro only allows steps of 5 up to level 81. TASVideos does not accept runs
built on a debug code, so this is listed in our debug-code category. A
code-free run (from level 81 at best) would be a separate, longer category.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand the title-screen level select, how turbo mode changes the game's timing, and how crushers, rolling crystals and the spreading growth behave. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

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

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Crystal Mines (USA), SHA-1 4D068EA8F41675D3D2471211DF1B4709D07C4FE7 (as BizHawk shows it) ·
Movie file: [crystal-mines-any.bk2](crystal-mines-any.bk2)

The run uses the level select from the title-screen code and turbo mode, so the game logic depends on CPU timing: it syncs on QuickNes, not on other NES cores.
