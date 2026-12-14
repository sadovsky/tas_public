# Metal Fighter – debug code in 0:11.38 (684 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using hidden title-screen
inputs the game itself offers, entered on the controller. No Game Genie, RAM
edits or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read two hidden title-screen inputs from the code. Pressing Select N times
picks stage N+1. Pressing Start and Select on the same frame then runs both
handlers in one frame: Start clears the title mode, so the Select handler
jumps to the chosen stage's boss instead of stepping the stage. The run picks
stage 7 and goes straight to its boss, skipping two minutes of scrolling. A
search program the agents wrote then found the fastest line of shots and
dodges to take the boss's 128 HP without losing a life. The ending plays on
its own, ending with the credits "PROGRAMMER : YEH / DIRECTOR : JEAN /
PATTERN BY : BON". No inputs were played or entered by a person.

**Timing:** power-on to the last input (frame 684), the shot that destroys the
boss. The credits are on screen by frame 2,684.

**Compared to:** nothing has been published or submitted for this game in
any category.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Metal Fighter (USA) (Unl), SHA-1 DD0CAE6814531736FABDA996ABC7339F70F21EC3 (as BizHawk shows it) ·
Movie file: [metal-fighter-debug.bk2](metal-fighter-debug.bk2)
