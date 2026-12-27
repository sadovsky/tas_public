# Dr. Chaos - a password that runs as code, ending in 0:08.55 (514 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:08.55 | 514 | [dr-chaos-ace.bk2](dr-chaos-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password is `WWWWW0144667BBBBAB`.** The game checks one sum. It does
   not check whether the warp zone in the password exists. This one says zone
   11, in the boss's room; the game has zones 0 to 10.
2. **Past the table.** Each frame of a boss room looks up the zone in a table
   of 11 addresses. Entry 11 is the code behind the table, `A6 55`, so the game
   jumps to $55A6.
3. **Nothing there.** The cartridge has nothing at that address. The processor
   reads what is left on the data lines, and that ends in a BRK, a software
   interrupt.
4. **The password as code.** The interrupt vector points at $0700 in RAM, and
   the password has put health and ammunition there: `20 C4 C8`, which is JSR
   $C8C4. That is inside the game's own way to its ending.
5. **The ending.** The victory flash plays for about 28 seconds, then the house
   and the text appear.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input.

**Compared to:** no other run of this kind that we know of.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Dr. Chaos
(USA), SHA-1 C49A237305362970FFB6FCB858CEECFDD4FA9ECB without the 16-byte
header, CE489CF4D432FDA3C345C0735EC4D550959296BD with it. The same buttons also
reach the ending in FCEUmm, Mesen 2.1.1, Nestopia and QuickNES. With one wrong
letter the password is refused; with one byte of the code changed it is
accepted and there is no ending. Not tested on a console. A flash cart may
answer at the empty addresses and behave differently.

**Video:** [Dr. Chaos (NES): This Password Is Code That Runs the Ending
(ACE)](https://youtu.be/sV-Gs91oQfM)
