# Commando – debug code in 2:13.35 (8,014 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a hidden code the
game itself offers, entered on the controllers. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find a title-screen code on controller 2 (Left,
Right, A, B, A, Down, Up) that lets A+Select step the area number. A new game
resets the area, and only "1P CONT", offered after a game over, keeps it. So
the run starts a game, loses all four lives as fast as possible, steps to the
last area on the GAME OVER title, continues there, and plays the final
fortress (area 16) to the end without taking a hit; the ending follows
straight after. The final area was played by a search program the agents
wrote. No inputs were played or entered by a person.

## How the run works

1. **The pad-2 code on the title (frames 9-23).** Left, Right, A, B, A,
   Down, Up on pad 2, each pressed and released, with nothing held on pad
   1.
   - `CheatCode_Check` counts the steps in $fe, and the last press sets bit
     0 of `Cheat_Flags` ($04c8).
   - Of the six codes in `D_CheatCodes` ($cd9e), this is one of the few a
     real pad can enter: others need all four directions at once.
2. **Why the run dies four times (frames 24-2369).**
   - With the flag set, A+Select on the title runs `Debug_NextArea`, which
     adds 1 to `AreaNumber` ($049d, 0-15).
   - But a new game clears $049c-$04c2, AreaNumber included. Only **1P
     CONT** keeps it, and that line appears only after a game has been
     played (`Title_ContinueOK` $0548).
   - So the run starts a game (Start held on frames 24-25) and loses all
     four lives as fast as a random search over held directions could find:
     deaths on frames 813, 1286, 1815 and 2369.
   - Start is held over two frames because the title reads pad 1 once every
     16 frames. A Start on that frame alone leaves the game hung on the
     title.
3. **Area select (frames 2851-3109).** On the GAME OVER title, A+Select 15
   times, once per 16-frame title pass, steps AreaNumber 0 → 15. Then Select
   twice moves to 1P CONT, and Start begins area 16, the final fortress.
4. **Area 16 is played (frames 3109-8014).**
   - The area has no skip and ends in a fortress fight. The check at
     `06:b03a` passes once `Kills` ($0084, counted only in the fight) is at
     least 15 and no soldier is left alive.
   - A beam search (`beam.py`) played it in 8-frame chunks: 9 directions,
     the rifle fired every other frame, 40 states. It kept one state per
     score and X-position bucket so detours around rocks survive.
   - The score combined scroll progress, 300 per fortress kill, and a
     penalty per enemy still blocking the check. Lines where Joe was hit
     were dropped, so he takes no hit.
   - After area 16, `06:b17e` goes to the ending texts.

**Timing:** power-on to the last input (frame 8,014). The CONGRATULATIONS
text shows at frame 8,624.

**Compared to:** no debug-code run has been published or submitted. The full
game is [publication 6736M](https://tasvideos.org/6736M) by DrD2k9, 20:31.27
(73,998 frames).

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start, controllers 1 and 2 · ROM: Commando (USA), SHA-1 B665B128215F7CF0DCDF91E7BA75FC406885216C (as BizHawk shows it) ·
Movie file: [commando-debug.bk2](commando-debug.bk2)
