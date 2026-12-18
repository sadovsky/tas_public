# Motor City Patrol – tour of duty by secret warps in 3:08.51 (11,329 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Tour of duty, secret warps | 3:08.51 | 11,329 | [motor-city-patrol-warps.bk2](motor-city-patrol-warps.bk2) |

**Category: tour of duty, using the game's own secret warps.** Power-on to the
last input needed for the "Well done officer. You have completed your tour of
duty at all the precincts" screen. Controller 1 only. No Reset, Game Genie,
RAM edits or opposite directions.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the warp rectangles, the robber and arrest rules and the car's collision
probes in the code. Programs they wrote then searched for the drives (beam
searches on the quickerNES core, scored by a distance map built from the
game's own map data). No inputs were played or entered by a person.

## How the run works

1. **The warps.** Each of the five precincts hides a rectangle (table at
   01:8FA1). Firing the gun while a point next to the car is inside it shows
   SECRET WARP and skips the rest of that precinct. Five warps need five
   bullets, and the game starts with three.
2. **Day 1: one arrest for one merit.** The car parks across the first
   robber's lane and turns the siren on. The robber drives into the police
   car, which sets its blocked flag, and is arrested in 256 frames instead of
   512. Then the day's clock (7,200 frames) has to run out.
3. **The shop.** The merit buys three more bullets.
4. **Day 2: five warps.** Each drive was found by search. The warp check runs
   on every frame of the gun's 30-frame timer, not only on the shot, so at the
   Waterfront the shot is fired 8 frames before the car rolls into the
   rectangle.
5. **The end.** The last input leaves the fifth SECRET WARP screen; the
   tour-of-duty screen follows on its own.

| Part | Frames |
|---|---|
| Power-on to play | 588 |
| Day 1 (arrest, then the clock) | 7,320 |
| Day report, shop, briefing | 377 |
| Five drives and warp screens | 3,044 |
| **Total** | **11,329** |

The drives are search results, not proven minimums. The day-1 clock is about
two thirds of the run and cannot be shortened.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** none in this category. TASVideos has no publication or
submission for this game. speedrun.com's Beat the Game record (3:03:53 by
NESCardinality) plays all 35 days without warps and ends on the same screen:
a different category.

**Credit:** the warps are the game's own. No other run's route or inputs were
used.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1 · ROM: Motor City Patrol (USA), SHA-1
8F3BABF76EEBBD523877105FB74514C2F4169693 · Movie file:
[motor-city-patrol-warps.bk2](motor-city-patrol-warps.bk2)
