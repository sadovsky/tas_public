# Binary Land (Famicom): pacifist, all 99 rounds, in 22:40.53 (81,766 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| pacifist, all 99 rounds | 22:40.53 | 81,766 | [binary-land-pacifist.bk2](binary-land-pacifist.bk2) |

**Category: pacifist, all 99 rounds in one game.** Pacifist means that no enemy, bird or
penguin is harmed and no life is lost. From power-on to the goal of
round 99, no codes. What that means here:

- **Nobody is harmed.** No spider is sprayed or run over. The baby, which kills enemies, never appears.
- **There is no ending.** After round 99 the game goes on with round 1. The run stops
  at the goal of round 99.
- **The 20 bonus rounds are played.** Losing them on purpose takes no life and would
  be faster, but then they would not be completed.
- **It depends on the memory at power-on.** Reset doesn't clear the random numbers.
  BizHawk's NesHawk always starts them the same way, and the run is built on that. On
  a real console it would work only by chance.
- **A little is left.** 24 frames are lost between rounds, and up to 3 in round 80.

No Game Genie, RAM edits, Reset, continue or opposite directions. **Both controllers are
used**: pad 2 moves nobody, but it changes the random numbers (point 4).

**How:** The agents read the game's code with the help of R.O.B., an annotated
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and worked
out the rules of the penguins, webs, enemies, whale and bird. Programs they wrote then
searched for the inputs, round by round. No inputs were played or entered by a person.

## How the run works

Addresses are the console's memory. Frame numbers count from power-on, the first
frame is 1.

1. **One pad, two penguins.** Gurin walks as told, Malon as his mirror image. Up and
   down are the same for both. The two halves of the maze differ, so walls and webs
   pull them out of step. The goal counts when both stand beside the heart in the top
   row in the same frame.
2. **The whale** (52 rounds). The seventh sprayed web, or the seventh item in a bonus
   round, calls a whale to the bottom row (`$3D`). A penguin that touches it gives both
   double speed until the round ends (`$41`), and webs vanish underfoot. Enemies then
   die when touched, so the route still has to miss them all.
3. **The bird** (36 rounds). When the bird touches a penguin, the two change places and
   fly through all walls at 2 pixels a frame (`$32`). `Goal_Check` never asks whether
   that is going on. If both stand in the top row, mirrored, the goal counts when they
   pass the heart in the air. In round 20 that flight is 46 frames long. It harms
   nobody. 18 rounds use whale and bird together.
4. **Pad 2 steers the luck.** The game adds the buttons of both pads to every random
   number. So pad 2 decides, without moving anybody, which way a spider turns and
   where the whale appears. All enemies of a round are placed on one frame, and the
   two pads give 36 x 36 choices of layout there, for no time at all. Pad 2 only uses
   buttons that the second pad of a Famicom has: no Start, no Select.
5. **Close calls.** Contact means less than 10 pixels both ways. In 23 rounds an enemy
   is exactly 10 pixels away at some point. On the goal frame of round 90 a spider
   steps to 8 pixels, but contact was already tested on that frame.
6. **Between the rounds** 514 frames pass from a goal to the start of the next round,
   428 before a bonus round. Nothing shortens that. Sometimes NesHawk needs one frame
   more there, 24 times in this run. We don't know what decides it.
7. **The rounds.** The shortest is round 54 with 195 frames, the longest round 35 with
   572. A bonus round takes 443 frames without the whale. Nine use it, and the fastest
   is round 88 with 369. In round 37 the way leads past a hidden picture that gives a
   fourth life, which is never needed.

**How the inputs were found.** For every round an exact search gave the fewest frames
possible without enemies, with and without whale and bird. A second search then played
the round in the full state of the game, enemies and random numbers included, from the
real end of the round before. All rounds except round 80 reach the fewest frames that
search allows for the round on its own. That is the result of our programs, not a proof.

**How harm was counted:** in BizHawk's memory, on every frame, in two ways: the state of
each enemy, the bird and both penguins, and the score, where every point is explained by
webs, items, pictures and the whale. Both say 0. As a test the same counters were run on
a playback that had gone out of step, and there both showed the kills.

**Timing:** power-on to the last input, which is the goal of round 99 (counting from 1),
at 60.0988 frames a second.

**Compared to:** a [TAS of all 99 rounds](https://www.youtube.com/watch?v=zVyI4QO7kFc)
by ザ・スーパー rePlay has been on YouTube since June 2021. Its video lasts 25:35, and
no time is given. It is not described as a run without kills. The published
movie [7370M](https://tasvideos.org/7370M) by JahHaze (3:39.08 by its own clock, 13,617
frames in the file, FCEUX) plays rounds 1 to 16 and has another goal: speed only, with
kills allowed. We replayed it in FCEUmm and counted 18 enemies killed.

| Rounds 1 to 16 | This run | 7370M |
|---|---|---|
| goal of round 16 on frame | 13,010 | 13,487 |
| frames of play in the 16 rounds | 5,249 | 5,729 |
| enemies killed | 0 | 18 |

In both, round 1 begins on frame 322. This run is ahead or equal in each of the 16 rounds
(round 10 is a tie). To be fair to that movie: it uses only controller 1, starts from
other random numbers and does not use the bird to finish a round. None of its inputs are used here.

**Verify it:** BizHawk 2.11.1 (checked with this file in the movie player, through the goal
of round 99 and into round 1), **NesHawk core** (the movie names it and depends on
its power-on memory), default settings, power-on start, controllers 1 and 2 · ROM: Binary Land
(Japan), 24,592 bytes with the 16-byte header, SHA-1 without the header
511A74517D20C6DEA4F95F8E30A3F93B757B54CF (as in the movie file) · Movie file:
[binary-land-pacifist.bk2](binary-land-pacifist.bk2)
