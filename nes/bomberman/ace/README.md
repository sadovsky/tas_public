# Bomberman - three bombs that run as code, ending in 0:16.84 (1,012 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE | 0:16.84 | 1,012 | [bomberman-ace.bk2](bomberman-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with a password and a few seconds of play. The game is unmodified: no Game
Genie, no memory edits. Controller 1 only. No opposite directions, no Reset and
no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `OBNAPPPAANOAAAPABPPA`** starts stage 94 with seven bombs and
   the remote control. The game has 50 stages and does not check the number.
2. **A monster that does not exist.** When the exit is bombed, the game
   releases monsters of a type it reads past the end of a table: $5D. It knows
   types 1 to 11.
3. **Into the list of bombs.** For type $5D the game jumps to $03B1 in RAM,
   where it keeps its bombs. Most bytes there are 00 and only skip ahead.
4. **Three clocks.** The game counts the frames since each bomb was placed.
   Three bombs were placed 76, 108 and 133 frames earlier, so their clocks read
   `4C 6C 85`: JMP $856C, which is the ending on this cartridge.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input.

**Compared to:** no earlier jump to the ending like this one that we know of.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Bomberman
(USA), SHA-1 D2BF7BD570430902114F1E3393F1FEB8B1C76E4D without the 16-byte
header, 12531701E633D2196C9A15F944B101A8205248E4 with it. In FCEUmm and Mesen a
script played the same route with the buttons retimed for each emulator, and
the ending came there too; the movie file itself is for BizHawk. With one bomb
a frame late, or one of the three left out, there is no ending. Not tested on a
console.

**Credits:** glitch stages past 50 by password have been known for a long time
(Bomberpedia, GameFAQs), and Japanese players noticed that bombing the exit or
the power-up there freezes the game (pidlio.com). That the password has no
range check is also written down by
[maxxthunder](https://github.com/maxxthunder/bomberman). Names of memory
addresses: [picosonic's
disassembly](https://github.com/picosonic/bomberman-nes).

**Video:** [Bomberman (NES): Three Bombs Become Code on a Stage That Doesn't
Exist - Ending in 17 Seconds (ACE)](https://youtu.be/2AESfkRZ8QY)
