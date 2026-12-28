# Castlevania II: Belmont's Revenge (Game Boy) - a program written by bad presses, ending in 1:26.38 (5,159 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE, no password | 1:26.38 | 5,159 | [castlevania-ii-ace-5159.bk2](castlevania-ii-ace-5159.bk2) |
| The same presses, Japanese version (Dracula Densetsu II) | 1:26.38 | 5,159 | [dracula-densetsu-ii-ace-5159.bk2](dracula-densetsu-ii-ace-5159.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the last
input before the game's own ending. The game is unmodified: no cheat codes, no
memory edits, no saved game. **It presses three directions at once,
Right+Up+Down, on 33 frames.** A normal, intact controller cannot do that; the
game does not stop it. The run also uses the game's own soft reset
(A+B+Select+Start) twice, but it does not switch the power off.

**How:** The agents read the code of the game, followed the wrong jump in an
emulator, and searched for the inputs with programs they wrote. No inputs were
played or entered by a person.

## How the run works

1. **A direction that does not exist.** The STAGE SELECT screen has a table for
   the directions, with 13 entries. It does not check the number. Right+Up+Down
   reads behind the end and jumps into memory, to $E7C9, which is the same as
   $C7C9.
2. **A jump that comes back.** The processor runs through zeros into the
   variables of the game. One of them says that the game is paused. A soft
   reset 1 or 2 frames after the pause leaves it set. With that, the bytes
   there happen to be commands that lead back to the stage select.
3. **One byte at a time.** Other variables on the way are run as commands, too:
   the new buttons, a random number, and a value that changes every frame. At
   the right moment a bad press writes one byte near $C7C9, or adds 1 to one.
   The soft reset keeps those bytes. The run plays stage 4 only until the
   random number fits.
4. **The program.** 32 bad presses build it from frame 2,190 on: `1E 3F 00 CD
   16 03`. That is `ld e,$3F` and `call $0316`. The byte `CD` is finished last.
5. **The ending.** The last bad press runs the program. $0316 is in the middle
   of a command of the game, and entered there it adds up to 9. That becomes
   the main mode of the game, and 9 is the ending. Normally the game goes there
   after the last stage.

**Timing:** power-on to the last input, counting from 1, at 59.7275 frames a
second. The ending plays without input, up to PRESENTED BY KONAMI. The movie
files stop at the last press, and BizHawk pauses there: unpause it to see the
ending. We have not shown that it cannot be shorter.

**Compared to:** [publication 3850M](https://tasvideos.org/3850M) by scrimpeh
(24:41.18, 88,467 frames) plays the whole game, in its Japanese version,
Dracula Densetsu II. That is another goal, so the two times are not a
comparison. The Japanese version has the same hole, and the same presses reach
the ending there.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, power-on
start · ROM: Castlevania II - Belmont's Revenge (USA, Europe), SHA-1
696B9AD1E9CFB7112977C9A7C05CF64FE8423D8A (Game Boy files have no extra header);
for the second file Dracula Densetsu II (Japan), SHA-1
BCA90EDDDBF50D0D05630852C092FC5D3E0DF9D4. The first file also reaches the
ending in BizHawk's SameBoy core, an independent emulator, with the same
inputs. **In Mesen 2.1.1 both versions reach it when all inputs are given 3
frames earlier,** with the work memory all 00, all FF and random at power-on
(one try each). Mesen counts 3 frames fewer before the first screens, and after
that the two agree. With 0, 1 or 2 empty frames in front there is no ending
there (first file: 12 of 12 tries, second file: 5 of 5). With the first file,
1, 2 or 4 frames earlier does not work, either (memory all 00). In our own
emulator, which uses the same core family as BizHawk's Gambatte, there is no
ending without the last press, without Up in it, or with 1 or 2 empty frames in
front. Not tested on a console.

**Credits:** We haven't found this elsewhere, after one web search and a look
at the submissions of this game on TASVideos.

**Video:** [Castlevania II: Belmont's Revenge (Game Boy) ACE TAS: We Write a
Program on the Stage Select Screen](https://youtu.be/EFoyqOgHuQQ)
