# The Last Ninja – password run in 0:33.18 (1,994 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: password.** Power-on to the ending, using the game's own "secret
code" entry to start at the last level, The Final Battle. No Game Genie, RAM
edits or emulator tricks. TASVideos publishes the whole game without codes;
this run is a separate category.

**Note on the password:** `00000000000H241` is built from the game's checksum,
not earned in play. It holds 14 lives, and the game never gives more than 9, so
normal play can't print it.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out how codes are built and checked. Programs they wrote searched every
code for the fastest one to type, and then the route and the fight. No inputs
were played or entered by a person.

## How the run works

1. **Title and code:** frame 591 is the first that takes Start. The code gives
   level 5, three shurikens, the map and the safe's passcode, 1111. Most of its
   characters are 0, which are already there.
2. **First room:** two short side steps get past the guard without a hit.
3. **The safe:** B opens the keypad, 1-1-1-1 opens the safe, and B takes the
   orb. That brings out Kunitoki.
4. **The fight:** Kunitoki has to fall inside the pentagram. He follows the
   ninja, so the ninja walks around its corner and throws one shuriken as he
   steps inside. It takes all 36 of his health.
5. **The candles:** all five are lit before he recovers.
6. **Frame 1,994, the last input:** B puts the orb back in the safe. The whole
   ending then plays by itself, up to a screen showing the code again.

Why three shurikens: a code with only one is 5 frames faster to type, but
throwing the last shuriken costs 13 frames more.

The rooms and the fight are the best the searches found, not proven minimums.

**Timing:** power-on to the last input (frame 1,994, counting from 1).

**Compared to:** [publication 4761](https://tasvideos.org/4761M) by
ShesChardcore plays the whole game in 7:55.67; this run does not replace it.
For the last level alone, from the first room loading to the last input, that
run is faster: 1,130 frames against our 1,152. It arrives with the lit bottle
already selected, which no password can give; selecting the shurikens costs us
about 20 frames. None of its inputs are used.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controller 1 · ROM: The Last Ninja
(USA), SHA-1 01EA132A014B655DFD0EF67DA8629CEC3A28EBA1 (as BizHawk shows it) ·
Movie file: [last-ninja-password.bk2](last-ninja-password.bk2)
