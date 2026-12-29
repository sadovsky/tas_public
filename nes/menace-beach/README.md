# Menace Beach – debug code in 0:03.13 (188 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a debug feature the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a level-skip switch in Color Dreams' engine:
once a level has started, holding A+B+Up on controller 1 and Up on
controller 2 for one frame turns it on, and B+Select then skips to the next
level. The run starts the game, turns the switch on during level 1's story
screen, and skips 20 times, each as soon as the previous level has loaded,
to the malt-shop ending. No inputs were played or entered by a person.

## How the run works

The engine runs one game tick per 3 frames and turns the pads into button
events (new presses plus auto-repeat).

1. **Start on the title (frame 14)** asks for level 1, the "One day..."
   story text.
2. **The level-skip switch (frame 35).** A B event while pad 1 holds exactly
   A+B+Up (`Joypad_Held` $038d = $c8) and pad 2 holds exactly Up
   (`Joypad2_Held` $038e = $08) makes `Pad_B` ($fbf9) set
   `Debug_LevelSkip` ($3b) to $ff.
   - All of these buttons go down on one frame.
   - It works once level 1 has begun, not on the title. That is why the
     movie uses both controllers.
3. **B+Select, 20 times (frames 36-188).** With the switch on, a Select
   event while pad 1 holds exactly B+Select makes `Pad_Select` ($fc3b)
   write Level + 1 to `Level_Request` ($00).
   - Pad events are ignored while a level loads (`Pad_IgnoreWhileBusy`), so
     each skip waits 5-9 frames for the load.
   - Levels 2-$14 are the stages and the "Meanwhile at Demon Dan's"
     screens; **$15 is the malt-shop ending**.

Each press is at the earliest frame the game takes it, checked in RAM
(`Level_Request`, `Level`, `Debug_LevelSkip`).

**Timing:** power-on to the last input (frame 188). The ending appears at
frame 195.

**Compared to:** TASVideos lists no run of this game. On YouTube,
a [TAS by punching player penguin](https://www.youtube.com/watch?v=Eeo6g94KAcU)
(2018, 7:18) plays the whole game, which is another goal.
[speedrun.com](https://www.speedrun.com/menace_beach) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Menace Beach (USA), the good dump
(PRG+CHR CRC32 22276213), SHA-1 E68F1AD1982E7419162D84564BFDF3D7C7BA2C10 (as
BizHawk shows it). Some copies in circulation have one bad byte at the end
of the ROM and a different checksum ·
Movie file: [menace-beach-debug.bk2](menace-beach-debug.bk2)
