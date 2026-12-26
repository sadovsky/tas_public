# Overlord – any% on the hardest enemy in 3:39.70 (13,204 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| any%, hardest enemy | 3:39.70 | 13,204 | [overlord.bk2](overlord.bk2) |

**Category: any%.** A new game against the hardest of the four enemies, from
power-on to the ending. No Reset, Game Genie, RAM edits or opposite directions.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the calendar, the flight and the battle work. Programs they wrote then
searched for the inputs. No inputs were played or entered by a person.

## How the run works

1. **One ship, one tank, one invasion.** The enemy falls when its home, planet
   32, is taken. The run buys Battle Cruiser A and one hover tank, flies past
   everything and invades. This plan is the published run's.
2. **Start+Left.** Pressing them together on the enemy menu starts the game
   with a short text instead of the long opening one. That saves about 850
   frames, and the cruiser leaves on day 2 instead of day 5.
3. **Waiting for the text.** A purchase asked for while a text is still being
   typed is lost, so each one waits for the text before it.
4. **The expensive ship.** Battle Cruiser B costs 20,000 credits instead of
   30,000, but its tank holds 850 units of fuel and planet 32 needs 1,550. The
   game refuses the launch.
5. **The flight takes 31 days, whatever you do.** A day is 354 frames
   (`Daily_Phase`, `$773b`), and the calendar stands still while the screen
   changes. So during the flight there is only one thing to gain: change
   screens as rarely as possible, on the frames where it stops the calendar
   least. The run presses nothing between frame 1,898 and frame 12,701.
6. **The battle.** Three buildings have 13, 8 and 8 hit points (`$73bf`,
   `$73df`, `$73ff`). Holding A fires as fast as tapping it. The path came from
   a search that kept hundreds of lines of play alive at a time.
7. **The last building is rammed.** Driving into a building destroys the tank,
   and a building with 5 hit points or fewer goes with it. That ought to lose
   the battle, since it is the only tank. But the game looks at the enemy's
   strength first (`0e:ab7b`), finds nothing left, and calls it a win.
8. **Frame 13,204, the last input:** the tank hits the last building. The planet
   changes hands on frame 13,324, and the ending follows by itself.

**Timing:** power-on to the last input (counting from 1), at 60.0988 frames a
second.

**Compared to:** [publication 4239M](https://tasvideos.org/4239M) by FatRatKnight
& link_7777, 3:57.41, 14,268 frames: 1,064 frames (17.70 s) faster. The
published movie does not keep in step on BizHawk 2.11.1, so it was timed on
2.4.2 and ours on 2.11.1: the same core, NesHawk, in different versions. There
its planet falls on frame 14,405, 1,081 frames later than ours.

**Credit:** the route idea is FatRatKnight's and link_7777's. All inputs are new.

**Verify it:** BizHawk 2.11.1 (checked with this file, through the ending),
**NesHawk core** (not the default quickerNES), default settings, power-on start,
controller 1 · ROM: Overlord (USA), SHA-1
3B19633726DD83F7290CFB4C140249BBF69E1FBE for the whole .nes file,
71EF9BC37658A99DCDB0EB5BF858ABC129351DC4 without its header · Movie file:
[overlord.bk2](overlord.bk2)
