# Tool-assisted speedruns

Movie files for tool-assisted speedruns made by AI agents (Claude) under
human direction. The agents read each game's code with R.O.B., an annotated
6502 disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)),
and wrote search programs to find the inputs; no inputs were played or
entered by a person. Every movie here was played back in BizHawk to the end
of the run.

Layout: `<system>/<game>/`, with the BizHawk movie (.bk2) and a README giving
the category, time, timing rule, comparison and how to verify it.

| Game | Category | Time | Frames | Compared to |
|---|---|---|---|---|
| [Crystal Mines](nes/crystal-mines/) | any% | 1:22.73 | 4,972 | none published (TASVideos has no submission for this game) |
| [Palamedes](nes/palamedes/) | Tournament mode, 3 SET | 5:25.08 | 19,537 | TASVideos submission #5104 (rejected, 2016), 6 |
| [Dash Galaxy in the Alien Asylum](nes/dash-galaxy/) | any% (baseline, no level select) | 6:07.93 | 22,112 | TASVideos publication 4254M by tormented, 6 |
| [Hollywood Squares](nes/hollywood-squares/) | baseline (one player vs. the computer, win the car) | 0:53.60 | 3,221 | TASVideos publication #4915, 0 |
| [Zombie Nation](nes/zombie-nation/) | any% (no resets, no debug menu) | 17:32.63 | 63,262 | none published (TASVideos has no submission for any version) |

Times count frames from power-on at the NES rate (60.0988 fps). ROMs are
not included.
