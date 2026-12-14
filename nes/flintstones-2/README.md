# The Flintstones: The Surprise at Dinosaur Peak! – debug code in 0:06.29 (378 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own
hidden debug mode, entered on the controllers (controller 2 included). No
Game Genie, RAM edits or emulator tricks. TASVideos does not accept this
category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a title-screen code that opens a DEBUG MODE screen: play NORMAL or
NOHIT, and start at any of 78 points in the game. In NOHIT, Up on
controller 2 clears the current area. No inputs were played or entered by a
person.

## How the run works

1. **Frame 125: Start** skips the copyright screen and its 90-frame wait.
2. **Frames 230-246: the code** A, B, Right, A, Down x4, B, Left x2, B, A on
   the title. Each press must be the only new button on its frame, so the
   repeated Downs and Lefts need a released frame between them. The final A
   and Start share a frame: the press is recorded before Start is checked.
3. **Frames 290-319: the DEBUG MODE menu.** Down picks NOHIT; A+Right both
   confirms it and takes the first step of the start-point counter;
   alternating Down and Right then steps it once a frame up to $1c; Start.
4. **Frame 377: Up on controller 2,** the first frame the area accepts it.
   Start point $1c is in map node 13, and the ending plays only when node 13
   is cleared. Fred and Barney's ending scene starts at frame 456 and the
   staff credits run until the game returns to the title at frame 7,838.

**Timing:** power-on to the last input (frame 378, counting from 1).

**Compared to:** [publication 5872](https://tasvideos.org/5872M) by Exonym,
14:06.74 (50,888 frames), plays the whole game without codes; this run is in
a different category and does not replace it.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM: The
Flintstones - The Surprise at Dinosaur Peak! (USA), SHA-1
5A6AE3E6897414758A8791783F3A482E5A2DD0FB (as BizHawk shows it) ·
Movie file: [flintstones-2-debug.bk2](flintstones-2-debug.bk2)
