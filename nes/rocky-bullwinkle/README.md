# The Adventures of Rocky and Bullwinkle and Friends – any% in 3:45.53, stall glitch in 3:06.39, debug code in 0:28.49

Tool-assisted speedruns, made by AI agents (Claude) under human direction.

| Run | Category | Time | Frames |
|---|---|---|---|
| [All eleven stages](rocky-bullwinkle-anypercent-c1.bk2) | any%, controller 1 only | 3:45.53 | 13,554 |
| [All eleven stages](rocky-bullwinkle-anypercent.bk2) | any%, controller 2 stall glitch | 3:06.39 | 11,202 |
| [Stage skip](rocky-bullwinkle-debug.bk2) | debug code | 0:28.49 | 1,712 |

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how stages, speed, the hidden code and the ending work. Programs they wrote
then searched for the inputs. No inputs were played or entered by a person.

**Both any% runs are also pacifist.** No enemy is destroyed: enemies are run into
but never beaten, no bomb hits one, and the score ($072f) is 0 to the end. In the
stall run one enemy takes a single hit (192 to 160 hit points) and survives. We
didn't plan this; it was counted afterwards, frame by frame.

# Any% in 3:45.53 (13,554 frames), controller 1 only

**Category: any%.** Power-on to "You win!" through all eleven stages.
Controller 1 only: nothing is pressed on controller 2 on any frame. No Reset,
pause, Game Genie, RAM edits or opposite directions. The debug code is never
started (`DebugCode_Index` $0791 and `DebugMode` $078f stay 0).

## How the run works

The route is TASeditor's: every key and door of the published movie. What is new
is how each stretch is run.

1. **Blast speed.** A bomb blast throws the player at 2.62 pixels a frame for one
   frame. A jump on the next frame makes that the new running speed: 2.50 to 2.55
   pixels a frame, against 2.25 for Bullwinkle's charge and 1.5 for Rocky. Stages
   3, 5, 7 and 9 run at it for more than half their length, stage 10 for a third.
2. **Energy.** Each blast costs 32 energy, and every charge and flight costs a
   little. In stages 8 and 10, with their doors and keys, the bar has to last the
   whole stage, so the search weighs energy against frames.
3. **Hits on purpose.** Running into an enemy stops the player but keeps the
   speed he was aiming for. Swapping characters needs a standstill, so a hit gives
   a free swap: in stages 3 and 9 Bullwinkle runs into an enemy and Rocky takes
   over.
4. **Stage 9 without its key.** Its end line doesn't ask for one; the published
   movie uses this too.
5. **Frame 13,554, the last input.** Bullwinkle crosses the last line alone, 45
   frames later.

| Stage | Frames | 2756M | Ahead at the end |
|---|---|---|---|
| 1 | 754 | 753 | 1 |
| 2 | 1,245 | 1,233 | -11 |
| 3 | 438 | 451 | 2 |
| 4 | 538 | 629 | 93 |
| 5 | 530 | 559 | 122 |
| 6 | 786 | 794 | 130 |
| 7 | 1,637 | 1,725 | 218 |
| 8 | 2,170 | 2,285 | 333 |
| 9 | 1,226 | 1,340 | 447 |
| 10 | 2,387 | 2,401 | 461 |
| 11 | 434 | 496 | 523 |
| last input | 13,554 | 14,073 | **519** |

The inputs were found by a beam search, stage by stage. Nothing here is proven
shortest; stage 2 is still 11 frames behind.

**Not possible on controller 1**, read in the code: pause stops the movement
code too, so there is no stall. A "moving right" trigger line is skipped when the
speed is negative on that frame, which would save about 750 frames in stage 8,
but nothing on controller 1 makes the speed negative while moving right.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** [publication 2756](https://tasvideos.org/2756M) by TASeditor,
14,073 frames (3:54.16), also controller 1 only: **this run is 519 frames
(8.64 s) faster.** The table's figures for it were measured in QuickNES, with
memory set at power-on to FCEUX's pattern.

**Credit:** the route is TASeditor's, and their movie was the yardstick for every
stage. Keeping blast speed with a jump is on TASVideos' resource page for the
game, by MESHUGGAH. No inputs of either are in this run.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, a gamepad in port 1 · ROM: Adventures of Rocky and Bullwinkle
and Friends, The (USA), SHA-1 282D14D15F4B407EA1ACE44E150D2766127F3689 · Movie
file: [rocky-bullwinkle-anypercent-c1.bk2](rocky-bullwinkle-anypercent-c1.bk2)

# Stall glitch in 3:06.39 (11,202 frames)

**Category: any%, controller 2 stall glitch.** Power-on to "You win!" through all
eleven stages. Controllers 1 and 2 only. No Reset, Game Genie, RAM edits or
opposite directions.

**About controller 2.** The game listens there for a hidden debug code (B, A, A,
Start, A, B, B, A, standing still). This run presses the *next button of that
code* and holds it, because the routine that checks it stops the game's main loop
until the button is let go. **The code is never completed and debug mode is never
on:** `DebugMode` ($078f) is 0 from frame 300 to the ending, and the code index
($0791) never passes 5 of 8. If you count any press of that code as using it, this
run belongs in a category of its own.

## How the run works

1. **The stall.** Enemies, triggers and damage run in the main loop; the player's
   movement runs in the video interrupt. With the main loop stopped, the player
   runs on through an empty stage. It is used in every stage but 1 and 5.
2. **Skipping the scroll limit (stages 8 and 10).** A line near the start shuts
   these stages into their first part, and the way on is through keys and doors.
   Crossed during a stall, the line never triggers and the whole map stays open.
3. **Blast speed.** A bomb blast pushes the player for one frame. A jump right
   after it makes that the new running speed: 2.50 to 2.55 pixels a frame.
   Bullwinkle's charge does 2.25 and Rocky 1.5.
4. **Hits on purpose.** Running into an enemy stops the player but keeps the speed
   he was aiming for. Swapping characters and starting a stall both need a
   standstill, so one hit allows both, and Rocky goes on at Bullwinkle's speed or
   better.
5. **Stage 9 without its key.** The end line there doesn't ask for one.
6. **Frame 11,202, the last input.** Rocky glides over the last line alone, at
   frame 11,351.

| Stage | Frames | 2756M | Ahead at the end |
|---|---|---|---|
| 1 | 754 | 753 | 7 |
| 2 | 1,232 | 1,233 | 8 |
| 3 | 437 | 451 | 22 |
| 4 | 536 | 629 | 115 |
| 5 | 520 | 559 | 154 |
| 6 | 765 | 794 | 185 |
| 7 | 1,605 | 1,725 | 305 |
| 8 | 1,058 | 2,285 | 1,534 |
| 9 | 1,167 | 1,340 | 1,709 |
| 10 | 1,321 | 2,401 | 2,791 |
| 11 | 516 | 496 | 2,771 |
| last input | 11,202 | 14,073 | **2,871** |

The inputs were found by a beam search. Nothing here is proven shortest.

**Timing:** power-on to the last input (counting from 1). "You win!" is on screen
from frame 11,383 to 12,022.

**Compared to:** [publication 2756](https://tasvideos.org/2756M) by TASeditor,
14,073 frames (3:54.16): this run is 2,871 frames (47.8 s) faster. **That movie
uses controller 1 only and not the stall**, so the two are not like for like.
Stages 8 and 10 alone account for 2,307 of the frames. The table's figures for it
were measured in QuickNES, with memory set at power-on to FCEUX's pattern.

**Credit:** the route of stages 1 to 7 and 11 is TASeditor's, and their movie was
the yardstick throughout. Keeping blast speed with a jump, and the faster blast
with Right held, are on TASVideos' resource page for the game, by MESHUGGAH. No
inputs of either are in this run. The stall and the scroll-limit skip came from
reading the code; we found no earlier mention of them.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, a gamepad in both ports · ROM: Adventures of Rocky and Bullwinkle
and Friends, The (USA), SHA-1 282D14D15F4B407EA1ACE44E150D2766127F3689 · Movie
file: [rocky-bullwinkle-anypercent.bk2](rocky-bullwinkle-anypercent.bk2)

# Debug code in 0:28.49 (1,712 frames)

**Category: debug code.** Power-on to "You win!" with a hidden code on
controller 2 and the stage skip it turns on. Controllers 1 and 2 only. No Reset,
Game Genie, RAM edits or opposite directions. TASVideos does not accept runs
built on a debug code, so this is listed in our debug-code category.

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
