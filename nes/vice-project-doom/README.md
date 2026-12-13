# Vice: Project Doom – debug code in 0:00.32 (19 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug feature the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find its scene select. The reset routine reads the
controllers: holding A on controller 1 as the game starts sets a debug flag,
and B on controller 2 then opens the scene select. Down steps the scene
number to the cutscene after the final fight, and A plays it; the staff
credits follow. Each press is at the earliest frame the game accepts it.
No inputs were played or entered by a person.

**Timing:** power-on to the last input (frame 19). The final cutscene's
picture shows at frame 47.

**Compared to:** no debug-code run has been published or submitted. The
normal any% run is [publication 5145M](https://tasvideos.org/5145M), 11:49.50.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Vice - Project Doom (USA), SHA-1 3E8F1E05F3B0BD08FC1D62FF0EFE81D533B9AF8C (as BizHawk shows it) ·
Movie file: [vice-project-doom-debug.bk2](vice-project-doom-debug.bk2)
