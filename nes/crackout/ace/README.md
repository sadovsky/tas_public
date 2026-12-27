# Crackout - a password that runs as code, ending in 0:47.71 (2,386 frames, PAL)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:47.71 | 2,386 | [crackout-ace.bk2](crackout-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password and the game's final code, without playing a round. The
game is unmodified: no Game Genie, no memory edits. Controller 1 only. No
opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `9M0DRDW664JJ3`** holds eight bytes. The game only checks
   that the leading six add up to the last two. The round is 153; an area has
   21 rounds, and the game does not check.
2. **Past the table.** The game looks up the kind of the round far behind the
   end of its list and jumps to $12F0, which is memory.
3. **The slide.** The processor crosses memory, mostly bytes that only skip
   ahead. On the way it runs the position of the hand on the password screen.
   That is why the hand has to stand on the right part of START.
4. **The program.** It reaches the password: `4C C0 CB`, JMP $CBC0, the game's
   own "area cleared" code.
5. **The final code.** The password also says that this was the last area, so
   the game asks for its final code. MERRYCHRISTMAS leads to WELL DONE, the
   cast and the staff roll.

**Timing:** power-on to the last input, counting from 1. PAL, 50.007 frames a
second. The ending follows without input.

**Compared to:** no other run of this kind that we know of. An ordinary
password for the last round reaches the same code screen after that round is
cleared; this one skips the playing.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Crackout
(Europe), SHA-1 ABA26002DFF0D265BC2AC27A2689924B4FE0ED81 without the 16-byte
header, 90C707FA69AD52AD173BB347B46CAB6E4D83E36A with it. In Mesen 2.1.1 (PAL)
the same inputs work, watched to the last picture. With memory filled with 00,
FF, 55 and a mixed pattern NesHawk behaves the same up to the start of the
ending. With one wrong letter (four tried) the password is refused; two
passwords that pass the check but hold another program give no ending. Not
tested on a console.

**Credits:** the final code MERRYCHRISTMAS has been known for a long time and
is on many cheat pages. We haven't found the password bug there.

**Video:** [Crackout (NES) ACE TAS: The Password Is a Program, Ending in 47.7
Seconds](https://youtu.be/OQU6l_YEOnc)
