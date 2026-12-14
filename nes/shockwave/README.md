# Shockwave – debug code in 0:02.66 (160 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own level
code entry with a code the game accepts, entered on the controller. No Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
decoded Shockwave's 3-letter level codes, which are built from the player's
name. The code check only rejects levels 52 and up, but the game has 50, so a
code for level 51 goes straight to the ending. The run enters the name "AA"
(after two spaces), whose level-51 code WXW is quicker to dial in than the
blank name's WTG. The letter entry counts any change in the held buttons as a
new press, so alternating Up and Up+A steps a letter every frame. No inputs
were played or entered by a person.

**Timing:** power-on to the last input (frame 160). The ending text, which
ends "YOUR FINAL CODE IS WXW", finishes typing by frame 640.

**Compared to:** nothing has been published or submitted for this game in
any category.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Shockwave (USA) (Unl), SHA-1 64364E791E88DA1558B1E2D9E50C26029B5C6BCD (as BizHawk shows it) ·
Movie file: [shockwave-debug.bk2](shockwave-debug.bk2)
