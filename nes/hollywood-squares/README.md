# Hollywood Squares – baseline (one player vs. the computer, win the car) in 0:50.70 (3,047 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand the random number routine and when the computer opponent draws from it, so its picks and answers can be steered. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

**Timing:** power-on to the key press that decides the car, the same end point as the publication. hollywood-squares-full.bk2 (3,280 frames) goes on to turn the key: "You have won the Car !!".

**Compared to:** [TASVideos publication 4915M](https://tasvideos.org/4915M), 0:54.49 (3,275 frames): 228 frames faster.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Hollywood Squares (USA), SHA-1 6E4DF921A752FCBB7F3C44064E94BEF6F945E05E (as BizHawk shows it) ·
Movie file: [hollywood-squares.bk2](hollywood-squares.bk2) · [hollywood-squares-full.bk2](hollywood-squares-full.bk2)

This ROM (SHA-1 above) differs from the one the publication used.
