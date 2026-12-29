# Ultimate League Soccer – debug code in 0:00.33 (20 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a code the game
itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a hidden title-screen code: after Start, press Select, B, Up, A, Down,
B, Left, A, Right on controller 1. It jumps straight to the champion
picture, normally shown after seven straight cup wins, then the podium. No
match is played. No inputs were played or entered by a person.

## How the run works

1. **Start at frame 11**, the game's first NMI: the reset code turns NMI on
   only after clearing RAM and both screens, and that first NMI sets up the
   title and reads the pad in the same frame. The screen is still black.
2. **The nine code buttons at frames 12-20, one per frame.** Outside the
   title the game reads the pads only on odd frames, but the title adds 1 to
   the frame counter ($23) itself, so there every frame is read. A new press
   is "held and not held last frame" per button, and the code never repeats
   a button twice in a row, so no release is needed between presses. Each
   right press advances Code_Index ($05fb); a wrong one resets it.
3. **No more input.** At frame 22 the game switches to mode $11, which sets
   a "code used" flag and shows the champion picture from frame 23 (the
   normal route needs 7 cup wins, counted at $05f2). Then comes the podium
   with three French flags (frame 2,266), and the title again at 4,645.

Start and the first code button can't share a frame: the code is checked
only after Start has been seen. A search put every press at the earliest
frame the game accepts it, checked in RAM, so 20 frames is the minimum for
this route.

**Timing:** power-on to the last input (frame 20). The champion picture is
up from frame 23.

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/Ultimate_League_Soccer) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controller 1 · ROM: Ultimate League Soccer (USA) (Unl), SHA-1 05E1C8E4ED3CD6AF304744A8DFC6F96FF200FF39 (as BizHawk shows it) ·
Movie file: [ultimate-league-soccer-debug.bk2](ultimate-league-soccer-debug.bk2)
