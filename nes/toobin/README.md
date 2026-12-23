# Toobin' – any% in 7:24.77, debug code in 6:26.95

Tool-assisted speedruns made by AI agents (Claude) under human direction.

| Run | Category | Time | Frames |
|---|---|---|---|
| [Warps, no codes](toobin-normal.bk2) | any% | 7:24.77 | 26,730 |
| [Pause-screen code](toobin-debug.bk2) | debug code | 6:26.95 | 23,255 |

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)).
Programs they wrote then searched every river, guided by a map built from the
game's own terrain data. No inputs were played or entered by a person.

# Any% with warps in 7:24.77 (26,730 frames)

**Category: any%, no codes.** Power-on to the ending, controller 1 only. No
Reset, Game Genie, RAM edits or emulator tricks. It is 169 frames shorter than
[publication 2453](https://tasvideos.org/2453M) by devanwolf (7:27.58, 26,899
frames), on the same route.

**Both runs are also pacifist: no one is killed.** The cans hit obstacles, and in
the normal run one stuns a harpooner in Argentum (frame 18,387) for 63 frames;
he then gets up. We counted this afterwards, frame by frame.

## How the run works

1. **The route** is devanwolf's. Hidden warps in Colorado, Nevada and Snake
   lead to three warp zones and to classes 4, 7 and 8. From there no river has
   a warp. The game's class table ($f209) shows no shorter choice.
2. **The warp pockets.** Each warp lies in a side pocket behind a divider. The
   tube passes it, turns round and climbs back against the river, while thrown
   cans clear the obstacles.
3. **The power-up, which the older run never takes.** It sets
   `Player_SpeedMode` ($3f) to 2 until the river ends: less drag, a higher top
   speed, and cans that fly twice as fast. Some lie in the water, others come
   out of an obstacle when it is shot. This run takes nine of them.
4. **Snake** gains the most, 59 frames. One obstacle in its pocket can't be
   destroyed; a can only makes it harmless for 128 frames. With the power-up
   the climb gets past in that time, with three cans instead of five.
5. **Frame 26,730, the last input:** the tube drifts over the final line by
   itself, 88 frames later. The ending follows, then the title with the score.

The rivers are the best the searches found, not proven minimums.

**Timing:** power-on to the last input (counting from 1).

## Compared to devanwolf's run

Frames from the first one the tube can be steered to the finish:

| River | This run | devanwolf | Difference |
|---|---|---|---|
| 1 COLORADO | 551 | 557 | -6 |
| 1 WARP ZONE I | 570 | 570 | 0 |
| 4 NEVADA | 1,026 | 1,059 | -33 |
| 4 WARP ZONE II | 569 | 570 | -1 |
| 7 SNAKE | 1,065 | 1,124 | -59 |
| 7 WARP ZONE III | 226 | 227 | -1 |
| 8 YUKON | 1,408 | 1,410 | -2 |
| 8 ARGENTUM | 1,409 | 1,409 | 0 |
| 8 MISSISSIPI | 1,884 | 1,891 | -7 |
| 8 STYX | 1,946 | 1,956 | -10 |
| 8 NILE | 1,272 | 1,278 | -6 |
| 9 RIO GRANDE | 2,415 | 2,425 | -10 |
| 9 YUKON | 1,407 | 1,410 | -3 |
| 9 BRONTOSAURI | 1,531 | 1,537 | -6 |
| 9 BLACK FOREST | 1,322 | 1,325 | -3 |
| 9 CANALS OF MARS | 1,958 | 1,959 | -1 |
| 9 AMERICAN | 1,569 | 1,579 | -10 |
| 9 BEACH PARTY* | 943 | 944 | -1 |
| **Total** | **23,071** | **23,230** | **-159** |

\* Fastest finish found. The movie itself uses a slower line there, because its
last button press comes earlier.

- **Between the rivers** this run loses 46 frames: 17 status screens take 3,384
  frames against 3,338. At least 11 of those come from a higher score, which
  takes longer to print.
- **The last input** gains 56 frames, by letting go before the finish.
- **The two movies run on different emulator cores,** ours on quickerNES and
  devanwolf's on FCEUX, and neither follows the other's. Part of the 46 frames
  is the core: devanwolf's first two screens take 2 to 3 frames longer on ours.
  The total over the whole run is not known.

**Credit:** none of devanwolf's inputs are used, but this run owes a lot to it:
the route, the river times as targets, throwing across the bank, the inner
obstacle and diagonal climb in the pockets, and the cans at the Styx trees and
the Canals of Mars mine.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Toobin' (USA,
Tengen), SHA-1 3B287CB938E58A77C6D5AEFDFB47FE9027C17055 (as BizHawk shows it) ·
Movie file: [toobin-normal.bk2](toobin-normal.bk2)

# Debug code in 6:26.95 (23,255 frames)

**Category: debug code.** Power-on to the ending, using the game's own hidden
pause-screen code to reach class 8, then playing all 12 rivers that are left.
No Game Genie, RAM edits or emulator tricks. TASVideos does not accept this
category for publication.

This is version 2. The first version took 23,315 frames (6:27.94).

## How the run works

1. **Frame 332: pause,** on the first frame the first river takes input.
2. **The code,** one set of buttons a frame: A+B+Select, then Up+A+B, then
   Left+Start+A. After that, Up on the pause screen skips to the next class.
3. **Seven skips** reach class 8 at about frame 2,150. The code stops working
   there, so the last 12 rivers have to be played.
4. **The rivers:** the lower the tube sits on the screen, the faster the river
   scrolls, so Down is held most of the time. Touching a bank stops the tube,
   so each sideways drift starts early.
5. **Two blocked channels:** four trees across the Styx and a mine in the
   Canals of Mars have to be shot with a thrown can.
6. **The power-up** (see the run above) is taken in eight of the rivers. The
   first version had none.
7. **A low score is faster.** The screens between rivers take longer when the
   score has more digits, so class 8 ends with only 3,050 points.
8. **Frame 23,255, the last input:** the tube drifts over the final line by
   itself, 97 frames later. "TOTALLY AWESOME! YOU WON THE GAME, DUDE!!" follows,
   and the game returns to its title with the score on it.

The rivers are the best the searches found, not proven minimums.

**Timing:** power-on to the last input (frame 23,255, counting from 1).

## Compared to devanwolf's run

[Publication 2453](https://tasvideos.org/2453M) by devanwolf plays a normal
game with warps in 7:27.58 (26,899 frames). This run is in a different category
and does not replace it. Both play the same last 12 rivers (frames from the
first one the tube can be steered to the finish):

| River | This run | Version 1 | devanwolf |
|---|---|---|---|
| 8 Yukon | 1,408 | 1,409 | 1,410 |
| 8 Argentum | 1,410 | 1,408 | 1,409 |
| 8 Mississippi | 1,885 | 1,885 | 1,891 |
| 8 Styx | 1,945 | 1,946 | 1,956 |
| 8 Nile | 1,273 | 1,276 | 1,278 |
| 9 Rio Grande | 2,415 | 2,415 | 2,425 |
| 9 Yukon | 1,407 | 1,409 | 1,410 |
| 9 Brontosauri | 1,530 | 1,535 | 1,537 |
| 9 Black Forest | 1,323 | 1,323 | 1,325 |
| 9 Canals of Mars | 1,958 | 1,960 | 1,959 |
| 9 American | 1,568 | 1,569 | 1,579 |
| 9 Beach Party* | 944 | 943 | 944 |
| **Total** | **19,066** | **19,078** | **19,123** |

\* Fastest finish found. The movie uses a line that crosses at 983, because its
last button press comes earlier.

**Credit:** none of devanwolf's inputs are used, but the run helped: its river
times were our targets, it showed that the trees and the mine are meant to be
shot, and its line showed that the torpedo in Argentum can be avoided.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Toobin' (USA,
Tengen), SHA-1 3B287CB938E58A77C6D5AEFDFB47FE9027C17055 (as BizHawk shows it) ·
Movie file: [toobin-debug.bk2](toobin-debug.bk2)
