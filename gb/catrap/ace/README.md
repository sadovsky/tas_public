# Catrap (Game Boy) - three typed passwords, one of them a program, ending in 2:04.16 (7,416 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE typed as passwords | 2:04.16 | 7,416 | [catrap-ace.bk2](catrap-ace.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the
ending. No round is solved. The game is unmodified: no cheat codes, no memory
edits. No opposite directions, no Reset and no sub-frame input. **No exact
timing is needed, so a person can type it, too.**

**This is not the fast way.** The ordinary password `R61H` in the main menu
opens round 100, the last one. In our test it was being played by about frame
1,400. Solving that round is probably faster than all this typing; we have not
timed it. This run is about running a program of our own.

## Type this yourself

You need the USA version of Catrap. Start from power-on, press a button at the
title, and choose EDIT. The order of the steps matters, the speed does not. `0`
is the round sign at the start of the keyboard. The keyboard has no D, I, O or
S. The spaces are only for reading.

1. Choose INPUT PASSWORD, **round 2**. Type this, then END. The game says OK.

   ```
   V1253 09E5A CC0UJ
   CE9M0 R1WEV V96Y6
   FVL06 73B95 UBF0J
   VQA7U RL54L KCU
   ```

2. Choose INPUT PASSWORD, **round 1**. Type this, then END. The game says OK.
   This is the program.

   ```
   R30KA AZC7N EP034
   VAEBE 6RUWM CBH5Y
   5JECB 8YUTW R649A
   B4QX3 553VB Y9
   ```

3. Choose OUTPUT PASSWORD, **round 2**. The game shows a password. It starts
   with `R3AFX MY17Y R1LQ4` if step 1 is right. Press A.
4. Choose INPUT PASSWORD, **round 3**. Type `000`, then END. The ending starts.

**We have not tested this on a real Game Boy.** If you try it on one, please
tell us what happens, also if it does not work: open an issue in this
repository and say which Game Boy and which cartridge you used.

**How:** The agents traced the game in an emulator and searched for the
passwords with programs they wrote. No inputs were played or entered by a
person.

## How the run works

1. **A round is 33 bytes.** In the editor the game keeps ten rounds of your
   own. A password can hold any 33 bytes, and only a sum is checked. So round 1
   can be a program.
2. **The unpacker counts too far.** The game unpacks a round into 88 numbers
   and counts down. Zeros are stored as "this many zeros". When such a group
   goes past the end, the counter jumps from 0 to 255, and the game writes 256
   more numbers.
3. **Larger groups.** A password can only ask for groups of up to 8 zeros. But
   OUTPUT PASSWORD leaves 33 bytes of our choice in the buffer, and the short
   password `000` replaces only the first two of them. Now a group can have up
   to 255 zeros.
4. **The list of tasks.** The unpacker goes past the end 21 times and stops
   just in front of the stack. On the way it has written over the list of the
   tasks that the game runs. One task is now "ready", with an address of our
   choice.
5. **The slide.** The task starts at $E657, which is the same memory as $C657.
   It is empty there, and a 0 does nothing. So the processor arrives at $C6A3:
   round 1, our program.
6. **The program** has 30 bytes. It clears the part of the memory that was
   damaged, puts the stack right, and jumps to $1818. That is where the game
   goes after round 100.

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. The movie file has one more, empty
frame. The typing is not optimized. The ending follows without input: the curse
is lifted, the walk past the castle, the credits and THE END.

**Compared to:** [publication 4461M](https://tasvideos.org/4461M) by MattyXB
and Alyosha (57:17.61) solves all 100 rounds. That is another goal, so the two
times are not a comparison.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, Game Boy
mode, power-on start with the original Game Boy boot ROM (set it up under
Firmware; it is not in this repository) · ROM: Catrap (USA), SHA-1
171E4D54F22F8DC137D12828FCC2DA9874C56970 (Game Boy files have no extra header).
In Mesen 2.1.1 the ending comes, too, with the memory all 00 and random at
power-on, and with the input one frame off. In Gambatte it comes with the
memory all 00, all FF and three random patterns, and in 6 of 6 tries with slow
typing and random pauses (about 7 minutes). Without step 3 there is no ending.
**With an endless loop as the first command of our program** the processor
stays in that loop at first, and there is no ending. So it is our program that
brings the ending. USA version only: Pitman (Japan) and Power Paws (Europe) are
not tested. Not tested on a console.

**Credits:** we haven't found code execution or an ending glitch for this game
elsewhere, after three web searches.

**Video:** [Catrap (Game Boy): Type These Passwords and Your Own Program Plays
the Ending (ACE)](https://youtu.be/5suwFOmqCFc)
