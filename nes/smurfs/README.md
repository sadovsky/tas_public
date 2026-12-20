# The Smurfs – debug code in 0:17.06 (853 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the end of the game, using a hidden
level-select password the game itself offers (**YJPQ**), typed on controller
1, on Easy. No Game Genie, RAM edits or emulator tricks. TASVideos does not
accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find the level-select check: a password starting YJP
sets the level from its 4th letter. YJPQ starts the Gargamel fight on the
castle wall, the last level. The fight is won by bouncing a ball off a
seesaw four times, and the agents read the timing rules for the bird that
drops the ball and the seesaw that throws it, then wrote search programs to
place every press. This is the PAL (Europe) version, the only one. No
inputs were played or entered by a person.

## How the run works

1. **Copyright (frame 130): Start.** The screen waits a fixed 120 frames,
   then up to 240 more that A, B or Start cut short. **Language (140): A**
   keeps English.
2. **Option screen (159-163): Down, Left, Down, Select, Left.** Rows GAME,
   LEVEL, MUSIC, PASSWORD.
   - Left on LEVEL picks EASY. It has to come first, because changing LEVEL
     clears the password.
   - Select also moves down, so it follows Down without a release frame.
     Left on PASSWORD opens the letters at the 4th one.
3. **Letters (164-215).** Letters cycle through BCDFGHJKLMNPQRSTVWXYZ and
   wrap.
   - Up/Down only count as new presses, so repeats need a release frame;
     the cursor moves (Left) fill those frames.
   - Q = Down x9, P = Down x10, J = Up x6, Y = Down x2; Start on the last
     Down closes the entry: 55 frames.
4. **GAME (216-217): Select wraps PASSWORD to GAME, A starts.**
   `LevelSelectCheck` ($07:c236) sees YJP and sets `Level` ($e7) to the
   index of the 4th letter x 8: Q is 12, Level $60, Gargamel on the castle
   wall. Boss levels skip the act card.
5. **The fight (218-852).** Gargamel is hit by a ball thrown from a seesaw.
   - A bird circles every 128 frames and drops the ball when it passes over
     the player (06:a780).
   - The ball launches only if it drops at X $141-$14F (06:8772) and the
     player comes down onto the seesaw's right end (world X $170) while the
     ball is at Y $88-$A1 (06:85f2).
   - The run stands at X $141 for the bird's first pass (drop at frame
     401), jumps onto the right end 67 frames later, walks back under the
     bird's path, and repeats.
   - On Easy Gargamel has 4 hit points (`Boss_HPTable`: 4, 5, 6), so 4
     passes, 128 frames apart. The last launch is at 852 and needs no input
     after it.
6. The ball hits at frame 870 (`Boss_HP` 0), the ending starts at frame
   1,349, and the credits end on THE END at frame 7,215, which holds.

Why Easy: Normal and Hard add a 5th and 6th hit, 128 frames each, for 1
frame of menu input saved. The bird's first usable pass can't come sooner:
it is spawned as the camera reaches it, and running at full speed from the
level start gives the pass at 401.

**Timing:** power-on to the last input (frame 853, counting from 1; the
frame numbers above count from 0), at the PAL rate of 50.007 fps.

**Compared to:** no debug-code run has been published or submitted. The
full game is [publication 4233M](https://tasvideos.org/4233M) by ViGadeomes
and Tomygood, 8:10.65 (Hard).

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set
to PAL (NES > Sync settings > Region: PAL; the movie also carries this
setting), otherwise default settings, power-on start, controller 1.
BizHawk's game database doesn't know this dump, so the default region
("Gamedb") would not pick PAL by itself · ROM: Smurfs, The (E) [!], SHA-1
50BBDA3F1F989126BFBB328B67A105495D94601A (as BizHawk shows it) ·
Movie file: [smurfs-the-debug.bk2](smurfs-the-debug.bk2)
