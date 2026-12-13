# Crystal Mines – any% in 1:00.07 (3,610 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand the title-screen level select, how turbo mode changes the game's timing, and how crushers, rolling crystals and the spreading growth behave. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

**Timing:** power-on to the last input (entering the exit on level 100). The movie file runs on to the Ending screen (4,411 frames) with no further input.

**Compared to:** none published (TASVideos has no submission for this game).

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Crystal Mines (USA), SHA-1 4D068EA8F41675D3D2471211DF1B4709D07C4FE7 (as BizHawk shows it) ·
Movie file: [crystal-mines-any.bk2](crystal-mines-any.bk2)

The run uses the level select from the title-screen code and turbo mode, so the game logic depends on CPU timing: it syncs on QuickNes, not on other NES cores.
