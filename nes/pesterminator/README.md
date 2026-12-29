# Pesterminator: The Western Exterminator – debug code in 0:01.38 (83 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own
hidden debug code, entered on the two controllers. No Game Genie, RAM edits
or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a debug code shared with other Color Dreams games: hold A+B+Up on
controller 1 and Up on controller 2, then B. After it, B+Select skips to the
next scene. No inputs were played or entered by a person.

## How the run works

1. **Frame 8: Start,** the title's first frame that reads the pads.
2. **Frame 16: the code,** all at once on the story screen (the game only
   blocks it on the title). No story-skip press is needed.
3. **Frames 17-83: ten skips,** story, then levels 1 to 9. A skip needs a
   *new* Select press while controller 1 holds exactly B+Select, and
   controller 2's Select calls the same handler, so the run alternates the
   two controllers' Select buttons, with a released frame before every
   second skip. Each skip lands on the first frame the game reads the pads
   after the scene loads (it ignores them for 5-8 frames while loading).
   Each skip moves exactly one scene, so ten are needed; the tenth shows the
   FINAL SCORE picture, the game's ending, which stays until Start.

**Timing:** power-on to the last input (frame 83, counting from 1).

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/pesterminator_the_western_exterminator) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM:
Pesterminator - The Western Exterminator (USA) (Unl), SHA-1
E2798F1B0F34FB4177B032AD37C6117632A2B8F7 (as BizHawk shows it) ·
Movie file: [pesterminator-debug.bk2](pesterminator-debug.bk2)
