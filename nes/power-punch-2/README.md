# Power Punch II - a password that skips all 13 fights, ending in 0:14.36 (863 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password | 0:14.36 | 863 | [power-punch-2-password.bk2](power-punch-2-password.bk2) |

**Category: password.** Power-on to the ending with one typed password. No code
from memory runs, and nothing glitches. The game is unmodified: no Game Genie,
no memory edits. Controller 1 only. No opposite directions, no Reset and no
sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format from the listing. Programs they wrote then built
the password and the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `BBTGHBBBBBBBBB`** says that the next opponent is number 14
   or higher. There are 13. The game checks a sum and that the number is from 1
   to 15.
2. **Four stages.** The game goes through its four stages and skips each one
   when the number is already past it. This number skips all four.
3. **The ending** comes next: the belt, the speech, the final record and the
   credits. The record shown, 9 - 3, also comes from the password.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input. The movie has two empty frames at the end. Not optimized to the
frame.

**Compared to:** [submission 7063](https://tasvideos.org/7063S) by DJ
Incendration (2021, rejected because passwords are not valid for that goal),
2,829 frames on FCEUX, types a password and then uses the known skip code
(A+B+Select+Start) to beat the game.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Power
Punch II (USA), SHA-1 EFBBADE43E5F820CC7E13FF70B25406856C5091F without the
16-byte header, AF17E140DA8A98693D66A3CC7A39D4C334D7FA0D with it. No other
emulator was tried with this password. Not tested on a console.

**Credits:** the published passwords we found go as far as the last fight. We
haven't found one that skips it elsewhere.
