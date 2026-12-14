# Palamedes – Tournament mode, 3 SET in 5:12.44 (18,777 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand how the dice for each set are dealt from the frame counter and how a hand of lines pushes rows onto the opponent's board. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

## How the run works

**The game.** Rows of six dice come down both boards on a timer. You hold a
die: **B** turns its face (1-6, then back to 1; `HeldDie_Face $0402`) and
**A** throws it up the column you stand in. It hits the *lowest* die there,
and if the faces match that die goes into your 6-slot hand line
(`Hand_P1 $04F8`). **Down** cashes the hand in. Three or more of a kind, a
run going up by one, a sum of 21 and three pairs each earn lines. The best
hand is 1-2-3-4-5-6, worth 5 lines: a run of 6 (4) plus the sum of 21 (1).
A set ends when any die reaches row 9 of a board (`Round_Loser $0646`).

**How a set is won.** Each line of a cashed hand clears our lowest row, one
every 16 frames. While lines are left, each clear also pushes a row onto the
CPU's board (`Board_P2 $04BC`). So a hand of n lines pushes at most n-1 rows,
and never more than the rows we have. That is why the run *holds* hands: a
1-2-3-4-5-6 is built, then Down waits until 4 or more of our rows have come
down, so every push lands. The CPU digs its column bottoms and cashes its own
hands, which clear its rows and push rows back at us
(`Hand_Lines_P2 $0587`). It acts every 32, 22, 16 and 12 frames in matches
1-4 (`Cpu_DelayTable`). Several late hands are cashed with our board 9 rows
deep, one row from losing. The search accepts any line that still wins.

**The dice are chosen by timing.** New dice come from a 16-bit shift
register (`Rng $0582/$0583`). It is reseeded from `FrameCounter $00` when
each set starts and moves only when a row is dealt. So the frame a set
starts fixes all of its dice: 256 possible sets per match. The run delays
the final Down of the set before (or, for the first set, the menu's last
Start) by 0-92 frames to pick the seed. For every match the agents measured
the set length for all 256 seeds with a beam search, and picked each seed
by "delay + set length". Picking the best set each time is also best
overall, because any later start can be reached from the earliest one by
waiting. Seeds used: 210, 74, 210, 210, 37, 80, 12, 35, with 3, 5, 13, 18,
77, 11, 92 and 0 frames of delay. Match 3's first set is the biggest win:
waiting 77 frames gets seed 37, which plays out in 1727 frames, against 2089
for the best seed earlier versions used.

**Why the input looks the way it does.** Within a set the planner works on
decision points (a row arrives, a payout ends) with four moves: wait, build
a hand and cash it, build a hand and hold it, or cash a held hand. Each
candidate is played out on the emulator and ranked by an optimistic
finish-time estimate. Building a hand is driven frame by frame: walk with
Left/Right at 2 pixels a frame (columns are 16 apart), press B on every
other frame (it must be let go between presses) to turn the die on the way,
and press A on the first frame we are under the column with the right face
and no die in flight. While a hand pays out (`Hand_Lines $0586` nonzero) we
cannot move and rows stop, so nothing is pressed. The long idle stretches
are waits for the row timer (`Rows_Timer $0580`, `Rows_Period $0581`: the
first row 128 frames in, then faster), and the waits between sets (326
frames) and matches (669, the bracket screen) are fixed.

**Last set.** Timing stops at the last input, so in the final set lines are
ranked by their last Down, not by the CPU's top-out (here 62 frames later).
Then a local search went over the set's input as runs of identical pads. It
tried deleting or shortening each run and kept a cut only if the set was
still won with an earlier last input. It removed 6 idle frames from the wait
before the final hand.

**What doesn't matter.** The bracket (opponent order) is shuffled from the
frame counter too. But every CPU opponent runs the same code; only its
sprites differ, and its speed depends on the match. The HOT-B logo, the
menus and the between-set screens can't be skipped by any button.

**Timing:** power-on to the last input; the champion screen follows.

**Compared to:** [TASVideos submission #5104](https://tasvideos.org/5104S) (rejected, 2016), 6:26.56 (23,232 frames): 4,455 frames faster.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Palamedes (USA), SHA-1 B0279F1EA509BF57FE641D33E071330D0794075F (as BizHawk shows it) ·
Movie file: [palamedes-tournament.bk2](palamedes-tournament.bk2)
