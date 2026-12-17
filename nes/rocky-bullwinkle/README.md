# The Adventures of Rocky and Bullwinkle and Friends – debug code in 0:28.49

Tool-assisted speedrun, made by AI agents (Claude) under human direction.

| Run | Category | Time | Frames |
|---|---|---|---|
| [Stage skip](rocky-bullwinkle-debug.bk2) | debug code | 0:28.49 | 1,712 |

**Category: debug code.** Power-on to "You win!" with a hidden code on
controller 2 and the stage skip it turns on. Controllers 1 and 2 only. No Reset,
Game Genie, RAM edits or opposite directions. TASVideos does not accept runs
built on a debug code, so this is listed in our debug-code category.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), found
the code in it, and read how stages, speed and the ending work. Programs they
wrote then searched for the inputs. No inputs were played or entered by a
person.

## How the run works

| Frame | What |
|---|---|
| 1-477 | licence screens, title, credits |
| 560-574 | the code |
| 576-1,305 | B on controller 2, ten times: stages 2 to 11 |
| 1,388 | Bullwinkle throws a bomb; 1,392 swap to Rocky |
| 1,463 | blast; jump one frame later |
| 1,703 | Start released on controller 2 |
| 1,712 | last input: Rocky is in flight |
| 1,862 | finish line |

1. **Opening.** The title screens take a button from either controller, but only
   wait for controller 1 to let go. With B held on controller 2, every screen
   ends at once.
2. **The code.** Standing still, press B, A, A, Start, A, B, B, A on controller
   2. That sets `DebugMode` ($078f), and B on controller 2 then loads the next
   stage. The counter only goes up, so all ten loads are needed, at 81 frames
   each.
3. **Blast speed.** A bomb blast pushes the player for one frame. A jump right
   after it makes that the new running speed: 2.52 pixels a frame. Running
   Bullwinkle does 2.25 and Rocky 1.5.
4. **An empty stage.** In debug mode, holding Start on controller 2 stalls the
   game's main loop until it is let go. Movement runs in the video interrupt and
   goes on, but enemies and triggers don't. Rocky crosses two and a half empty
   screens at full speed.
5. **Frame 1,712, the last input.** The game has no final boss: the ending is a
   line near the right end of stage 11. Rocky takes off and glides the last 230
   pixels alone.

The last stage was found by a beam search. It isn't a proof that nothing is
faster.

**Timing:** power-on to the last input (counting from 1). "You win!" is on screen
from frame 1,894 to 2,533.

**Compared to:** none that we know of with this code. The published run without
it is [publication 2756](https://tasvideos.org/2756M) by TASeditor, 14,073 frames
(3:54.16).

**Credit:** keeping blast speed with a jump is described on TASVideos' resource
page for the game, by MESHUGGAH, and used by TASeditor in stage 1. No inputs of
either are in this run.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, a gamepad in both ports · ROM: Adventures of Rocky and Bullwinkle
and Friends, The (USA), SHA-1 282D14D15F4B407EA1ACE44E150D2766127F3689 · Movie
file: [rocky-bullwinkle-debug.bk2](rocky-bullwinkle-debug.bk2)
