# The Jungle Book – debug code in 0:18.95 (1,139 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own
hidden cheat menu, entered on the controller, plus the console's Reset
button. No Game Genie, RAM edits or emulator tricks. TASVideos does not
accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a cheat menu ("JUNGLE BOOK CHEAT STATUS") opened by playing sounds 40,
30, 20, 19, 18, 17, 16 and 15 in the options sound test, pressing A at each.
It has a level select. No inputs were played or entered by a person.

## How the run works

- **Any level numbered 9 or higher ends the game.** After a clear, the game
  sets the next level to the current one plus 1, or to 0 if that is 10 or
  more, and a next level of 0 plays the ending.
- **Level 12 clears at once.** It's the arena used between levels: a gem
  quota of 0 and no target, so it completes about 19 frames into play.
- **The catch is energy.** Starting level 12 doesn't refill Mowgli's energy,
  so straight after power-on he enters it with none and dies on his first
  frame, every life.
- **Reset fixes that.** The game writes "EUROCOM" into RAM and, finding it
  after a Reset, keeps the block holding energy, the level number and the
  cheat unlock. So the run starts level 1 (frame 224, A+Start, A skipping
  the story cards) and presses Reset at frame 290, one frame after energy
  is filled.
- **Then the code.** Start and Select (frames 476 and 514) reach the
  options; on frames 1046-1099 the sound test is dialled through the eight
  numbers (Up+Left wraps from 00 to 41 in one frame; repeated Lefts need a
  released frame between them). Six Lefts in the menu take the level from
  0 to 12, and Start at frame 1139 is the last input. Mowgli reaches the
  man-village, FINAL SCORE is shown, the story and credits run, and the game
  returns to its title.
- Playing level 1 before the code saves 45 frames over the other order, and
  every input fails if moved one frame earlier.

**Timing:** power-on to the last input (frame 1,139, counting from 1).

**Compared to:** [publication 5292](https://tasvideos.org/5292M) by
DreamYao, 16:31.85, plays the whole game without codes; this run is in a
different category and does not replace it.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 and the Reset button
· ROM: The Jungle Book (USA), SHA-1
DE69B5C20BF3A72179845312C30B4D15716E0F87 (as BizHawk shows it) ·
Movie file: [jungle-book-debug.bk2](jungle-book-debug.bk2)
