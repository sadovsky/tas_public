# Championship Rally – Win the Monte Carlo in 5:42.60 in-game time (19,088 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | In-game time | Movie length | Movie file |
|---|---|---|---|
| Win the Monte Carlo | 5:42.60 | 19,088 frames (6:21.71 real time) | [championship-rally-monte-carlo.bk2](championship-rally-monte-carlo.bk2) |

**Category: Win the Monte Carlo**, speedrun.com's shortest full-game category
for this game: Championship, New Season, the three special stages of round 1,
first place overall. The car class is Group N, the default (the rules name no
class). Controller 1 only, from power-on. No Reset, codes, passwords or
opposite directions.

**How:** The agents disassembled the ROM (a PAL cartridge; the game came out
only in PAL countries, and in Japan as Exciting Rally) with R.O.B., an
annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and read how the
machine settings, the weather and the engine heat work. Programs they wrote
then searched for the inputs (a flood search for the route of each course, a
beam search for the drive, on the FCEUmm core in PAL mode). No inputs were
played or entered by a person.

## How the run works

Frame numbers are the movie's, counted from 0.

1. **The TURBO intake (frames 151-159).** On the machine screen, Down and A
   set INTAKE to TURBO. The top speed (`Course_MaxSpeed`, $05CF) becomes 7
   pixels a frame instead of 6, and the car accelerates harder. The setting
   carries over to the next two stages. Select, not Start, then leaves the
   screen, so the game picks the tire for the weather itself; that pick has
   more grip than SLICK.
2. **A day below zero.** TURBO can overheat the engine. `Engine_Heat` ($7C)
   starts at the day's temperature divided by 16 (read at `07:CAC1`). Below
   zero that gives $F0 or more, which switches the heat gauge off, so TURBO
   never overheats. The weather is drawn from a random number that steps
   while the game waits for the next frame (`07:C11D`), so a menu press a few
   frames later draws another day. The menu presses are timed to draw a cold
   one. On a warm day the car overheated at 1:10 and lost its top speed.
3. **No random objects.** On some days the game scatters objects on the course
   at random (`07:F6FA`). The days drawn here have none.
4. **The driving.** Flat out nearly everywhere, on lines found by search. The
   route search kept the earliest arrival at each spot of the map, by heading
   and speed. The beam search then drove it, 200 cars at a time in 4-frame
   steps, ranked by how far along the route they were.

| Stage | Laps | Time (results screen) |
|---|---|---|
| SS1 | 3 | 2:04.60 |
| SS2 | 2 | 1:29.06 |
| SS3 | 3 | 2:08.94 |
| **Total** | | **5:42.60** |

The finish of SS3 settles the round, and "CONGRATULATIONS! YOU WIN 1ST PLACE"
comes up without further input. The runner-up in BizHawk is J.CANYON, 7:18.81.

**Not optimal.** Each stage had one search pass. The search never brakes and
never uses the A+B slide, and hairpins may gain from either.

**Timing:** the game's own race clock, summed over the three stages, which is
what speedrun.com's category uses. Each stage's clock starts at GO and stops a
few frames after the line. Menus and loading do not count.

- **In-game time:** 5:42.60.
- **Real time, power-on to the last input:** 19,088 frames, 6:21.71 at the PAL
  rate of 50.007 fps. This includes the menus and loading.
- **The video's "FINAL TIME 6:21.65"** is also real time from power-on, not the
  in-game time. (The video shows the FCEUmm version of the run, whose movie is
  3 frames shorter.) It is close to the record's 6:21.46 only by coincidence:
  the record is in-game time and compares with this run's 5:42.60.

**Compared to:** the speedrun.com "Win the Monte Carlo" record, 6:21.46 in-game
by Edo_87 (April 2024; checked 2026-12-20). It is 38.86 s slower than this run
on the same clock. We did not check whether the human runs use the TURBO
intake, which is a large part of this run's speed. TASVideos has no run of
this game.

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set to
PAL (NES > Sync settings > Region: PAL; the movie carries this setting too, as
`RegionOverride`), otherwise default settings, power-on start, controller 1 ·
ROM: Championship Rally (A) [!], SHA-1
2F4E113342323C606AAD3CAC8EE76B134BB100C0 (whole file) · Movie file:
[championship-rally-monte-carlo.bk2](championship-rally-monte-carlo.bk2)

**Emulator note.** The run was searched on FCEUmm (PAL) and verified on NesHawk
(PAL). The two cores load screens at different speeds, so the same menu presses
draw different weather. This movie's menu presses are therefore timed for
NesHawk. The race inputs are identical on both cores, and the car's position,
speed and heading match at every value of the race clock in all three stages.
The rivals' times are random and differ between the cores.
