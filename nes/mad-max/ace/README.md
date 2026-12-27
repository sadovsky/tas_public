# Mad Max - ACE to the ending in 0:20.33 (1,222 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, no password | 0:20.33 | 1,222 | [mad-max-ace.bk2](mad-max-ace.bk2) |

**Category: any% with ACE (arbitrary code execution), no password.** Power-on
to the ending. The game is unmodified: no Game Genie, no memory edits.
Controller 1 only. **It holds opposite directions (Up+Down, with B) on two
frames,** 274 and 924 counting from 0, which a normal controller does not
allow. No Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **A mine beside the car.** Two sticks of dynamite hit the same barricade at
   the same moment. The map block changes one step too far and becomes a mine
   entrance.
2. **Shot 1.** The table for shooting directions has no entry for up and down
   together, and the game jumps into RAM, to the map pieces drawn last. As code
   they halve one byte three times. It is part of the map's address, so the
   mine is now drawn from RAM.
3. **Two crossbows.** Two bytes there look like crossbows with 48 rounds each.
   The boss takes 64 hits.
4. **Shot 2.** Max walks until three gunmen stand where the low bytes of their
   x positions read `4C AB FE`. The second Up+Down shot runs them: JMP $FEAB,
   two bytes before the start of the final battle.
5. **The final battle** is really fought. The normal ending follows.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input.

**Compared to:** [publication 2197M](https://tasvideos.org/2197M) by
Twisted_Eye, 47,390 frames, and our [any% run without ACE](../), 21,218 frames,
play the three stages; this is a different category.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Mad Max
(USA), SHA-1 998A7CD3140978FAD0E827C8543092CA705C1FC7 without the 16-byte
header, D7BC3DC0F95C9294C9D98BED070E942FE4246F2F with it. Playback works with
BizHawk's default settings; only to press the buttons live, Opposing directions
(in Config, Controllers) has to be set to **Allow**. **It needs BizHawk's
default memory at power-on.** This run fails in Mesen 2.1.1, also with that
memory pattern. An earlier version of it failed in FCEUmm and with other memory
contents; this one was not tried there. Without shot 1, or with one gunman
moved by a pixel, there is no ending. Not tested on a console.

**Credits:** Twisted_Eye, author of 2197M, noted that shooting with Up+Down
crashes the game.

**Video:** [Mad Max (NES): Three Gunmen Become Code - to the Ending in 20.33
Seconds with ACE](https://youtu.be/T_JKBtDYfZ0)
