# Adventure Island (Game Boy) – warpless in 28:06.0, any% in 23:21.6

Tool-assisted speedruns made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Warpless | 28:06.0 | 100,702 | [adventure-island-warpless.bk2](adventure-island-warpless.bk2) |
| Any%, with the key warps | 23:21.6 | 83,713 | [adventure-island-anypercent.bk2](adventure-island-anypercent.bk2) |

**Categories.** Warpless plays all 40 stages and 8 bosses. Any% uses the three
hidden keys that lead to a later island. Both start at power-on, end with the last
hit on the last boss and lose no life.

**Compared to:** the records on [speedrun.com](https://www.speedrun.com/), played by
people in real time: 33:58 warpless and 25:58 any% (looked up 2026-12-22). Their
clock stops when the last boss starts to explode, just after our last input. We
found no TAS of the Game Boy game.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that search each stage, egg room and boss in the emulator. No inputs were played or
entered by a person.

## How the runs work

Names are ours, addresses are the console's memory.

1. **Dinosaurs.** On foot Higgins runs 1.25 pixels a frame, on the land dinosaur
   1.81. It comes from an egg in stage 1-1. A mount stays through goals, maps and
   boss rooms until something hits it. In water the swimming dinosaur is the
   quickest, up to 1.6 against 0.8.
2. **Leave the fruit.** At the goal the energy left (`wEnergy`, `$C423`) is paid into
   the score, 8 frames for each unit. One unit is used up every 180 frames, so the
   run picks up only what it needs to live.
3. **The egg room** after a stage can't be skipped. It ends a fixed time after an
   egg is touched, so the search looks for the earliest touch.
4. **Bosses** are never skipped by the warpless run. They take a fixed number of
   hits, and most of the search is about being in the right place when they can be
   hit.
5. **The warps (any% only):**

| Key | Leads to | Skips | Frames saved |
|---|---|---|---|
| Stage 1-4 | 2-1 | rest of 1-4, 1-5, boss 1 | about 3,840 |
| Stage 3-2 | 4-1 | rest of 3-2, 3-3 to 3-5, boss 3 | about 8,750 |
| Stage 5-4 | 6-1 | rest of 5-4, 5-5, boss 5 | about 4,320 |

| Island done | Warpless, frame | Any%, frame |
|---|---|---|
| 1 | 13,079 | 9,241 (warp) |
| 2 | 25,420 | 21,564 |
| 3 | 37,850 | 25,241 (warp) |
| 4 | 50,675 | 38,067 |
| 5 | 63,210 | 46,280 (warp) |
| 6 | 74,719 | 57,775 |
| 7 | 87,205 | 70,216 |
| 8, last input | 100,702 | 83,713 |

**Known to be left:** five stages of the any% run are quicker than in the warpless
run, 105 frames together, and are not in it yet. The bosses of islands 5 and 8 have
the most room.

**Timing:** power-on to the last input, at 59.7275 frames a second. The ending needs
no input.

**Verify it:** BizHawk 2.11.1 (checked with both movies, through the ending),
Gambatte core, Game Boy mode, power-on start with the original Game Boy boot ROM
(set it up under Firmware) · ROM: Adventure Island (USA), SHA-1
4A61945C1E3A37301748314777835C0E122A67E6
