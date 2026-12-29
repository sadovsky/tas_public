# Rambo - a mission code that runs as a program, ending in 0:07.85 (472 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:07.85 | 472 | [rambo-ace.bk2](rambo-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed mission code. The game is unmodified: no Game Genie, no memory
edits. Controller 1 only. No opposite directions, no Reset and no sub-frame
input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The missing check.** The game compares one sum. The first byte of the code
   is the number of the scene, and it is used as it is.
2. **The code `cqqK KT99 GHAS aXWW mnmm`** says scene $FC. Scenes end at $B1,
   so the game reads the address of a script past the end of its table and gets
   the typed bytes.
3. **A script, then a program.** The script writes the byte 6C to $01A5 and
   calls command 79. The game has 42; number 79 leads to $01A5, where `6C 00
   00` is JMP ($0000). That lands in the game's own change of area, which takes
   the next typed byte as the scene: the ending.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input.

**Compared to:** [publication 4216M](https://tasvideos.org/4216M) by Memory and
dave_dfwm (16:38) plays the whole game and reaches the same ending scene. The
program is not needed for the ending: the code `049`, then END, names the
ending scene and took 392 frames (6.52 seconds) in our run,
without ACE.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Rambo
(USA), SHA-1 C84D7288FF5578850456AE0F50AAFD2167A79798 without the 16-byte
header, 7E98BB35E267FF8C7BACE94CE650EF8CA6AA1615 with it. The same buttons also
work in FCEUmm and Mesen 2.1.1. With one wrong character the game says Code Error.
Not tested on a console.

**Credits:** code execution with a mission code of this game was published before
ours: [nes-rambo-ace](https://github.com/FinleyTegu/nes-rambo-ace) by FinleyTegu
(October 2026) uses another code to load a scene of its own through the
controller. Codes for the ending were known, too: a full one is on
[Console Database](https://www.consoledatabase.com/cheats/nes/rambo/), and a
[video by Old School Gaming & Entertainment for Adults](https://www.youtube.com/watch?v=HAWsNNFZuDo)
(2023) shows two, found by trying words. We haven't found the code 049 or a
program that starts the ending elsewhere.

**Video:** [Beating Rambo in 6.5 Seconds With a 3-Character Code, Then Again
With a Program (ACE, NES)](https://youtu.be/HwCvIGyOQN8)
