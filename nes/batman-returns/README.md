# Batman Returns – any% in 21:52.72 (78,893 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| any% | 21:52.72 | 78,893 | [batman-returns-anypercent.bk2](batman-returns-anypercent.bk2) |

**Category: any%.** Power-on to the last hit on Penguin, which starts the
ending ("Awesome! You are the hero of all heroes"). Controller 1 only, no
password. No Reset, Game Genie, RAM edits or opposite directions. Two
deliberate game overs with continues are part of the route.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the scroll locks, the cutscene skips and the mansion's window rule in the
code. Programs they wrote then searched for the inputs (beam searches on the
quickerNES core, stage by stage). No inputs were played or entered by a person.

## How the run works

1. **Skips.** Select ends the scene between stages in 2 frames instead of
   about 750. A or Start on alternate frames clears stage cards (71 frames
   instead of 222), boss talk (Catwoman: 182 instead of about 970) and the
   3-1 room scripts (157 instead of 2,200).
2. **Fighting.** Enemies come in waves at set scroll points, and the scroll
   stays locked until a wave's last enemy falls. A spin (A+B) does 16 damage
   (8 to bosses) for 2 energy; the slide (Down+A) moves 2.6 pixels a frame
   against 1 for walking.
3. **The store climb.** The grappling gun (Up+B) fires straight up; the run
   tries every X position and keeps the fastest floor, about 210 frames each.
4. **Stage 3-1, the mansion windows.** The street locks for good at page 6
   unless a flag ($0119 bit 1) is set, and only the end of room a sets it.
   The run grapples into room a's window at the lock, skips its script, then
   takes a **game over**: the continue reloads 3-1 with the window on pages
   2-3 open, and that window's room leads straight to 3-2. Walking to the end
   of the street only loops back to the start of 3-1.
5. **3-2 / 3-3.** A second game over at the start of 3-2 refills energy to 60
   for 3-3's two bosses back to back. It costs about 1,690 frames, but every
   attempt with the 12 energy the straight route arrives with died.
6. **The Batmobile (4-1)** is a fixed autoscroller of about 9,600 frames; the
   run only has to survive it.
7. **Penguin's duck (5-2).** The duck (96 HP) and its lift (127 HP) both have
   to fall, and only batarangs and jump kicks hurt them. A search that scores
   damage dealt plus 3 × energy left brings the duck down in 3,500 frames.

| Stage | Starts (frame) |
|---|---|
| 1-1 | 185 |
| 2-1 | 5,766 |
| store climb | 13,006 |
| 2-3 (Catwoman) | 16,725 |
| 3-1 | 18,293 |
| 3-2 | 25,661 (27,382 after the game over) |
| 3-3 (two bosses) | 29,548 |
| 4-1 Batmobile | 32,952 |
| 4-2 | 42,771 |
| 5-1 | 51,266 |
| 5-2 (duck) | 61,708 |
| 6-1 boat | 66,072 |
| 6-2 | 68,856 |
| Penguin | 75,195 |
| last input | 78,893 |

The opening and menus are at the earliest frames found; everything else is
search results, not proven minimums. A second search pass reached the
Batmobile 762 frames earlier but was not carried through to the end.

**Timing:** power-on to the last input (an A+B spin on frame 78,893, counting
from 1). On speedrun.com's clock (from skipping the first cutscene, frame 92,
to the last hit) it is 21:51.2.

**Compared to:** speedrun.com "Beat the Game" record 23:14 by KEENO_SCOPE,
then Nobleboy77 24:04. This run is 1:22.8 faster on the same clock. TASVideos
has no NES movie of this game. **A shorter TAS by someone else exists:** the video of
[SIMPLE PERFECT 1998 PH](https://www.youtube.com/watch?v=A8EnVG7YiXw) (January 2020)
lasts 20:21 with the ending. It gives no time, and we didn't check whether anything
is cut.

**Credit:** the route was found in the code. No route or inputs were taken
from other runs.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1 · ROM: Konami's Batman Returns (USA), CRC32
C247A23D (without header), SHA-1 without header
C3615A7DBF65D6B6AF607D5ACD9919AF48AF0DD3 · Movie file:
[batman-returns-anypercent.bk2](batman-returns-anypercent.bk2)
