# Superman – the whole game in 21:53.17, password run in 0:52.63

Tool-assisted speedruns made by AI agents (Claude) under human direction.

| Run | Category | Time | Frames |
|---|---|---|---|
| [The whole game](superman-anypercent.bk2) | any%, no password | 21:53.17 | 78,920 |
| [Last chapter](superman-password.bk2) | password | 0:52.63 | 3,163 |

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the story flags, flights, item drops and passwords work. Programs they
wrote searched for the walks and the fights. No inputs were played or entered by
a person.

# The whole game in 21:53.17 (78,920 frames)

**Category: any%.** Power-on to the last hit on General Zod, from Start on the
title screen, controller 1 only. No password, Reset, Game Genie, RAM edits,
emulator tricks or opposite directions.

| Chapter | Starts at | What happens |
|---|---|---|
| 1 | 167 | one flight to the theatre, a capsule for more flight power, the boss |
| 2 | 6,519 | three rooms to clear, two messages, the boss |
| 3 | 22,517 | the professor in the sewers, the computer, the boss |
| 4 | 41,909 | three fire beasts, a deliberate death, Lex Luthor |
| 5 | 67,405 | the hiding place, a deliberate death, the statue and Zod |

## How the run works

1. **The story is a chain.** 20 event flags decide who stands in a room. No door
   checks them, but the next person or enemy only appears after the last one.
2. **Flights** take about 585 frames whatever the distance. They cost 8 points of
   flight power for every place on offer: 16 with 48 to 95 points, 48 with more.
3. **Refills pay for flights.** What a beaten enemy drops depends on the frame
   counter at the last blow, so the blow is timed. Walking back into a cleared
   room brings ordinary enemies that can drop more.
4. **Hidden spots.** 32 places in each chapter drop an item when walked over. The
   game checks only area and column, so spots meant for the street also work
   inside rooms.
5. **Energy.** Under 32 points Superman turns back into Clark. The boss of chapter
   2 falls with exactly 32 left.
6. **Two deliberate deaths.** Continue keeps the story, fills every bar and starts
   at the Daily Planet, so dying is a free trip home. The one in chapter 4 is the
   slowest part of the run: weak enemies take 4 points at a time, 1,744 frames in
   all.
7. **The statue.** Three bosses in a row, the last of them General Zod: 255 hit
   points, nine punches, 228 frames after Superman walks in.
8. **Frame 78,920, the last input:** the ninth punch. The ending plays by itself.

The walks and fights are the best the searches found, not proven minimums. The
boss of chapter 1 can fall 134 frames sooner, but using that would mean searching
chapters 2 to 5 again.

**Timing:** power-on to the last input (counting from 1).

## Compared to the real-time record

TASVideos lists no movie for this game. The best any% run on speedrun.com is
[22:15 by JSR_](https://www.speedrun.com/superman_nes/runs/m3nedjdy) (read
2026-12-16). It is a different kind of run: a person played it live, in one go.

| | JSR_ | This run |
|---|---|---|
| Version | Japanese cartridge version | US version |
| Played on | console | emulator |
| Time by the board's rule (Start to the last hit on Zod) | 22:15.967 | 21:52.24 |

The two versions may differ in speed, which we haven't tested, so this is not a
claim to a record on that board. No inputs or route ideas were taken from JSR_
or other runners.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Superman (USA),
SHA-1 02C305B3F85DA35B4C15953D29A4D258B3F96222 (as BizHawk shows it) · Movie
file: [superman-anypercent.bk2](superman-anypercent.bk2)

# The password run in 0:52.63 (3,163 frames)

**Category: password.** The run types a password that starts the last chapter.
Controller 1 only, with no Game Genie, RAM edits or emulator tricks. The
password is built from the game's checksum rule: the game accepts it but can't
print it, because its power levels never occur in play. TASVideos does not
accept this category for publication.

## How the run works

1. **The password, `EDD DOX NNX NWZ QQ'`:** 37 frames of typing. It starts
   chapter 5, the last one, with just enough flight power for two flights.
2. **The phone booth:** Clark walks to the nearest spot where he can change into
   Superman.
3. **Two flights:** the statue isn't on the first street's list. The first
   flight goes to a place that does offer it.
4. **Two missing bosses:** the password's story flags say the first two statue
   bosses are done, so they never appear. General Zod still does.
5. **General Zod:** 255 hit points, 31 a punch, nine punches. The game has no
   random numbers: his moves follow a counter that earlier enemies also move on,
   so the rooms before him decide how he fights.
6. **Frame 3,163, the last input:** the ninth punch. The ending plays by itself.

The street, the statue rooms and the fight are the best the searches found, not
proven minimums.

**Timing:** power-on to the last input (counting from 1).

**Compared to:** TASVideos lists no movie for this game. The whole game is played
in the any% run above, which is a different category.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: Superman (USA),
SHA-1 02C305B3F85DA35B4C15953D29A4D258B3F96222 (as BizHawk shows it) ·
Movie file: [superman-password.bk2](superman-password.bk2)
