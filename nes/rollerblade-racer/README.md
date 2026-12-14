# Rollerblade Racer – debug code in 0:10.15 (610 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to an ending, using a secret code the game
itself offers, entered on the controller. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a pause-menu code: pause, hold Select, press B, A, A, A. The pause menu
then offers SKIP WORLD. The run mashes through the title and story texts,
enters the code in the first course, and skips all eight courses. Every text
screen accepts a button at any time, so each course costs about 74 frames. No
inputs were played or entered by a person.

**Which ending:** the game picks its closing text by total score. Skipping
scores 2,000 points, so this run reaches the lowest of the four endings: "That
course was awesome! ... We have to practice more so the next time we can
compete. Let's hit the pavement!" The first-place ending (trophy and credits)
needs 20,000 points; we estimate that at roughly 80,000 frames of jump scoring
with the clock stopped, and have not built it.

**Timing:** power-on to the last input (frame 610). The closing text is
complete by frame 625.

**Compared to:** [publication 4211M](https://tasvideos.org/4211M), a normal
run, 4:14.71 (15,308 frames). No debug-code run has been published or
submitted.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Rollerblade Racer (USA), SHA-1 4D7E8F20A5F0D48B7C80BB206153182AF7A53A8A (as BizHawk shows it) ·
Movie file: [rollerblade-racer-debug.bk2](rollerblade-racer-debug.bk2)
