# Commando – debug code in 2:13.35 (8,014 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a hidden code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a title-screen code on controller 2 (Left,
Right, A, B, A, Down, Up) that lets A+Select step the area number. A new game
resets the area, and only "1P CONT", offered after a game over, keeps it. So
the run starts a game, loses all four lives as fast as possible, steps to the
last area on the GAME OVER title, continues there, and plays the final
fortress (area 16) to the end without taking a hit; the ending follows
straight after. The final area was played by a search program the agents
wrote. No inputs were played or entered by a person.

**Timing:** power-on to the last input (frame 8,014). The CONGRATULATIONS
text shows at frame 8,624.

**Compared to:** no debug-code run has been published or submitted. The full
game is [publication 6736M](https://tasvideos.org/6736M) by DrD2k9, 20:31.27
(73,998 frames).

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Commando (USA), SHA-1 B665B128215F7CF0DCDF91E7BA75FC406885216C (as BizHawk shows it) ·
Movie file: [commando-debug.bk2](commando-debug.bk2)
