# Ghoul School – debug code in 0:03.51 (211 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug menu or cheat
code the game itself offers, entered on the controller. No Game Genie, RAM
edits or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find its hidden SECRET menu: on the logo screen the
game compares each new button press with B, Up, B, B, Left, Select. The menu's
BOARD setting then steps through rooms; eight Ups reach VICTORY, and Start
plays the ending. Each press is at the earliest frame the game accepts it.
No inputs were played or entered by a person.

## How the run works

1. **LEGAL screen (frames 0-186).** It runs exactly 180 frames
   (`Legal_Init` sets a deadline and never checks for a skip), so nothing
   can be done until the logo.
2. **The SECRET code on the logo (frames 187-193).** `Logo_Main` compares
   each new press (`Joypad_Pressed` $045a) with `DebugCode` ($e4b9: B, Up,
   B, B, Left, Select) and counts matches in `Scene_Counter` ($06e3).
   - A frame with no new press is ignored, and a wrong press resets the
     count.
   - The two Bs in a row need one released frame between them, so six
     buttons take seven frames.
3. **The SECRET menu (frames 196-210).** `Secret_Init` starts BOARD
   (`Debug_Board` $06e9) at the previous room, $c8 (the logo).
   - Each new Up press adds 1, and BOARD stops at $d0, VICTORY. Eight Ups,
     every other frame because each must be a new press, go $c8 → $d0.
   - Down would go the long way round ($c7, wrapping to $80...).
   - Up and Start can't share a frame: Up is checked first and returns.
4. **Start (frame 211)** writes BOARD to `Room_Next` ($0460) and ends the
   menu. VICTORY ($d0), the room the final exit leads to, plays the ending.

Every press is at the earliest frame the game takes it, checked in RAM, so
the route can't be shorter.

**Timing:** power-on to the last input (Start, frame 211). The ending picture
shows at frame 222.

**Compared to:** [TASVideos submission 3533S](https://tasvideos.org/3533S)
(rejected), 213 frames, with the same inputs. The 2-frame difference comes
from the emulator core (QuickNes leaves the fixed-length LEGAL screen 2 frames
sooner after power-on), not from a better route: on FCEUmm the same route is
213 frames. The normal any% run is [publication 1587M](https://tasvideos.org/1587M), 4:02.73.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Ghoul School (USA), SHA-1 473114F0027E20775115530F928C80EF563CA1F8 (as BizHawk shows it) ·
Movie file: [ghoul-school-debug.bk2](ghoul-school-debug.bk2)
