# Ghostbusters II (Game Boy) – any% in 18:20.36 (65,722 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| any% | 18:20.36 | 65,722 | [ghostbusters-ii-anypercent.bk2](ghostbusters-ii-anypercent.bk2) |

**Category: any%.** The whole game from power-on: 13 floors with 346 ghosts and
three bosses, up to the last hit on the last boss. The game has no passwords, and
we found no secret button codes in it.

**Compared to:** nothing. We found no TAS of the Game Boy game on TASVideos and no
board for it on speedrun.com (looked up 2026-12-20). Our own first complete run
was 77,165 frames, 11,443 more.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote a search
that plays each floor in the emulator, keeping many games alive at once. No inputs
were played or entered by a person.

## How the run works

Names are ours, addresses are the console's memory.

1. **Two men, one controller.** You steer the first man, and A fires his beam. The
   second follows on his own, and B makes him throw the trap. A floor ends when
   every ghost is caught.
2. **One frame of beam is enough.** A ghost that was touched stays stunned for 128
   frames after the beam lets go. So the run stuns several in a row and then
   catches them in a row.
3. **The second man is the hard part.** The trap flies 28 pixels, the way he looks.
   He walks straight at the first man and stops at every wall. Left behind one, he
   stands there for ever, so the search charges a high price for that.
4. **Most of the time is walking**, not catching. At most six ghosts are awake at
   once. A new one only starts when its place is off the screen, so staying where
   it is due holds it back.
5. **Hits are allowed.** Each man has health points, and the run spends them
   instead of walking around ghosts.
6. **Floor 3-4 has a room without a door.** A pickup breaks walls; the run fetches
   it first and opens the room with one piece.
7. **Bosses.** There A fires shots, and in stages 1 and 2 a hit counts only once
   every 8 frames. In stage 1 there are two ghosts with 32 hits each, hit in turn. In stage 2 he takes
   100 hits, and after every 20 breaks into twelve small ghosts; until he is back
   nothing hurts him. Those four absences are most of the fight. The last boss has
   two forms, 30 and 100 hits.
8. **Luck.** The ghosts follow random numbers that depend on every step before. A
   frame saved on one floor changes all later ones, so each was searched again from
   the real end of the one before.

| Part | Ends on frame |
|---|---|
| Stage 1 (3 floors, boss) | 10,849 |
| Stage 2 (4 floors, boss) | 34,103 |
| Stage 3, the six floors | 63,528 |
| Last boss, last input | 65,722 |

**Known to be left:** this is a search result, not a proven minimum. Four floors
and the stage 2 boss came out slower in this pass than in the one before, 542
frames together.

**Timing:** power-on to the last input, frame 65,722, at 59.7275 frames a second:
18:20.36. The ending and the cast need no input and run to frame 69,656.

**Verify it:** BizHawk 2.11.1 (checked with this movie, through the cast), Gambatte
core, Game Boy mode, power-on start with the original Game Boy boot ROM (set it up
under Firmware) · ROM: Ghostbusters II (USA, Europe), SHA-1
1E2AA42B7E0F974F45FBCA35160CDA6D5964F0AD
