# Superman – the whole game in 20:40.26, password run in 0:52.63

Tool-assisted speedruns made by AI agents (Claude) under human direction.

| Run | Category | Time | Frames |
|---|---|---|---|
| [The whole game](superman-anypercent.bk2) | any%, no password | 20:40.26 | 74,538 |
| [Last chapter](superman-password.bk2) | password | 0:52.63 | 3,163 |

A third run starts the ending with a password that runs as code, in 0:44.04
(2,647 frames): [ace/](ace/).

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the story flags, flights, item drops and passwords work. Programs they
wrote searched for the walks and the fights. No inputs were played or entered by
a person.

# The whole game in 20:40.26 (74,538 frames)

**Category: any%.** Power-on to the last hit on General Zod, from Start on the
title screen, controller 1 only. No password, Reset, Game Genie, RAM edits,
emulator tricks or opposite directions.

| Chapter | Starts at | What happens |
|---|---|---|
| 1 | 167 | one flight to the theater, a capsule for more flight power, the boss |
| 2 | 6,210 | three rooms to clear, two messages, the boss |
| 3 | 21,678 | the professor in the sewers, the computer, the boss |
| 4 | 39,944 | three fire beasts, a deliberate death, Lex Luthor |
| 5 | 63,854 | the hiding place, a deliberate death, the statue and Zod |

This is the second version, 4,382 frames (73 seconds) faster than our first (21:53.17).

## How the run works

1. **The story is a chain.** 20 event flags decide who stands in a room. No door
   checks them, but the next person or enemy only appears after the last one.
2. **Flights** take about 585 frames whatever the distance. They cost 8 points of
   flight power for every place on offer: 16 with 48 to 95 points, 48 with more.
3. **Refills pay for flights.** What a beaten enemy drops depends on the frame
   counter at the last blow, so the blow is timed. Walking back into a cleared
   room brings ordinary enemies that can drop more.
4. **The ladder glide (glitch).** Run over a ladder, tap Up or Down for one step
   and let go. The game now treats Superman as standing on a ladder while he
   slides on: no gravity, no knockback, and in the sewers almost twice the speed.
5. **Over the water (glitch).** Lex Luthor stands behind water, and the normal
   way around leads through three more tunnels. Superman glides from a ladder
   over the water of the first of them and holds Down. Falling can't kill him on a
   ladder, so he sinks. His height is one byte: it passes 255 and starts again at
   0, and he is above the ceiling. He runs back across the status bar and drops
   onto the ladder that leads to Lex.
6. **Energy.** Under 32 points Superman turns back into the slower Clark, so
   fights are planned to end above that.
7. **Two deliberate deaths.** Continue keeps the story, fills every bar and starts
   at the Daily Planet, so dying is a free trip home. Waiting to die costs about
   25 frames for each point of energy, so in chapter 4 he runs into enemies on the
   way instead of avoiding them. In chapter 5 he glides over a pit and drops in.
8. **The statue.** Three bosses in a row, the last of them General Zod: 255 hit
   points, nine punches, 202 frames after Superman walks in.
9. **Frame 74,538, the last input:** the ninth punch. The ending plays by itself.

The walks and fights are the best the searches found, not proven minimums.

**Timing:** power-on to the last input (counting from 1).

**Credit:** runners on speedrun.com had mentioned a water glitch or a ladder jump
on the way to Lex: JoshKeys, JSR_, StTommyBoy and Drumboardist. That was the lead.
None of the texts we could read say how it is done, so ours was worked out from the
game's code and may differ from theirs. No inputs were taken from anyone's run.

## Compared to the real-time record

**A faster TAS by someone else exists:** a
[TAS of the Japanese version](https://www.youtube.com/watch?v=2TOsL6bxG5E) takes
20:25.17 by its title, 15 seconds less than ours. The video doesn't name the
author. It passes a screen with letters to pick right after the start, then plays
from the first city, and we don't know how it was timed.

TASVideos lists no movie for this game. The best any% run on speedrun.com is
[22:15 by JSR_](https://www.speedrun.com/superman_nes/runs/m3nedjdy) (read
2026-12-16). It is a different kind of run: a person played it live, in one go.

| | JSR_ | This run |
|---|---|---|
| Version | Japanese cartridge version | US version |
| Played on | console | emulator |
| Time by the board's rule (Start to the last hit on Zod) | 22:15.967 | 20:39.33 |

The two versions may differ in speed, which we haven't tested, so this is not a
claim to a record on that board.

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
