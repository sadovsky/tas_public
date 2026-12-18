# The Ren & Stimpy Show: Buckaroo$! – any% in 11:19.36 (40,829 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| any%, no codes | 11:19.36 | 40,829 | [ren-stimpy-anypercent.bk2](ren-stimpy-anypercent.bk2) |

**Category: any%, no codes.** Power-on to the last input needed for the ending
(the kick that lands Stimpy's third hit on Ren's flying bathtub in Sick Bay).
All 16 missions in the game's fixed order. Controller 1 only. No Reset, Game
Genie, RAM edits, opposite directions or the dedication-screen code.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how Ren, Stimpy, the lifts and the random numbers work. Programs they
wrote then searched for the inputs (beam searches on the quickerNES core). No
inputs were played or entered by a person.

## How the run works

In most missions Stimpy has to get Ren, who walks on his own at half a pixel a
frame and turns at walls, to an exit. Stimpy can only push him.

1. **Kicks.** A kick that reaches Ren from behind speeds him up to about 2 px a
   frame; one from in front turns him round. A kick only counts after it has
   flown about 4 frames, and kicks spawn only when the frame counter `$1D` & 7
   is 0, so every kick is timed to that beat.
2. **The spring relay.** Thrown springs land in front of Stimpy. When Ren walks
   onto one he is launched about 0xA7 px in the direction he faces. Stimpy runs
   ahead, throws a spring in front of Ren, switches back to empty hands and runs
   on while Ren flies. In the Space Diner this carries Ren along two whole
   floors.
3. **Lifts and luck.** Which way Ren faces when he steps off a lift depends only
   on the frame (random `$2B`, stepped every frame), so each boarding is timed.
   Luck carries over between missions, so changing one mission means searching
   all the later ones again.
4. **After the rocket flights** (missions 8 and 13) Stimpy calls the empty lift
   straight back down instead of waiting for it, an idea from IluvMario's run.
5. **Rocket flights.** A separate search over the enemy waves: mission 8's 8
   waves take 1,003 frames without a hit.
6. **Sick Bay.** Touching the soap arms a hit; three kicks that touch Ren end
   the game.

| # | Mission | Frames |
|---|---|---|
| 1 | Space Madness (ship) | 752 |
| 2 | Out West | 4,302 |
| 3 | Robin Hoek | 4,756 |
| 4 | Space Madness II | 1,438 |
| 5 | Cure item 1 | 431 |
| 6 | Salad-Bar-Room-Brawl | 3,943 |
| 7 | Rescue the Maiden | 2,575 |
| 8 | Space Madness III (rocket flight) | 3,587 |
| 9 | The laboratory | 3,082 |
| 10 | Cure item 2 | 395 |
| 11 | Horse Play | 2,823 |
| 12 | The barn | 803 |
| 13 | Space Madness IV (rocket flight) | 4,631 |
| 14 | Space Diner | 4,435 |
| 15 | Cure item 3 | 479 |
| 16 | Sick Bay | 454 |

Frames count from the first frame of each mission's scene to the next card
screen; the gaps between missions are the cards.

**Timing:** power-on to the last input (counting from 1). On speedrun.com's
clock (from Start on the button-options screen, frame 403, to the fade after
the last hit, frame 41,138) the run is 11:17.80.

**Compared to:** speedrun.com, "Ren and Stimpy Buckeroos", Any%: IluvMario,
11:35 real time (2022). This run is 17.7 s faster on the same clock. His run is
still faster in mission 2's boss fight, mission 7 and the diner. TASVideos has
no movie for this game.

**Credit:** two route ideas come from IluvMario's real-time run (keeping
springs from the first pack on diner floor 4; calling the lift straight back
down after a rocket flight). No inputs from anyone else.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1 · ROM: Ren & Stimpy Show, The - Buckaroo$! (USA),
SHA-1 168274F3CA2EFA3E40892EB69F9ACE5D3C2795B9 · Movie file:
[ren-stimpy-anypercent.bk2](ren-stimpy-anypercent.bk2)
