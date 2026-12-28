# Championship Pool – Tournament in 5:00.21 (18,042 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Tournament won, Speed Pool warp | 5:00.21 | 18,042 | [championship-pool-anypercent.bk2](championship-pool-anypercent.bk2) |

**Category: Tournament won, using the game's own secret warp.** Power-on to the
end of the Tournament (Joe Nozerak's farewell after the interview). 9-ball,
manual break. Controller 1 only. No Reset, Game Genie, RAM edits or opposite
directions.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the warp, the random numbers and the table physics work. Programs they
wrote then searched for the inputs, with the game's physics code translated to C
to plan shots. No inputs were played or entered by a person.

## How the run works

1. **The warp.** A score of 140 or lower in the first game of the Speed Pool
   Challenge sets `WarpToWorldChamp` ($00EE). The game says so itself on a SECRET
   WARP screen. The run sinks all 15 balls in 12 shots, score 31.
2. **Straight to the World Championship.** End the Challenge, start a Tournament,
   and it begins at round 5 (`TournamentRound` $00EF = 5) instead of round 1. That
   skips 20 racks, about 12,400 frames.
3. **Every rack won on the break.** In 9-ball a rack is won when the 9 drops after
   a legal first hit on the lowest ball. All 20 remaining racks are won that way,
   so the computer opponent never takes a shot.
4. **The racks are random, but not by time.** The random number moves only when
   the game draws from it, for example 6 draws for each shot preview. Letting go
   of the D-pad during the preview starts a new one. So the cursor path decides
   both this break and how every later rack is set up.
5. **Coin flips.** The flip before each round is drawn before its screen shows.
   The run sets up the draws so the player always gets the break.
6. **The plan.** About 29,000 short cursor programs were measured on the emulator,
   each simulated against the rack it would meet, and a beam search over all 20
   racks picked the cheapest chain that wins every break and every flip.
7. **The last input:** Start on the third interview answer. The first answer each
   time is about 80 frames faster than the "all correct" one.

| Part | Frames |
|---|---|
| Power-on to Speed Pool | 520 |
| Speed Pool, 15 balls in 12 shots | 2,249 |
| Leaving the Challenge, Tournament menus, warp screens | 805 |
| 20 racks and 4 coin flips | 13,752 |
| Ending: CONGRATULATIONS and interview | 716 |
| **Total** | **18,042** |

The shots are search results, not proven minimums. Wider searches found the same
plan.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** TASVideos has no publication or submission for this game.
[speedrun.com](https://www.speedrun.com/championship_pool_nes) has four
categories: Tournament w/ Warp, Tournament Warpless, Speed Pool and Three Ball.
The best listed time for Tournament w/ Warp is 25:43 by bydey (seen on
2026-12-28), played by a person. The rules there don't say where the time of
that category starts and ends, and ours counts from power-on through the
interview, so we don't compare the two exactly.

**Credit:** the warp is the game's own, explained on its SECRET WARP screen. No
other run's route or inputs were used.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1 · ROM: Championship Pool (USA), SHA-1
78E34000B29E51C1371FF596F4DE85B55E873D4F · Movie file:
[championship-pool-anypercent.bk2](championship-pool-anypercent.bk2)

**See also:** [ACE run to the tournament ending, 0:12.46](ace/).
