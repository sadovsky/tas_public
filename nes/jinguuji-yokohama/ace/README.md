# Tantei Jinguuji Saburou: Yokohamakou Renzoku Satsujin Jiken (Famicom) - a ring outside the table, ending in 0:05.99 (360 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:05.99 | 360 | [jinguuji-yokohama-ace.bk2](jinguuji-yokohama-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the
closing sequence with one typed password. The game is unmodified: no Game
Genie, no memory edits. Controller 1 only. No opposite directions, no Reset and
no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is `MAXY UE-! ---- ---- / --A- ---- ---- ---- / ---- ----
   ---- ---- / ---- -X-*` (- is a place left blank). It holds the whole saved
   game, and the game checks one sum.
2. **A ring.** A blank place counts as 1, and that switches on a thing the game
   shows as "ring". Its command number is $50. The command table ends at $4F.
3. **Past the table.** The bytes behind the table are read as an address:
   $064C. The game never clears or writes that memory. The processor slides
   through whatever was there at power-on, up to the password.
4. **The program.** Letters of the password hold `4C 49 E8`: JMP $E849, the
   game's own way into its closing sequence.

**Timing:** power-on to the last input, counting from 1. The closing sequence
plays to END without input.

**Compared to:** an ordinary password from just before the finale, played out
quickly but not optimized, took 9,598 frames in our run.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Tantei
Jinguuji Saburou - Yokohamakou Renzoku Satsujin Jiken (Japan), SHA-1
784D6534D57AA7236E6194F0CB72DECFAF788DCB without the 16-byte header,
0FB2D1C2A355A3A14876FB4BCA477934A565BD6B with it. **It depends on the memory at
power-on** and fits the pattern BizHawk uses (four bytes of 00, four of FF,
repeated). In Mesen 2.1.1 the file works with that pattern and one empty frame
in front, not with memory all 00, all FF or random. A console is doubtful, and
we have not tried one. With a wrong last letter the password is refused; with
photos in place of the ring the ordinary photo menu opens.

**Credits:** We haven't found this elsewhere.

**Video:** [Jinguuji Saburou: Yokohama (Famicom): A Ring Outside the Table
Opens the Ending (ACE)](https://youtu.be/JGbH7wrEA9k)
