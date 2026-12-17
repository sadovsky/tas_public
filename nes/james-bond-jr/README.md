# James Bond Jr – last mission with a debug code in 4:33.30 (16,425 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction, with a
route and some inputs by feos & X2poet.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Debug code, last mission of the second quest | 4:33.30 | 16,425 | [james-bond-jr-200888.bk2](james-bond-jr-200888.bk2) |

**Category: debug code.** Power-on to the real ending, with two of the game's own
codes typed on controller 1: the cheat 200888, then the mission code 687012. No
Game Genie, RAM edits, Reset, controller 2 or opposite directions.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)).
Programs they wrote then searched for the rooms and fights, often starting from
the published run's inputs. No inputs were played or entered by a person.

## How the run works

1. **The codes.** 200888 keeps 99 bombs, 99 rounds and 99:99 on the clock, and
   makes enemies fire rarely. 687012 is mission 4 of the second quest, the only
   quest with the real ending. Play begins at frame 596.
2. **Eight scientists.** They sit in eight dead-end rooms. The boss room has no
   door: the way there opens when the counter reaches 0.
3. **Pistol, not bombs.** At close range the pistol does 1 damage a frame. A bomb
   does 8, but only about every 30 frames.
4. **Picking the luck.** The random numbers step once a frame whatever is pressed,
   so the arrival frame decides how a room's enemies behave. In one room, waiting
   3 frames saves 70.
5. **Four planned deaths.** A lost life costs about 98 frames and refills all
   energy, and the scuba air too if the scuba gear is selected.
6. **The boss.** Its three guns have 463 energy. The mission's only nuke takes 96
   of that. The rising platform then lifts each gun past James's line of fire
   once, so he takes them in that order.
7. **Frame 16,425, the last input.** The last gun explodes and the ending runs by
   itself.

The rooms and the boss fight are search results, not proven minimums.

**Timing:** power-on to the last input (counting from 1). "THE END" is on screen
by frame 18,800.

**Compared to:** none that we know of with this code. The published run is
[publication 2212](https://tasvideos.org/2212M) by feos & X2poet, 66,700 frames
(18:29.84): all four missions of the second quest, without the cheat. **It plays
this mission faster than we do**, about 15,320 frames from the start of play to the
last input against our 15,829, because it fires six nukes at the boss. A code
start begins with none.

## Credit

The route through the mission follows feos & X2poet's movie. These stretches of
at least 24 frames, with at least four changes of input, are the same in both
(counting from 0):

| This run | 2212M | Frames |
|---|---|---|
| 875-1092 | 51657-51874 | 218 |
| 1372-1422 | 60864-60914 | 51 |
| 2318-2358 | 53126-53166 | 41 |
| 2952-2988 | 53690-53726 | 37 |
| 3871-3899 | 59697-59725 | 29 |
| 5156-5179 | 58280-58303 | 24 |
| 6409-6439 | 54140-54170 | 31 |
| 7418-7450 | 58253-58285 | 33 |
| 9046-9088 | 53697-53739 | 43 |
| 10037-10066 | 60916-60945 | 30 |
| 10069-10105 | 54123-54159 | 37 |
| 11115-11192 | 61978-62055 | 78 |
| 11227-11276 | 61970-62019 | 50 |
| 11411-11592 | 62259-62440 | 182 |
| 13394-13432 | 61655-61693 | 39 |
| 14269-14295 | 60863-60889 | 27 |
| 15448-15483 | 63538-63573 | 36 |
| 15673-15744 | 60875-60946 | 72 |
| 15876-15908 | 54139-54171 | 33 |

Together that is 1,091 of 16,425 frames (7%). It is an upper limit for copied
stretches, since steady rapid fire can match by chance.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1 · ROM: James Bond Jr (USA), SHA-1
F820DF88E0045A884E38CBF3D40C7FA021740806
