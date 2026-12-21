# Kick Off – Win% in 6:30.99 (19,552 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time (pitch-side press to FULL TIME) | From power-on to FULL TIME | Movie file |
|---|---|---|---|
| Win%, won 1-0 | 6:30.99 (19,552 frames) | 6:38.02 (19,904 frames) | [kick-off-win.bk2](kick-off-win.bk2) |

**Category: Win%**, speedrun.com's shortest category for this game: "Win any
match with freely selected options." One player, Single Game, from power-on.
DURATION is set to 2x3, the shortest; the other options stay at their
defaults. No Reset, codes or opposite directions, and no passwords (the game
has none).

**How:** The agents disassembled the ROM (a PAL cartridge; the game came out
only in PAL countries) with R.O.B., an annotated 6502 disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and read how the
match clock, the goal stoppage and the walk-off at the end of each half work.
Programs they wrote then searched for the inputs (beam searches and random
changes, on the FCEUmm core in PAL mode). No inputs were played or entered by
a person.

## How the run works

Frame numbers are FCEUmm's; the movie here runs one frame earlier.

The match clock is 18,000 frames (6:00) and can't be hurried: `ClockTick`
(`07:D136`) takes one frame off per frame, and a pause or a dead ball only
stops it. All the time to win is outside the clock.

| Part | Frames | Length |
|---|---|---|
| walk-on, first half | 352-751 | 399 |
| clock running, first half | 751-9,977 | 9,000 on the clock + 226 stopped for the goal |
| walk-off, half-time screen, walk-on | 9,977-10,628 | 651 |
| clock running, second half | 10,628-19,628 | 9,000 on the clock, never stopped |
| walk-off, FULL TIME drawn | 19,628-19,904 | 276 |
| **Total** | **352-19,904** | **19,552** |

1. **One cheap goal (frames 942-1,025).** After a goal the clock stays stopped
   until every player is back in formation for the kick-off (`03:A3AF`).
   Player 5 scores with a long B + Up-Left kick from the right wing while most
   players stand near their places, so the clock stops for only 226 frames.
   The first goals the search found cost 395.
2. **No other stoppage.** There is no throw-in, corner, goal kick or foul in
   either half. A throw-in costs about 290 frames.
3. **Players near the touchline at each whistle.** At 00:00 all 20 outfielders
   walk to a line near the touchline, by the halfway line, and the game waits
   for the last one (`03:90B4`). The run draws them toward it before each
   whistle, which cuts the wait to about 250 frames. In matches left idle it
   took 302 and 389.
4. **Menus.** One-frame presses, two frames apart, on the options list.

**Not an abandoned match.** Start then Select during play quits to the menus,
but with no result, so it is not a win. This run plays the full match, and the
game itself names the winner: "FULL TIME / TEAM A 1 / TEAM B 0 / THE WINNER
TEAM A".

**Not used:** 4-4-2 for both teams. It shortens the walk-on, which would save
14-22 frames per half on the category's clock, but it needs four more menu
screens before timing starts. That version was not timed. The goal and the
walk-offs are search results, not proven minimums.

**Timing:** as speedrun.com's Win% category does it, from the press that leaves
the pitch-side screen (UP PITCH / DOWN PITCH) to the final score on screen
after the win. The rule says "press start"; this run presses A there, which
does the same.

- **Category time:** 19,552 frames, 6:30.99 at the PAL rate of 50.007 fps.
- **Power-on to the FULL TIME screen:** 19,904 frames, 6:38.02.
- **The video's "FINAL TIME 6:32.51"** is a different span: power-on to the
  last input, on the FCEUmm version of the movie.

**Compared to:** the speedrun.com Win% record, 6:46 by Oreb7 (2024-12-22;
checked 2026-12-20), then RyuHayabusa89 with 6:50. This run is about 15 s
faster by the same measure; their times are whole seconds. TASVideos has no
run of this game.

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set to
PAL (NES > Sync settings > Region: PAL; the movie carries this setting too, as
`RegionOverride`), otherwise default settings, power-on start, controller 1 ·
ROM: Kick Off (E), SHA-1 5988292DBAE6BC8452A343256C66DBE7A1FEFC36 (whole
file) · Movie file: [kick-off-win.bk2](kick-off-win.bk2)

The movie is 19,627 frames long and ends before the FULL TIME screen is drawn,
so let the emulator run on for about 300 frames after the last input.

**Emulator note.** The run was searched on FCEUmm (PAL) and verified on NesHawk
(PAL). NesHawk is one frame earlier, so this movie drops the first empty frame;
the inputs are otherwise the same. Ball position, possession, clock, score and
random-number bytes match on both cores on every frame from 306 to the end of
the check (20,127), one frame apart.
