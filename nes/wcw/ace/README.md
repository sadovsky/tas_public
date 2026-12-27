# WCW World Championship Wrestling - a win record that runs as code, credits in 0:46.12 (2,772 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:46.12 | 2,772 | [wcw-ace.bk2](wcw-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the
credits with a password and one won match. The game is unmodified: no Game
Genie, no memory edits. Two controllers. No opposite directions, no Reset and
no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `D0NQ B02Z /7KM`** says 245 wins in 35 matches and names an
   opponent who does not exist. The game checks that the letters fit together,
   not that the record makes sense.
2. **One real win,** by pin. The broken opponent is much weaker than the real
   ones. Now the record says 246 wins.
3. **Past the list.** After a win the game looks up what comes next in a list
   with 26 entries. Entry 246 leads into memory, where most bytes are 00 and
   only skip ahead.
4. **The record as code.** 76 losses, 226 draws and a 0 are `4C E2 00`: JMP
   $00E2. The game goes around in a loop through the bytes of both controllers.
5. **The program.** Every press is a new instruction. In 23 frames they store
   the bytes 6D and D3. Then Select+Start+Left on controller 2 is 4C, and `4C
   6D D3` is JMP $D36D, the credits.

**Timing:** power-on to the last input, counting from 1. The credits follow
without input.

**Compared to:** a password for 22 wins and one won match reach the same
credits without ACE. In our run with the same opponent they start after 80.7
seconds; about 30 of those seconds are the champion and belt screens, which
this run skips. We have not found this ACE elsewhere.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: WCW World
Championship Wrestling (USA), SHA-1 89C49A4F8D0FA4C970EC096147932839771B0427
without the 16-byte header, 1B6C051BE8F53FF61DDAB686D4AED3CD32901C3E with it.
**It needs the memory pattern BizHawk uses at power-on** (four bytes of 00,
four of FF, repeated). With that pattern the same buttons also work in FCEUmm
one or two frames later, and in Mesen 2.1.1 one frame later only; with memory
full of zeros the program fails. With one wrong letter the password is refused;
without the button program the game stays on the result board. Not tested on a
console.

**Video:** [WCW Wrestling (NES): 246 Wins in 36 Matches Break the Game and
Start the Credits (ACE)](https://youtu.be/I5b8Y2hKINc)
