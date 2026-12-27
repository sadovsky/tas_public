# Mr. Gimmick - sub-frame game end glitch, good ending in 0:00.64 (32 frames, PAL)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Game end glitch, good ending | 0:00.64 | 32 (2,169 input entries) | [mr-gimmick-game-end-glitch.bk2](mr-gimmick-game-end-glitch.bk2) |

**Category: game end glitch, sub-frame input.** Power-on to the good ending
without playing a stage. The game is unmodified: no Game Genie, no memory
edits. **The movie changes the buttons many times within a frame,** at every
reading of the controllers. No person and no normal controller can do that. Two
controllers. No opposite directions and no Reset.

**Why not ACE:** the controller supplies one byte of the address the processor
goes to. The code that runs there is the game's own.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **A read without end.** The game reads both controllers until two readings
   agree. There is no limit on the tries. The movie gives a different answer at
   every reading, about 78 times a frame.
2. **The stack fills up.** The routine runs inside the frame interrupt, so the
   next interrupt starts inside the old one. Each leaves about 11 bytes on the
   stack. In frame 30 the stack is full and the newest bytes lie over the
   oldest.
3. **Three buttons.** The oldest entry is the way back to the main program. It
   now ends in `F3 E0`: the F3 comes from an address the game left there, the
   E0 is A+B+Select on controller 2.
4. **The ending.** The input settles, the calls return one by one, and the last
   one goes to $E0F3. That is just before the game's own code for the good
   ending, which plays on to the staff roll.

**Timing:** power-on to the last input, 32 frames at the PAL rate (50.007 fps).
BizHawk counts input entries, 2,169, in place of frames for this core.

**Compared to:** we have not found a run like this of the game. It is a
different category from runs that play the stages.

**Verify it:** BizHawk 2.11.1, its own movie player, SubNESHawk core (the movie
header selects it), power-on start, a controller in both ports · ROM: Mr.
Gimmick (Europe), SHA-1 985972817C937B24DF9A06F354B5C3C0B51B15D2 without the
16-byte header, 7371801FD9DD3888CFEA99FAA0920AA9863998DF with it. The same
buttons for each reading also reach the ending in Mesen 2. Without the three
buttons, or with one reading made equal to the one before, there is no ending.
Not tested on a console.

**Credits:** the technique, keeping a game asking for input until its stack
overflows, is from TaoTao's NES SWAT "game end glitch", [submission
8807](https://tasvideos.org/8807S).

**Video:** [Mr. Gimmick (NES): Good Ending in 0.64 Seconds, Sub-Frame Game End
Glitch](https://youtu.be/yELBFoZ2-gs)
