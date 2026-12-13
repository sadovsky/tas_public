# Ghoul School – debug code in 0:03.51 (211 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug menu or cheat
code the game itself offers, entered on the controller. No Game Genie, RAM
edits or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find its hidden SECRET menu: on the logo screen the
game compares each new button press with B, Up, B, B, Left, Select. The menu's
BOARD setting then steps through rooms; eight Ups reach VICTORY, and Start
plays the ending. Each press is at the earliest frame the game accepts it.
No inputs were played or entered by a person.

**Timing:** power-on to the last input (Start, frame 211). The ending picture
shows at frame 222.

**Compared to:** [TASVideos submission 3533S](https://tasvideos.org/3533S)
(rejected), 213 frames, with the same inputs. The 2-frame difference comes
from the emulator core (QuickNes leaves the fixed-length LEGAL screen 2 frames
sooner after power-on), not from a better route: on FCEUmm the same route is
213 frames. The normal any% run is [publication 1587M](https://tasvideos.org/1587M), 4:02.73.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Ghoul School (USA), SHA-1 473114F0027E20775115530F928C80EF563CA1F8 (as BizHawk shows it) ·
Movie file: [ghoul-school-debug.bk2](ghoul-school-debug.bk2)
