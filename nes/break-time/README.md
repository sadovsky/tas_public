# Break Time: The National Pool Tour – any%, shoot-offs skipped, in 11:44.84 (42,360 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| tour, shoot-offs skipped | 11:44.84 | 42,360 | [break-time.bk2](break-time.bk2) |

**Not like for like.** This run skips the five shoot-offs by holding Start. The
published [4854M](https://tasvideos.org/4854M) plays them. The whole difference
is 13,116 frames (3:38.24); the shoot-offs are about 8,780 of them (2:26), and
about 4,330 (1:12) come from the rest of the run.

**Category: the whole National Pool Tour**, five matches, from power-on to the
ending. No passwords, no Reset, Game Genie, RAM edits or opposite directions.
The code A+B+Select, which counts a match as won without playing it, is
not used.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
rebuilt the game's ball physics as a program. That program tried millions of
breaks, and others found the earliest frame for every button press. No inputs
were played or entered by a person.

## How the run works

1. **Ten breaks, ten wins.** The tour is nine ball. Sinking the 9 wins the game,
   on the break too, and two games win a match. Five matches make ten games, and
   each one is over after a single shot.
2. **The same shot every time.** The rack never changes and nothing random
   touches a shot, so one good break works ten times.
3. **The shot:** the cue ball goes 9 pixels right and 15 down from its spot, to
   (193,87). The aim is a hair to the left and down. No English. The power bar
   is stopped at 84 of 96. It hits the 1 first, as the rules ask, and the 9
   drops.
4. **Why this one.** About 12.6 million breaks were tried, and each was charged
   for what it costs: 2 frames for each pixel the cue ball moves, half a frame
   for each unit of power, 2 frames for every step the balls roll. This one
   comes to rest after 103 steps. The shots found with less rolling need
   English, and setting that costs about 145 frames.
5. **No shoot-off.** Before a match both players normally roll a ball to see who
   breaks. The routine (`05:b1ac`) first looks at Start: if it is held, the
   shoot-off is left out and player 1 breaks. That was probably left from
   development.
6. **A one-letter name.** The game wants at least one letter. From A the cursor
   wraps around the left and the top edge, straight to END.
7. **The rest is waiting.** Maps, portraits and results have a fixed length,
   apart from a few texts that wait for A.
8. **Frame 42,360, the last input:** A, after the tenth win. The ending starts on
   frame 43,489.

**Timing:** power-on to the last input (counting from 1), at 60.0988 frames a
second.

**Compared to:** [publication 4854M](https://tasvideos.org/4854M) by
ShesChardcore, 15:23.08, 55,476 frames, with the shoot-offs played. Both movies
were played on BizHawk 2.11.1's NesHawk core; its ending starts on frame 56,605.
The share of the shoot-offs was measured there: 1,843 to 1,946 frames each, less
the 127 that pass at the same place when they are skipped.

**Credit:** none of ShesChardcore's inputs are used.

**Verify it:** BizHawk 2.11.1 (checked with this file, through the ending),
**NesHawk core** (not the default quickerNES), default settings, power-on start,
controller 1 · ROM: Break Time - The National Pool Tour (USA), SHA-1
FEA36A3FF19E3CDD3DA52A94025AE2DD13BA600D (as BizHawk shows it) · Movie file:
[break-time.bk2](break-time.bk2)
