# Zombie Nation – any% (no resets, no debug menu) in 17:32.63 (63,262 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand energy, boss hit points and how the bosses' parts take damage. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

**Timing:** power-on to the last input; the ending follows.

**Compared to:** none published (TASVideos has no submission for any version).

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Zombie Nation (USA), SHA-1 F060DEE9D67471D3BFB78CBA3C5BAEE881085244 (as BizHawk shows it) ·
Movie file: [zombie-nation.bk2](zombie-nation.bk2)

## Debug code category: 0:09.52 (572 frames)

**Category: debug code.** Power-on to the ending, using a hidden feature the
game itself offers, entered on the controller and the console's Reset
button. No Game Genie, RAM edits or emulator tricks. TASVideos does not
accept this category for publication.

The game counts warm resets (only once its boot marker is in RAM, and only
if they are at least 4 frames apart). After 25 resets, holding A skips the
intro, the title code Up, Up, Down, Down, Left, Right, Left, Right unlocks
SPECIAL ROUND SELECT, and Up+Start on one frame wraps the cursor to ENDING
and picks it. The White House ending picture shows at frame 643.

**Timing:** power-on to the last input (frame 572).

**Compared to:** nothing published or submitted.

**Verify it:** as above (BizHawk 2.11.1, checked; QuickNes; same ROM). The
movie presses Reset 25 times · Movie file: [zombie-nation-debug.bk2](zombie-nation-debug.bk2)
