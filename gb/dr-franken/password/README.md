# Dr. Franken (Game Boy) - a code that starts at the ending, 0:21.85 (1,305 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password, straight to the ending | 0:21.85 | 1,305 | [dr-franken-password.bk2](dr-franken-password.bk2) |

**Category: password, no ACE.** Power-on to the ending with one typed code.
Nothing is played, and no typed byte runs as code. The game is unmodified: no
cheat codes, no memory edits. No opposite directions, no Reset and no sub-frame
input.

## Type this yourself

1. At the title menu choose ENTER CODE.
2. Type this code, then END. The spaces are only for reading, and ♥ is a key on
   the screen, next to the Z.

   ```
   LTVVV MM2VV ♥♥118
   ```

3. The game shows the map of floor 6. Press A. The ending starts.

No exact timing is needed. It is the USA version of the game. We have not
tested it on a real Game Boy.

**How:** The agents disassembled the ROM and read how the game decodes a code.
Programs they wrote then built the code and the inputs. No inputs were played
or entered by a person.

## How the run works

1. **What a code holds.** The 15 letters are 8 bytes and a sum. The bytes say
   what you carry, the floor and the room. The game checks only the sum.
2. **When the ending starts.** The game starts its ending when you have all the
   pieces of the body and are in one certain room on floor 6.
3. **Our code says exactly that.** So the game starts in that room, with
   everything collected, and the ending comes: lightning, the laboratory and
   THE END. Many codes do this. We took one whose letters are close together on
   the screen.

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. The ending follows without input.
We have not shown that the menus cannot be faster.

**Compared to:** [publication 3519M](https://tasvideos.org/3519M) by Flip
(13:03.27) plays the whole game. That is another goal, so the two times are not
a comparison.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, Game Boy
mode, power-on start with the original Game Boy boot ROM (set it up under
Firmware; it is not in this repository) · ROM: Dr. Franken (USA), SHA-1
2B136EF8E3DD082CCB4716035545FB2E03438C66 (Game Boy files have no extra header).
The movie file itself plays in Gambatte only: in Mesen 2.1.1 its presses, which
are exact to the frame, give wrong letters, and moving them by 1 or 2 frames
did not lead to the ending either. **The code works in Mesen 2.1.1, too,** when
it is typed slowly, with the memory all 00, all FF and random at power-on. In
our own Gambatte the code typed slowly, with random pauses (52 to 56 seconds
from power-on), reached THE END in 6 of 6 tries. **The code `LT♥VT MM2VV ♥♥118`
is the same with the room number one lower.** Typed in our Gambatte, it is
accepted and starts in that room, but no ending came in 40 seconds without
playing. Not tested on a console.

**Credits:** a code called "The End" was known before: `JHT87 ♥V7VN VG20Z`,
listed on GameFAQs and by World of Nintendo. We have not found a name for who
found it. In our test it starts on floor 4 with everything collected, and no
ending came in 30 seconds without playing. We haven't found a code that starts
at the ending elsewhere, after three web searches.

**Video:** [Dr. Franken (Game Boy): Type This Code and You Are at the
Ending](https://youtu.be/ASG6tH3Z_T8)
