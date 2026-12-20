# Baby Boomer – debug code in 1:45.34 (6,331 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a level skip the
game itself offers, entered on controller 1. No Game Genie, RAM edits,
resets or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM (Color Dreams, 1989, unlicensed)
with R.O.B., an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and read the
game's code to find the level skip in Color Dreams' engine (the same switch
as in Menace Beach): A+B+Up on controller 1 turns it on, and each B+Select
skips a level. The skip can't pass level 10, so that level is played. Baby
Boomer is normally a Zapper game; the run uses the controller sight the game
offers itself (the d-pad moves the sight and A fires). Level 10 was played
by a program the agents wrote. No inputs were played or entered by a person.

## How the run works

1. **Frame 14: A+B+Up.** Frame 14 is the first whose pad is read. `Pad_B`
   (`00:f70c`) sets `Debug_Enabled` ($05cf) to $ff when pad 1 holds exactly
   A+B+Up and pad 2 nothing. It doesn't check the scene, so it works on the
   title.
2. **Frames 15-84: B+Select, ten times.** `Pad_Select` (`00:f71e`), with
   Debug_Enabled set and pad 1 holding exactly B+Select, writes the next
   level to `Level_Request` ($0500). Each skip waits for the previous load.
   Level 10's title text shows from frame 85, and play starts at frame 328
   with 20 milk.
3. **Level 10 is played (frames 328-6330).**
   - The ending starts only when the baby crawls into column 174; a skip
     from level 10 wraps to level 1. He crawls on his own, 1 pixel every 4
     frames, and the run moves the sight and shoots for him.
   - Milk drops 1 every 64 frames and the baby is lost at 0. The 20 he
     starts with and the level's 7 bottles (+10 each) make 90 units, the
     whole time budget: 5,760 frames of play.
   - The run shoots every dynamite stick, all 7 milk bottles, the bridge
     cells before each pit (3 hits each), the cloud for the pit at column
     112, and the hazards before they reach him.
   - Three valves set where the pipes let him out. Column 55 keeps him out
     of the water at 69. Column 120 drops him out of pipe 122 straight at
     row 16; the default exit costs 44 frames, and with it he ran out of
     milk at column 173. Column 136 sends him up to the girders through the
     pipe at 133; on the ground route the floor stops at column 165 in the
     fountain pool, and no shot can make it solid.
   - The sight is moved only with the d-pad, and A is pressed only when a
     shot from where the sight really is would hit.
4. **The ending.** No input is needed after frame 6,330. He reaches column
   174 at frame 6,393 with 2 milk left, the mother takes him home, and the
   game returns to its title at frame 9,007.

**Timing:** power-on to the last input (frame 6,331, counting from 1).

**Compared to:** nothing has been published or submitted for this game on
TASVideos in any category. The speedrun.com Any% Controller record is 12:21
by mooware (2021), a different category.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Baby Boomer
(U) (mapper 11, PRG+CHR CRC32 bbe40dc4), SHA-1
3603DCDD69A12BE5B8D00CAA0A76CD96C1EE417C (as BizHawk shows it) ·
Movie file: [baby-boomer-debug.bk2](baby-boomer-debug.bk2)
