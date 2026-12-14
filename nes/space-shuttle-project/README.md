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

## How the run works

1. **Title code (frames 442-448).** Up, Right, Down, Left, Down, Right, Up,
   one press a frame, starting as soon as the title reads the pad (no button
   skips the Absolute logo). Each correct press counts in `TitleCode_Count`
   ($58).
2. **Start, 15 frames late on purpose (frame 464).**
   - `Title_Started` sets `Cheat_SkipMask` ($0d) to $20, which turns Select
     into a stage skip.
   - It also seeds `Rng` from `FrameCounter`, and that seed picks the
     security desk's starting code, ship and default name.
   - A search (`pw.py`) tried every Start delay from 0 to 159 frames and
     every ship, playing each password entry with its presses at their
     earliest frames. Waiting 15 frames gives the quickest entry.
3. **Security desk = password screen (frames ~465-944).**
   - A on END keeps the default name.
   - The four digits then spin, one step every 32 frames (the 1st and 3rd
     up, the 2nd and 4th down), and A locks each one as it shows the right
     digit. Then the ship spins and A locks it.
   - `Password_Check` accepts the code for mission 6, the last mission. The
     code depends on the name and ship (base 7157 + name-sum bits + ship).
     Here it is 9279 with ship 1 (ENDEAVOR); the last A is at frame 944.
   - Skipping from mission 1 instead would take about 7,200 more frames.
4. **Stage skips (frames 1331-2352).**
   - After the check and the blinking mission number, Select in each stage's
     loop jumps to the next stage (`Cheat_SkipStage`, $c52f, through
     `StageStartTable`).
   - Eleven Selects, each at the earliest frame the game takes it.
   - The last skips the landing, and `Mission_Complete` shows the
     congratulations screen for mission 6. Nothing is flown.

**Timing:** power-on to the last input (frame 2,352). The "Congratulations on
a job well done Commander!" screen is complete from frame 2,420.

**Compared to:** no debug-code run has been published or submitted. The
normal run is [publication 7172M](https://tasvideos.org/7172M), 53:48.72.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Space Shuttle Project (USA), SHA-1 0066DABBFC1E67502B4A28BB46C9F37D7D01C4C2 (as BizHawk shows it) ·
Movie file: [space-shuttle-project-debug.bk2](space-shuttle-project-debug.bk2)
