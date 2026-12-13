# Space Shuttle Project – debug code in 0:39.14 (2,352 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a hidden code the
game itself offers, entered on the controller. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a title-screen code (Up, Right, Down, Left,
Down, Right, Up) after which Select skips the current stage, and to decode
the security-desk passwords. The run enters the code, times Start so the
game's random draw gives a quick-to-enter password screen, enters the
password for mission 6, the last mission, and skips its stages to the ending.
The password saves about 7,200 frames over skipping from mission 1. No
inputs were played or entered by a person.

**Timing:** power-on to the last input (frame 2,352). The "Congratulations on
a job well done Commander!" screen is complete from frame 2,420.

**Compared to:** no debug-code run has been published or submitted. The
normal run is [publication 7172M](https://tasvideos.org/7172M), 53:48.72.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Space Shuttle Project (USA), SHA-1 0066DABBFC1E67502B4A28BB46C9F37D7D01C4C2 (as BizHawk shows it) ·
Movie file: [space-shuttle-project-debug.bk2](space-shuttle-project-debug.bk2)
