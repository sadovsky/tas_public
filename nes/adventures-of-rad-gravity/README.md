# The Adventures of Rad Gravity - a password before the last two fights, ending in 5:00.36 (18,051 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password | 5:00.36 | 18,051 | [adventures-of-rad-gravity-password.bk2](adventures-of-rad-gravity-password.bk2) |

**Category: password.** Power-on to the ending with one typed password, then
the last two fights are played. No code from memory runs, and nothing glitches.
The game is unmodified: no Game Genie, no memory edits. Controller 1 only. No
opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the password format from the listing. Programs they wrote then built
the password and the inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `1$6R4K!CS530FV7N1GWS`** starts in chapter 4 at Telos with
   full energy and the needed items. It is protected by a checksum only, so
   chapter, place, energy and items are free choices.
2. **The computer of Telos.** Rad beams down, hits the pod seven times while
   its mouth is open and uses the item for it. The computer is beaten at frame
   12,582.
3. **Kakos.** The communicator leads to the asteroid, right at the fight. There
   is no gravity, and Rad moves only by the recoil of the gun. Kakos has to be
   hit six times by the rockets Kakos fires.
4. **The ending.** Rad touches the wreck on frame 18,051, and the ending runs
   to "The End".

**Timing:** power-on to the last input, counting from 1. The ending follows
without input. Not optimized.

**Compared to:** [publication 2850M](https://tasvideos.org/2850M) by Blublu and
Alyosha (16:45.69) plays the whole game without a password, a different
category. None of its inputs are used here.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Adventures
of Rad Gravity, The (USA), SHA-1 6E85261D5FE8484680DECD2D5EDC319465887D2A
without the 16-byte header, 2457E899AC869F204418AC4544DF3892C103AE5B with it.
In a second emulator core of ours the same input reaches the ending with memory
filled with 00, FF and 55. Not tested on a console.

**Credits:** other passwords for Telos and Kakos are in cheat lists, for example
`1$2N0K!C5530FWMX7$NS` for Telos
([Console Database](https://www.consoledatabase.com/cheats/nes/adventuresofradgravity/)).
We did not play them. We haven't found this one elsewhere. That is no proof
that it is unknown.
