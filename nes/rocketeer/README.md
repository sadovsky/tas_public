# The Rocketeer – debug code in 0:25.62 (1,540 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug mode or cheat
code the game itself offers, entered on the controller. No Game Genie, RAM
edits or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find its hidden debug mode. On the password screen,
169-963-491 switches debug mode on (the game still treats it as a wrong
password). The run then enters the game's own chapter 6 password,
040-473-312, which keeps debug mode on, and uses the debug "next area" button
(Select+Start) four times; the last skip lands on the ending scene. Starting
at chapter 6 is faster than skipping all 21 areas from chapter 1. Each press
is at the earliest frame the game accepts it. No inputs were played or
entered by a person.

**Timing:** power-on to the last input (frame 1,540). The ending fades in at
frame 1,570.

**Compared to:** no debug-code run has been published or submitted. The
normal any% run is [publication 1942M](https://tasvideos.org/1942M), 13:55.66.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: The Rocketeer (USA), SHA-1 F37D21B60F6275A0AA10161414A50DBB993AA971 (as BizHawk shows it) ·
Movie file: [rocketeer-debug.bk2](rocketeer-debug.bk2)
