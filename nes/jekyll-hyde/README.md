# Dr. Jekyll and Mr. Hyde – debug code in 0:18.90 (1,136 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own
hidden debug code, entered on the two controllers. No Game Genie, RAM edits
or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a title-screen code: hold B on controller 2 and press Up, B, Right,
Left, Down, Right, Left, A, B, Right, Select, B, Down, Start on controller 1.
It turns on a debug mode in which A on controller 2 skips the current stage
(and on stage 6 goes to the ending). No inputs were played or entered by a
person.

## How the run works

1. **Frame 48: Start** on the first attract screen ("TOHO ... PRESENTS"),
   the earliest it is accepted. It jumps to the title, whose first pass is
   at frame 171 instead of 931.
2. **Frames 171-184: the code.** The title checks controller 2 before
   controller 1, so controller 2's B and controller 1's first press (Up) go
   on the same frame. The code loop takes any new value that differs from
   the last, and the code never repeats a button twice in a row, so the
   other 13 presses go on 13 straight frames with no releases. The 14th,
   Start, turns debug mode on and starts the game.
3. **Frames 185-718:** Jekyll's house scene, fixed delays that read no
   buttons. Stage 1 begins at 719.
4. **Six stage skips:** A on controller 2 at frames 770, 844, 917, 990,
   1,063 and 1,136, each the first frame the stage accepts it. The sixth
   sets the ending flag and is the last input. All six are needed: Hyde's
   world keeps its own stage number, and a Reset would clear debug mode.
5. **The ending plays by itself:** the wedding at the church, the aisle,
   "END", then lightning and Hyde beside a mirrored "END", a still screen
   that stays for good (no credits).

**Timing:** power-on to the last input (frame 1,136, counting from 1).

**Compared to:** [publication 3011](https://tasvideos.org/3011M) by xy2_,
16:51.25, plays the whole game without codes; this run is in a different
category and does not replace it.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM: Dr.
Jekyll and Mr. Hyde (USA), SHA-1 3385AFBDEF21C423B7F1DB3ADA436A184E94DDE1
(as BizHawk shows it) · Movie file:
[jekyll-hyde-debug.bk2](jekyll-hyde-debug.bk2)
