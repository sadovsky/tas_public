# Raid 2020 – debug code in 0:01.71 (103 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug feature the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find the level skip in Color Dreams' engine (the same
switch as in Menace Beach): during the story text, A+B+Up on controller 1
with Up on controller 2 turns it on, and each B+Select moves to the next
scene. The game numbers its text screens alongside its levels, so seven
skips from the story land on the last text screen, the ending
("CONGRATULATIONS SHADOW!"), without playing a level. No inputs were played
or entered by a person.

**Timing:** power-on to the last input (frame 103). The ending text is on
screen in full from frame 114.

**Compared to:** no run of this game, in any category, has been published or
submitted.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Raid 2020 (USA), SHA-1 38E3580D7750263495E0639C703C974D5F3B0074 (as BizHawk shows it) ·
Movie file: [raid-2020-debug.bk2](raid-2020-debug.bk2)
