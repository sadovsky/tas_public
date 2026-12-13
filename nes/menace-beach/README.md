# Menace Beach – debug code in 0:03.13 (188 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug feature the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a level-skip switch in Color Dreams' engine:
once a level has started, holding A+B+Up on controller 1 and Up on
controller 2 for one frame turns it on, and B+Select then skips to the next
level. The run starts the game, turns the switch on during level 1's story
screen, and skips 20 times, each as soon as the previous level has loaded,
to the malt-shop ending. No inputs were played or entered by a person.

**Timing:** power-on to the last input (frame 188). The ending appears at
frame 195.

**Compared to:** no run of this game, in any category, has been published
or submitted.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Menace Beach (USA), the good dump
(PRG+CHR CRC32 22276213), SHA-1 E68F1AD1982E7419162D84564BFDF3D7C7BA2C10 (as
BizHawk shows it). Some copies in circulation have one bad byte at the end
of the ROM and a different checksum ·
Movie file: [menace-beach-debug.bk2](menace-beach-debug.bk2)
