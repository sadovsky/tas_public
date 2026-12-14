# Robodemons – debug code in 0:00.90 (54 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found that Robodemons keeps the same debug code as Raid 2020: hold A+B+Up on
controller 1 and Up on controller 2, then press B; after that B+Select skips
ahead. The run enters the code during the opening story text, before any
level loads, and steps through the story scenes with eight skips straight
to the text that follows the final boss: "And thus the demon Kull was
destroyed and his condemned souls were freed from Hell." No level is
played. No inputs were played or entered by a person.

**Timing:** power-on to the last input (frame 54). The ending text is on
screen in full from frame 59.

**Compared to:** nothing has been published or submitted for this game in
any category.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Robodemons (USA) (Unl), SHA-1 1BEBBDA9F3F6019C5A32028F684E97E3BCEE09AD (as BizHawk shows it) ·
Movie file: [robodemons-debug.bk2](robodemons-debug.bk2)
