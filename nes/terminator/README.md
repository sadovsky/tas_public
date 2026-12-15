# The Terminator – debug code in 0:55.16 (3,315 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own
hidden code on controller 2 and the level skip it turns on. No Game Genie,
RAM edits or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the code check (B, B, Up, Left, A on controller 2 during play) and the
level skip (Start on controller 1). Programs they wrote searched for the
level 16 inputs, starting from part of AKheon's published run (see Credit).
No inputs were played or entered by a person.

## How the run works

1. **Title:** frame 818 is the first that takes a button. A stays held, which
   also ends the story card's wait.
2. **Frames 974-979: the code** on controller 2, with one released frame
   between the two Bs.
3. **Frames 980-2,440: Start held.** The skip loads the next level on every
   frame of play with Start down, so this passes levels 0-15.
4. **Level 16 has to be won,** because skipping it goes back to level 0. The
   ending is a hydraulic press: once per cycle it checks what is under it,
   and the game is won if the endoskeleton is there and Reese is not.
5. **Getting there:** Reese walks left at top speed. One-frame turns to the
   right remove the endoskeleton while it is far ahead, and the game drops a
   new one a screen further on, so it never blocks him.
6. **Frame 3,315, the last input:** a shot in mid-air as Reese jumps down
   beside the press. The endoskeleton follows, leaps over him onto the
   press, and is crushed with no further input. The Congratulations picture
   follows, then the game resets to its title.

The level 16 route is the best the searches found, not a proven minimum.

**Timing:** power-on to the last input (frame 3,315, counting from 1).

**Credit and comparison:** [publication 1725](https://tasvideos.org/1725M)
by AKheon plays the whole game in 6:18.39 (22,741 frames); this run is in a
different category and does not replace it. The first 187 frames of level 16
are AKheon's inputs (also in the movie's Author field), and the respawn trick
and the way down to the press come from that run too.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM: The
Terminator (USA), SHA-1 5B4C78A47CE7D494B7CDD2E952009C20F9C5B131 (as BizHawk
shows it) · Movie file: [terminator-debug.bk2](terminator-debug.bk2)
