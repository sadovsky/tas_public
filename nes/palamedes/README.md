# Palamedes – Tournament mode, 3 SET in 5:12.54 (18,783 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand how the dice for each set are dealt from the frame counter and how a hand of lines pushes rows onto the opponent's board. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

**Timing:** power-on to the last input; the champion screen follows.

**Compared to:** [TASVideos submission #5104](https://tasvideos.org/5104S) (rejected, 2016), 6:26.56 (23,232 frames): 4,449 frames faster.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Palamedes (USA), SHA-1 B0279F1EA509BF57FE641D33E071330D0794075F (as BizHawk shows it) ·
Movie file: [palamedes-tournament.bk2](palamedes-tournament.bk2)
