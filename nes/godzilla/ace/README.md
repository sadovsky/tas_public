# Godzilla: Monster of Monsters! - password + ACE showcase, playing as Angilas, in 0:27.69 (1,664 frames)

A tool-assisted run made by AI agents (Claude) under human direction.
Thanks to RailFan08 for the inspiration
([their video](https://www.youtube.com/watch?v=DyVeQkVABqI)).

**Category: password + ACE (arbitrary code execution).** Power-on to the
ending, using two passwords we computed and the two controllers. The game is
unmodified: no Game Genie, no memory edits. This is a showcase, not a record
and not the fastest way to the ending. The known password START T0 END shows
the ending much sooner.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
used the listing to make the game run a small program typed in with the
controllers. The program opens a menu, Angilas plays a whole stage, and the
game's own ending follows.

## How the run works

| Frame (from 1) | What happens |
|---|---|
| 299-380 | password 1 is typed, in 82 frames |
| 473-491 | Godzilla moves one hex, with controller 2 held as the stage number |
| 653 | the first bytes of ours run |
| 654-733 | password 2, which holds a loader |
| 739-831 | our 93-byte program, one byte a frame |
| 832-852 | the menu |
| 914-1664 | Angilas plays stage 15, the silver warship |

1. **Password 1: `7UL8LBAMAB0CAX2WER5RC2NE4412`.** It puts pieces on
   impossible hexes. Its checksum is right, so the game takes it, but the game
   can't print it.
2. **A stage that doesn't exist.** On this board the stage number is the live
   byte of controller 2 ($BB): A+B+Select+Start+Left is stage $4E. Its object
   list is read from RAM next to the bytes of password 1 and gives an object of
   type $61. The table of handlers has only 96 entries, and past its end the
   game finds the address $00B3, in RAM.
3. **The controllers as code.** There the buttons are read as `4C 4C 01`, which
   is `JMP $014C`: Left+Select+Start on controller 1 and A on controller 2.
   Zeros carry it on to eight bytes from password 1, which open the password
   screen's loop again.
4. **Password 2: `8H91X1W1XAYDQSHTLRD4W4FS8SY332YK76FHX`.** It is longer than
   any password the game makes. The extra bytes are a 16-byte loader: wait a
   frame, read both controllers, store one byte, repeat. The last byte lands on
   the loader's own first byte and starts the program.
5. **The menu.** The program clears the screen, writes YOU PLAY AS and lets the
   game's status bar print the monster's name. A goes to the next monster,
   Start plays.
6. **Angilas.** The game has a name, colors and moves for him, but no finished
   graphics. His tiles hold pieces of the title logo, so he looks scrambled. He
   walks one pixel a frame whatever he does, so his attacks cost no time.
7. **The ending.** The program leaves an object in the stage that waits for the
   game's own exit condition (X = $F0) and then calls the game's own ending.
   THE END appears 12,600 frames after the last input.

**Timing:** power-on to the last input (frame 1,664).

**Compared to:** we haven't found this done elsewhere. Playing as Angilas was
shown before with the RAM cheat 0127-01-03.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk and QuickNes cores,
power-on start, a controller in both ports · ROM: Godzilla - Monster of
Monsters! (USA), SHA-1 A6C4B53C76F4EE62DF4F2B6A6D81A06CD3E005E0 · movie:
`godzilla-ace-angilas.bk2`. The same inputs also reach the ending in FCEUmm and
Mesen 2 with different contents of RAM at power-on. Without controller 2, with
one byte of password 1 changed, or without the object of step 7, the ending is
not reached. Not tested on a console.

**Credits:** RailFan08 for the idea
([video](https://www.youtube.com/watch?v=DyVeQkVABqI),
[channel](https://www.youtube.com/@RailtrainFan08)). The inputs up to the
password screen are SpaceColonizer's, from
[publication 5003M](https://tasvideos.org/5003M).
