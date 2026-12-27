# Superman - a password that runs as code, ending in 0:44.04 (2,647 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:44.04 | 2,647 | [superman-ace.bk2](superman-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. General Zod is not fought. The game is unmodified: no
Game Genie, no memory edits. Controller 1 only. No opposite directions, no
Reset and no sub-frame input. Our other runs of this game, the whole game and
an ordinary password, are [in the folder above](../).

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is `VWM VZQ ZNUR` and `.PP PYX X.R.` The game checks only a
   sum. It accepts chapter number 5; the chapters are 0 to 4.
2. **Past the table.** The game looks for the list of events of that chapter
   behind the end of its table, and takes its own code for the list. So actors
   of kinds that do not exist stand on the street.
3. **The jump.** Such an actor has a behavior number past the end of another
   table, and the game jumps to $058C, which is memory.
4. **The slide.** The way from there leads mostly over zeros. A 00 is the
   instruction BRK, which in this game only skips two bytes.
5. **The spark.** The bytes of the last hit spark lie on that way, and an
   ordinary spark ends the slide too early. So the run goes into a building and
   fires, and the last spark leaves `01 CE 48`, which does no harm.
6. **The program.** The slide ends in the six power gauges at $05C0, which come
   from the password. It holds `A9 33 4C 5B E2`, and using two powers turns
   that into `A9 23 4C 3B E2`. `4C 3B E2` is JMP $E23B, the place where the
   game starts its ending.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input: Superman and the crystal in space, the thanks of the Statue of
Liberty, and the title.

**Compared to:** our run with an [ordinary password](../) plays the last
chapter and beats General Zod in 0:52.63 (3,163 frames). TASVideos lists no
movie for this game.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Superman
(USA), by Kemco, SHA-1 75E2F1D11AF7D3241610DB918291D06F2A4D09DC without the
16-byte header, 5F5D76056BC45A0234D155E53A10D4ACE546B35F with it. In Mesen
2.1.1 it works as recorded, with the memory all 00, all FF and random at
power-on. With one empty frame in front it fails there, with two it works
(tried with memory all 00). With any one of the three B presses left out, or
with one byte of the jump changed in memory, there is no ending (tested in our
search emulator). Not tested on a console.

**Credits:** an earlier session of ours found the jump and the way over the
spark, with a run of 5,611 frames. We haven't found this elsewhere (two web
searches).

**Video:** [Superman (NES) ACE TAS: His Power Gauges Run as Code and Start the
Ending in 44 Seconds](https://youtu.be/2K5k80-naBc)
