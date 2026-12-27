# Rackets & Rivals - three controllers held as code, ending in 0:19.00 (950 frames, PAL)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE, four controllers | 0:19.00 | 950 | [rackets-rivals-ace.bk2](rackets-rivals-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password. The game is unmodified: no Game Genie, no memory
edits. **It needs four controllers (a Four Score) and holds opposite directions
(Up+Down) on two of them for one frame,** which a normal controller does not
allow. No Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password** is `NLJRRB%` and a mirrored C. It puts a computer player on
   side 4 of the court in the last match. The sides are 0 to 3, and the game
   does not check.
2. **Nobody serves.** The game looks for the player who serves, runs past the
   last one and stops somewhere in the memory of the sound program.
3. **A name that is no name.** It wants to show the name of that player. What
   it finds is a long piece of the ROM, and it is copied into memory without a
   limit, over the stack.
4. **The slide.** The next return goes to $27FF. The processor runs through the
   registers of the picture chip, then over zeros in memory.
5. **The controllers.** At the end of the slide the game keeps the buttons of
   the four controllers side by side. For one frame, 855, controllers 2, 3 and
   4 hold `4C DC E6`: JMP $E6DC, the game's own code for a won match. The
   password says that this was the last match, so the ending plays.

**Timing:** power-on to the last input, counting from 1. PAL, 50.007 frames a
second. The inputs after frame 855 turn the pages of the ending. It stays on
the picture of the villa.

**Compared to:** no other run of this kind that we know of.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Rackets &
Rivals (Europe), SHA-1 3F2AE24C129EE19A50248F85111B513B9C7A402B without the
16-byte header, 327D7E9683C1CFD287C6411041E0046FFC08EB0C with it. Playback
works with BizHawk's default settings; only to press the buttons live, Opposing
directions (in Config, Controllers) has to be set to **Allow**. With memory
filled with 00, FF, 55 and a mixed pattern the last picture is the same in
NesHawk. **It does not work in Mesen 2.1.1:** the two emulators disagree when
the registers of the picture chip run as code, so what a console does is
unknown. Without the controllers on that one frame, with one button changed on
any of the three, or with Start one frame early or late, our jump does not run.
Not tested on a console.

**Credits:** We haven't found this elsewhere.

**Video:** [Rackets & Rivals (NES) ACE TAS: Four Controllers Write a Program,
Ending in 19.0 Seconds](https://youtu.be/8ycaxVuXRYg)
