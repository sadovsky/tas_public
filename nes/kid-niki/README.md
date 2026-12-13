# Kid Niki: Radical Ninja – any% in 9:39.81 (34,846 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand how the secret rooms are entered, when each boss can be hit, when a hit keeps the sword in hand, and what each boss needs before the round clears. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

**Timing:** power-on to the last input; the ending follows.

**Compared to:** [TASVideos publication 3391M](https://tasvideos.org/3391M) by Ouijawii, 9:44.39 (35,121 frames): 275 frames faster.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core (quickerNES in 2.11.1), default settings,
power-on start · ROM: Kid Niki: Radical Ninja (USA), PRG0, SHA-1 60B0AFF096F5145E15731DD68DEB961EC36F15E9 (as BizHawk shows it) ·
Movie file: [kid-niki.bk2](kid-niki.bk2)

Most of the gain is in two places: the cloud that carries Niki to the round 3 secret room is triggered in 38 frames instead of 172, and the round 4 boss is beaten 100 frames sooner. The game's random numbers depend on exact frame timing, so no input from the publication could be reused; every stage was searched from scratch.
