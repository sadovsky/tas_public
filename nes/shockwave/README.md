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

## How the run works

1. **The level code.** The three-letter code is built from the player's
   name (`Code_Seed` packs the 8 letters into a seed, and `Code_Make` steps
   it 50 + 4 × level times). The level is hidden in the low 2 bits of the
   letters.
   - `Code_Check` refuses only levels of 52 or more, so the code for level
     51, one past the last maze, is accepted, and `LevelStart` runs the
     ending.
2. **Why the inputs alternate (e.g. Up, Up+A, Up...).** The entry screen
   (`Text_Entry_Run`, $ba0e) acts whenever the held buttons differ from the
   last frame's.
   - So alternating Up and Up+A steps one letter every frame; A itself does
     nothing there.
   - From the blank letter, Up goes Z, Y, X... and Down goes A, B, C...;
     Right moves the cursor.
3. **The name.** With a blank name the level-51 code is WTG.
   - The run types the name "␣␣AA" (Right, Right, Down, Right, Down: 5
     frames), whose level-51 code is WXW. WXW takes 7 fewer letter steps,
     which saves 3 frames overall.
   - Every one- and two-letter name was checked with a cost model (letter
     steps plus cursor moves). For level 51 the first letter is always W.
4. **The route.**
   - Start on the title (frame 52), the name, Start (frame 140).
   - Down to RESTORE GAME and A: the menu toggles on any direction and
     confirms one frame later.
   - The code W-X-W, then Start (frame 160).
   - The ending text types out and ends with "YOUR FINAL CODE IS WXW".

**Timing:** power-on to the last input (frame 160). The ending text, which
ends "YOUR FINAL CODE IS WXW", finishes typing by frame 640.

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Shockwave (USA) (Unl), SHA-1 64364E791E88DA1558B1E2D9E50C26029B5C6BCD (as BizHawk shows it) ·
Movie file: [shockwave-debug.bk2](shockwave-debug.bk2)
