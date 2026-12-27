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

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk and QuickNes
cores, power-on start, a controller in both ports · ROM: Godzilla - Monster of
Monsters! (USA), SHA-1 A6C4B53C76F4EE62DF4F2B6A6D81A06CD3E005E0 · movie:
`godzilla-ace-angilas.bk2`. The same inputs also reach the ending in FCEUmm and
Mesen 2.1.1 with different contents of RAM at power-on. Without controller 2,
with one byte of password 1 changed, or without the object of step 7, the
ending is not reached. Not tested on a console.

**Credits:** RailFan08 for the idea
([video](https://www.youtube.com/watch?v=DyVeQkVABqI),
[channel](https://www.youtube.com/@RailtrainFan08)). The inputs up to the
password screen are SpaceColonizer's, from
[publication 5003M](https://tasvideos.org/5003M).

# More movies in this folder

| Movie | Time | Frames | File |
|---|---|---|---|
| Password + ACE, straight to the ending | 0:09.85 | 592 | [godzilla-ace-ending.bk2](godzilla-ace-ending.bk2) |
| Demo: ManVsMIDI takes over Godzilla | 0:24.59 | 1,478 | [godzilla-manvsmidi.bk2](godzilla-manvsmidi.bk2) |
| Demo: Pong with a small neural network | 0:39.53 | 2,376 | [godzilla-pong.bk2](godzilla-pong.bk2) |

All three start from power-on on the unmodified game, with controllers only: no
Game Genie, no memory edits, no Reset, no sub-frame input. Times count to the
last input.

## Straight to the ending

**Password + ACE.** The password `_1_YXCBB_A_T` (_ is a place left blank) puts
a monster on an impossible hex, and Godzilla moves one hex into the stage that
does not exist, as in steps 1 and 2 above. The object leads the processor to
$00B3 in RAM. There the buttons of both controllers read `4C 4C E6`, JMP $E64C,
and that is the game's own call of the ending. **On its last frame the movie
holds opposite directions (Left+Right) on controller 2,** which a normal
controller does not allow. The known password START T0 END, which is built into
the game, is faster: 335 frames (5.57 seconds) in our
run, without ACE.

The ending goes on to THE END without input. Also checked in FCEUmm and Mesen
2.1.1. There is no ending without controller 2 or with object type $60 in place of
$61.

Video: [Two Ways to End Godzilla in Seconds: Known Password vs. ACE
(NES)](https://youtu.be/1V-rJVxaZK4)

## ManVsMIDI takes over Godzilla

A demo, not a speedrun. The way in is the one of the Angilas showcase. A
93-byte loader then takes 7 bits from each controller, 60 times a second. The
title comes in first, and the show runs while the rest is still being typed:
drums, bass, arpeggio, Godzilla, then Mothra with the melody. After the last
input the show repeats until the power goes off, so there is no ending. The
letters and monsters are the game's own graphics; the tune is original. No
opposite directions.

Video: [ManVsMIDI takes over Godzilla (NES ACE): a music demo typed in with two
controllers](https://youtu.be/ib8cPzg2c0k)

## Pong with a neural network

A demo, not a speedrun. The controllers type in 1,382 bytes: a loader, the
screen, a game of Pong and a small neural network that plays both sides. It has
5 inputs, 6 neurons and 3 outputs, and the NES computes every move live.
Controller 1 plays the left side for the first points and then lets go; the
game goes on by itself, so there is no ending. No opposite directions.

Video: [Neural network Pong inside Godzilla (NES ACE): typed in with two
controllers](https://youtu.be/Xeli8xRRwiE)

## Checks for these three

BizHawk 2.11.1, its own movie player, NesHawk core, power-on start, a
controller in both ports, the ROM named above. Playback works with BizHawk's
default settings; only to press the buttons of `godzilla-ace-ending.bk2` live,
Opposing directions (in Config, Controllers) has to be set to **Allow**. The
two demos were also checked in FCEUmm and Mesen 2.1.1. Nothing here was tested on a
console.

**Credits:** RailFan08 for the idea
([channel](https://www.youtube.com/@RailtrainFan08)). The password START T0 END
has been known for a long time and is on many cheat sites; we did not find the
name of the person who found it. The button presses up to the password screen
are based on SpaceColonizer's [publication 5003M](https://tasvideos.org/5003M).
