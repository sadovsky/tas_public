# BreakThru – pacifist in 6:35.98 (23,798 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| pacifist | 6:35.98 | 23,798 | [breakthru-pacifist.bk2](breakthru-pacifist.bk2) |

**This is not the fastest run of the game.** It is 20 frames (0.33 s)
**slower** than the published [2789M](https://tasvideos.org/2789M) by MESHUGGAH
(6:35.65, 23,778 frames), which shoots its way through and destroys 378
targets. This run destroys none. Both times count from power-on to the last
input.

**Category: pacifist.** All five stages, one player, no codes, and nothing is
destroyed: no soldier, vehicle, boat, gun or barrel, neither by a shot nor by
touch. The fire button is never pressed, no life is lost, and the score is
000000 from the start to the end. No Reset, Game Genie, RAM edits or opposite
directions.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read what destroys a target and what ends a stage. Programs they wrote then
searched for the inputs, stage by stage, on the quickerNES core's code. No
inputs were played or entered by a person.

## How the run works

1. **Nothing has to be destroyed.** A stage ends when the road has scrolled far
   enough (`Map_Screen` reaches `Stage_LengthTable`). There is no boss, and
   nothing blocks the road until it is shot.
2. **Speed is a matter of place.** The road scrolls by 1, 2 or 3 pixels a frame,
   depending only on how far right the jeep is (`Player_X`, `$b9`; 3 from `$55`
   on). The jeep stays at the right limit, `$5f`, and steers up and down.
3. **Steering past everything.** The jeep would destroy soldiers, small
   vehicles, launchers, boats and barrels just by touching them, and mines,
   rocks, trucks, tanks and helicopters destroy the jeep. So the line has to
   miss both kinds, and the enemy shots.
4. **The jump is a shield.** In the air only pick-ups touch the jeep. But while
   it lands it drifts back 24 pixels and the road slows down, which costs about
   9 frames however long the jump is. The run jumps 23 times: 3, 9, 3, 1 and 7
   times in the five stages, over holes, walls and traffic.
5. **Below the road.** In stage 1 a slope pushes the jeep past the lower limit
   of the steering (Y `$d6`), down to Y 241. It drives on there around screens
   7 and 27 (frames 1,023 and 2,686), out of the way.
6. **The price of peace is slowdown.** Everything left alive takes processor
   time. When a crowd is on the screen the console does not finish some frames
   in time and the road stands still for them. The published run clears those
   crowds with its gun.
7. **The search.** The road alone can be solved exactly, which gives the least
   possible frames for each stage without any traffic. The search kept hundreds
   of lines at a time and ranked them by the exact frames still to go. Enemy
   fire depends on leftover processor time, so each stage was searched from the
   real end of the one before.
8. **Frame 23,798, the last input:** the jump over the last gap across the whole
   road of stage 5. The jeep then rolls to the end by itself (frame 24,455).
   "CONGRATULATIONS" follows, and the recovered aircraft takes off.

**How kills were counted:** by a program over every frame of the run, in two
ways: each rise of the score (every way to destroy a target adds points), and
each object that turns into an explosion or a wreck. Both give 0. As a test the
same run was played with the fire button tapped: the counters then gave 60 and
30. The published run was counted by the score: 381 rises, 3 of them pick-ups.

| Stage | This run | 2789M | Least possible without traffic | Targets destroyed, this run / 2789M |
|---|---|---|---|---|
| 1 Mountain | 2,490 | 2,497 | 2,487 | 0 / 54 |
| 2 Bridges | 5,454 | 5,446 | 5,443 | 0 / 51 |
| 3 Prairie | 3,257 | 3,256 | 3,256 | 0 / 66 |
| 4 City | 4,177 | 4,177 | 4,177 | 0 / 80 |
| 5 Aircraft, to the last input | 4,971 | 4,956 | 4,952 | 0 / 127 (to the stage end) |

Of the 20 frames, 5 are lost before stage 5 starts, 9 by one more jump in stage
5 (screen 34, past traffic that 2789M shoots), and 5 by slowdown on its screen
17. Wider searches found nothing better at those two places, which is no proof
that nothing exists.

**Timing:** power-on to the last input (counting from 1), at 60.0988 frames a
second. To the end of the last stage it is 24,455 frames against 24,433.

**Compared to:** [publication 2789M](https://tasvideos.org/2789M) by MESHUGGAH,
6:35.65, 23,778 frames, made on FCEUX.

**Credit:** none of MESHUGGAH's inputs are used. The run's stage times were our
targets, and its last jump showed where the last input can be.

**Verify it:** BizHawk 2.11.1 (checked with this file, through the ending),
quickerNES core (its default NES core), default settings, power-on start,
controller 1 · ROM: BreakThru (USA), SHA-1
2AC8BC78031EF613AA2D2E0E7968B34EA7E3398E (as BizHawk shows it) · Movie file:
[breakthru-pacifist.bk2](breakthru-pacifist.bk2)
