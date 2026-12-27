# Snake's Revenge - a password that runs as code, ending in 0:08.52 (512 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:08.52 | 512 | [snakes-revenge-ace.bk2](snakes-revenge-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `?000 9‼PN NBQR RTGD RVVT TRR· 8777 54`** (‼ is one key) says
   area 40 and rank 253. Real areas go from 0 to 10 and ranks from 0 to 5. The
   game checks that the letters fit together, not the values.
2. **An enemy without a handler.** The enemy list of area 40 brings in type
   $60. The game finds no real handler for it and jumps into RAM. Most bytes
   there are 00 and only skip ahead.
3. **What the processor meets.** The ammunition reads as a call that steps over
   a byte which would stop it. Rank points and key cards take a return address
   off the stack.
4. **The program.** Then come typed bytes: `A2 11 86 18`, which put $11 into
   the game mode. That is the ending. A counter that has stopped at $60 is the
   RTS back to the game.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input.

**Compared to:** [publication 1171M](https://tasvideos.org/1171M) by Dammit
(31:36.79) plays the whole game, a different category. We have not found this
password elsewhere.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Snake's
Revenge (USA), SHA-1 1B2F59243D2B076369DE163D2A52E7077166CD9E without the
16-byte header, 49F1369C0E3926DA1AE4EF9BAA6C41F8C649B893 with it. The same
buttons also reach the end of the staff roll in Mesen 0.9.9, and in FCEUmm with
one empty frame added at the start. With one wrong letter the password is
refused; without END there is no ending. Not tested on a console.

**Video:** [Beating Snake's Revenge in 8.5 Seconds: This Password Is a Program
(ACE, NES)](https://youtu.be/B1CGtUWZRYY)
