# Little Ninja Brothers - two controllers write a jump, ending in 0:42.20 (2,536 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE, two controllers | 0:42.20 | 2,536 | [little-ninja-brothers-ace.bk2](little-ninja-brothers-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. The game is unmodified: no Game Genie, no memory
edits. Two controllers. **Controller 2 holds opposite directions (Up+Down) on
one frame,** which a normal controller does not allow. No Reset and no
sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `BBKSJJ J+33`** only says where the brothers are: place $E5.
   The last real place is $D1, and the game does not check.
2. **An object that does not exist.** The game reads wrong data, finds an
   object of an unknown type and jumps to $7520.
3. **Nothing there.** The cartridge has nothing at that address. The processor
   reads what is left on the data lines, slides to $8000 and gets back into the
   game.
4. **Another wrong object** sends it to $0010, where the game keeps its
   variables. They now run as code.
5. **The buttons.** Among them are the bytes of the controllers. Counting from
   0: on frame 961 controller 2 holds Down+Right; on frame 962 controller 1
   holds Select+Start+Left and controller 2 holds A+Select+Up+Down. Together
   that is `4C 35 A0`, JMP $A035, which starts the scene of the ending.
6. **The text** takes 18 presses of A.

**Timing:** power-on to the last input, counting from 1. After it the closing
scenes run for about 85 seconds up to END.

**Compared to:** the developer password ENDING plays the same ending without a
glitch and is faster: [our run](../) takes 2,410 frames. [Publication
6275M](https://tasvideos.org/6275M) by Acmlm (33:24.55) plays the whole game.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Little
Ninja Brothers (USA), SHA-1 153BAF5815CE17E6D094D59246844078E6D49C9A without
the 16-byte header, 53F4950ED5723214184D9C706651C2BD1BAC5B8F with it. Playback
works with BizHawk's default settings; only to press the buttons live, Opposing
directions (in Config, Controllers) has to be set to **Allow**. **It does not
work in Mesen 2.1.1** (tested with an earlier, slower version of the same
trick): the two emulators have a different last byte on the data lines. It
depends on that byte, so a console may differ too. Without the buttons on the
two frames, with only one of the controllers, or with both frames one early or
late, there is no ending. Not tested on a console.

**Credits:** the word ENDING was known before (nesworld.com lists it). We
haven't found the code execution elsewhere.

**Video:** [Little Ninja Brothers (NES) ACE TAS: Two Controllers Write a
Program, Ending in 42.2 Seconds](https://youtu.be/LtTc4HOq99M)
