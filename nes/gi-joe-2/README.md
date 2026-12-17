# G.I. Joe: The Atlantis Factor – any% in 7:03.64, password run in 2:29.02

Tool-assisted speedruns. The any% run is mostly Alyosha's, improved by AI agents
(Claude) under human direction; the password run is the agents' own.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| [Any%](#any-in-703-25460-frames), by Alyosha and us | 7:03.64 | 25,460 | [gi-joe-2-anypercent.bk2](gi-joe-2-anypercent.bk2) |
| [Password to the last stages](#password-run-in-229-8956-frames) | 2:29.02 | 8,956 | [gi-joe-2-password.bk2](gi-joe-2-password.bk2) |

# Any% in 7:03 (25,460 frames)

**Category: any%.** The normal game from power-on, no password. Controller 1 only.
No Reset, Game Genie, RAM edits or opposite directions.

**Authors: Alyosha, then sadovsky + Claude.** About 79% of the inputs are from
Alyosha's published run, shifted in time; the rest were found by programs the
agents wrote, using [R.O.B.](https://github.com/sadovsky/rob).

## How the run works

1. **A mine from route 2.** A short detour picks a mine out of a crate. It circles
   Hawk and hurts whatever it touches. It costs 75 frames here.
2. **Keeping Alyosha's inputs in step.** The game's enemies follow a tick counter,
   so after every change the old inputs replay only when the tick lines up again.
   A few short waits do that.
3. **Base D's boss.** It can only be hurt for about 90 frames early in the fight,
   then not for about 800. Alyosha's run has to wait for the second window. Here
   the mine and Hawk's laser, chained with Select to cut short the kick, kill it in
   the first: 229 frames instead of 1,044.
4. **Base F.** A faster climb, found by search, and our own fight with the last
   miniboss, which keeps the bullets Cobra Commander needs.
5. **Frame 25,460, the last input:** the shot that takes the Commander's last hit
   points. The ending plays by itself.

| Stretch | Frames gained |
|---|---|
| Route 2: the mine | -75 |
| Waits to keep the inputs in step | -40 |
| Base D's boss | +762 |
| Routes 13 and 16 | -27 |
| Base F | +83 |
| Cobra Commander | -15 |
| **Total** | **+688** |

The new parts are search results, not proven minimums.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** [publication 3017](https://tasvideos.org/3017M) by Alyosha
([submission 4925](https://tasvideos.org/4925S)), 26,160 frames (7:15.28) in
FCEUX. Replayed on quickerNES, the core used here, it takes 26,148: **this run is
688 frames (11.4 s) faster.** Alyosha's 4 frames of Left+Right come where the game
ignores input; here they are plain Right.

**Whose inputs are whose.** Blocks of 12 or more frames that equal a block of
Alyosha's movie (counting from 1). Short blocks inside our stretches can be
chance, since many inputs are just "hold Right".

| Frames | Inputs | Same as |
|---|---|---|
| 1-3053 | Alyosha | #4925 1-3053 |
| 3054-3063 | ours | |
| 3064-3103 | Alyosha | #4925 3788-3827 |
| 3104-3181 | ours | |
| 3182-3219 | Alyosha | #4925 4303-4340 |
| 3220-3837 | ours | |
| 3838-3871 | Alyosha | #4925 4593-4626 |
| 3872-3949 | ours | |
| 3950-4007 | Alyosha | #4925 4781-4838 |
| 4008-4010 | ours | |
| 4011-4066 | Alyosha | #4925 4839-4894 |
| 4067-4603 | ours | |
| 4604-4645 | Alyosha | #4925 4931-4972 |
| 4646-5063 | ours | |
| 5064-8901 | Alyosha | #4925 4973-8810 |
| 8902-8902 | ours | |
| 8903-9926 | Alyosha | #4925 8811-9834 |
| 9927-9946 | ours | |
| 9947-11561 | Alyosha | #4925 9835-11449 |
| 11562-11563 | ours | |
| 11564-13175 | Alyosha | #4925 11450-13061 |
| 13176-13176 | ours | |
| 13177-14378 | Alyosha | #4925 13062-14263 |
| 14379-14570 | ours | |
| 14571-15066 | Alyosha | #4925 14428-14923 |
| 15067-15291 | ours | |
| 15292-16159 | Alyosha | #4925 15131-15998 |
| 16160-16627 | ours | |
| 16628-16937 | Alyosha | #4925 16455-16764 |
| 16938-17800 | Alyosha | #4925 17569-18431 |
| 17801-17813 | ours | |
| 17814-18188 | Alyosha | #4925 18445-18819 |
| 18189-18388 | ours | |
| 18389-20573 | Alyosha | #4925 19020-21204 |
| 20574-21007 | ours | |
| 21008-21191 | Alyosha | #4925 21628-21811 |
| 21192-21195 | ours | |
| 21196-23118 | Alyosha | #4925 21812-23734 |
| 23119-23627 | ours | |
| 23628-23674 | Alyosha | #4925 25102-25148 |
| 23675-24035 | ours | |
| 24036-24075 | Alyosha | #4925 25180-25219 |
| 24076-24498 | ours | |
| 24499-24563 | Alyosha | #4925 25222-25286 |
| 24564-24870 | ours | |
| 24871-25092 | Alyosha | #4925 25567-25788 |
| 25093-25291 | ours | |
| 25292-25306 | Alyosha | #4925 25993-26007 |
| 25307-25460 | ours | |

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1 · ROM: G.I. Joe: The Atlantis Factor (USA), SHA-1
AB57331556B5C5456C67A24A21DA91A6C1DECD73 · Movie file:
[gi-joe-2-anypercent.bk2](gi-joe-2-anypercent.bk2)

# Password run in 2:29 (8,956 frames)

**Category: password.** Power-on to the ending, starting from a password built
from the game's own format. It passes the game's check, but the game can't print
it, because it says quest 3 and the game's own counter stops at 2. Controller 1
only. No Reset, Game Genie, RAM edits or opposite directions. TASVideos does not
accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the password, the map and the fights work. Programs they wrote then
searched for the inputs. In the password run no inputs were played or entered by
a person; the any% run keeps Alyosha's inputs wherever ours are not faster.

## The password

`B9 H9 B7 B9 B7 B6 97 ©3 ©4 B2 91 B2 B1 C7`: each pair is a symbol and its place,
1 to 9, in the cell's 3x3 box.

## How the run works

| Frame | What |
|---|---|
| 849-918 | password typed |
| 997-1,262 | map: routes 1, 3, 7 and 11 walked over, route 13 chosen |
| 1,419-2,556 | route 13 |
| 2,812-5,064 | route 16 |
| 5,318-8,513 | base F, four minibosses |
| 8,735-8,956 | Cobra Commander |

1. **The password.** 14 cells hold weapon levels, energy and cleared stages; the
   last cell is both checksum and scrambling key. A search over all 256 keys found
   the one with the fewest presses: 35 taps in 70 frames.
2. **Why four stages are left.** The map always starts at its first place, and
   routes 13 to 16 are not stored. So no password opens base F or the Commander
   directly.
3. **Jump kicks.** Hawk walks at 1.25 pixels a frame and jump kicks at 2.0, so he
   kicks nearly everywhere.
4. **Minibosses.** Punches and kicks knock them back, and they can't be hurt until
   they land. Shots don't, so Hawk uses the laser, and Snake Eyes his third weapon
   and his dash.
5. **Saving bullets.** Ammunition carries over from stage to stage. The last
   miniboss is beaten bare-handed, which leaves 61 bullets for the Commander.
6. **Cobra Commander** has 127 hit points, and only shots fired from high up reach
   him. 61 bullets do 124 damage. Empty-handed, Snake Eyes' fists throw shots too,
   and two of those finish him.
7. **Frame 8,956, the last input.** The ending plays by itself and stops on "TO BE
   CONTINUED" at frame 17,208. Its staff list shows job titles without names: the
   game draws the names only on quest 2.

The stages were found by beam searches. That isn't a proof that nothing is faster.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** none that we know of with a password. The published run of the
whole game is [publication 3017](https://tasvideos.org/3017M) by Alyosha, 26,160
frames (7:15.28). It plays these last stages with Hawk alone and weaker weapons, so
this run does not replace it.

**Credit:** Alyosha's movie showed the way through routes 13 and 16 and base F. No
inputs were copied.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1. Let it run 8,300 frames past the end for the whole
ending · ROM: G.I. Joe: The Atlantis Factor (USA), SHA-1
AB57331556B5C5456C67A24A21DA91A6C1DECD73
