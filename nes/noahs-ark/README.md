# Noah's Ark – debug code in 0:49.23 (2,462 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a hidden cheat the
game itself offers, entered on controller 1. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a title-screen cheat, **Up, Left, Left, A,
Down**. With it on, Select on the title picks the starting land and
Select+Start during play skips the stage. So the run starts in the last
land (6, Asia) and skips its three stages. No inputs were played or entered
by a person.

## How the run works

1. **Cheat (frames 312-320).** `TitleScreen` (`0e:dec9`) compares new presses
   with `CheatCodeTable` (`0e:dfec`).
   - Each button must be released first, so the presses go on every other
     frame.
   - 312 is the first frame the title takes the code. `CheatMode` ($03a8)
     becomes 1.
2. **Land select (frames 322-332).** In cheat mode Select steps `StartLand`
   ($7705) from 0 to 6, shown as a digit under the logo. Six presses reach
   Asia, the last land. (StartLand 7 would jump to the ending, but Select
   never sets it.)
3. **Start (frame 334).** Asia's intro and the drop-in follow
   (`Land_Start`, `0e:ce1f`). Neither reads the pad.
4. **Stage skips (frames 2141, 2301, 2461).** Select+Start in the game loop
   calls `NextStage` (`0f:e04f`), the same routine as reaching the exit.
   After the third stage of land 6 it starts the ending: the ark scene, Noah
   counting the secret rooms found (0), and the high-score table.

**Timing:** power-on to the last input, the third Select+Start (frame
2,462, counting from 1), at the PAL rate of 50.007 fps.

**Compared to:** nothing has been published or submitted for this game on
TASVideos in any category.

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set to
PAL (NES > Sync settings > Region: PAL; the movie carries this setting too),
otherwise default settings, power-on start, controller 1 · ROM: Noah's Ark
(E), SHA-1 29BF9A7A12F2E5777FB6D31A6E812E294AEBCEE8 (as BizHawk shows it) ·
Movie file: [noah-s-ark-debug.bk2](noah-s-ark-debug.bk2)

The run was found on FCEUmm in PAL mode, not on R.O.B. In BizHawk, after
4,062 frames the game shows the "YOU FOUND 0 SECRET ROOMS" ending, in land 6
with the cheat on, as on FCEUmm. 7 RAM bytes differ.
