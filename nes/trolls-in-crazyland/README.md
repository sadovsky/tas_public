# Trolls in Crazyland – debug code in 1:12.67 (3,634 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a password the game
itself offers, **DW \*** (third letter blank), entered on controller 1. No
Game Genie, RAM edits or emulator tricks. TASVideos does not accept this
category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the password table. The annotation had listed "DB !" as the ending
password, but it starts the ending scene (Stage $fe), and after the staff
roll, "...BUT" leads into a boss fight (Stage $18). Only after that boss does
the game reach Stage $ff, the "CONGRATULATIONS! THIS IS THE END OF YOUR
ADVENTURE IN CRAZYLAND!" screen. "DW \*" starts Stage $ff directly, so it is
the end of the game. No inputs were played or entered by a person.

## How the run works

1. **Intro (frames 0-3351).** Copyright, curtain, ASC logo, an intro scene,
   the title fading in. A program pressed every button on every other frame
   of it, and the title still takes its first input at 3352. 3,352 of the
   run's 3,634 frames are this intro, which nothing skips.
2. **Title (frames 3352, 3358).** Right selects PASSWORD (`0a:ace7`). That
   sets a 5-frame wait, then Start.
3. **Password wheel (frames 3467-3632).** The letters are B C D F G H J K L M
   N P Q R S T V W X Y Z ! \* blank (`Tbl_PasswordLetters`, `04:9db0`),
   starting on B.
   - Right/Left turn the wheel. Each turn sets an 8-frame wait (`0a:ba38`).
     A writes the letter and moves the cursor with no wait.
   - D: 2 right; W: 9 left (wrapping past B); blank: 6 right; \*: 1 left.
     18 turns in all.
4. **Start (frame 3633).** `PasswordCheck` (`0a:ba52`) finds entry 12 of
   `Tbl_Passwords` (`04:9dc8`): Stage $ff. The final picture and text follow
   by themselves, and END is up from frame 4003.

Frames are counted from 0. BizHawk sets up the password screen one frame
later than FCEUmm does, so the wheel presses are one frame later than
FCEUmm alone would need.

**Timing:** power-on to the last input (frame 3,634, counting from 1), at
the PAL rate of 50.007 fps.

**Compared to:** no debug-code run has been published or submitted. The
published full-game TAS is of the Japanese original, Doki! Doki! Yuuenchi
([publication 3121M](https://tasvideos.org/3121M)). No run uses the
European cartridge.

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core with the region set to
PAL (NES > Sync settings > Region: PAL; the movie carries this setting too),
otherwise default settings, power-on start, controller 1 · ROM: Trolls in
Crazyland (E), SHA-1 9EE143E06D14746CC48A1D9AA226CDBCE878BBB7 (as BizHawk
shows it) · Movie file:
[trolls-in-crazyland-debug.bk2](trolls-in-crazyland-debug.bk2)

The run was found on FCEUmm in PAL mode, not on R.O.B. In BizHawk, after
4,234 frames the game is on the END screen with the same stage and password
as FCEUmm. 12 of the 2 KB of RAM differ, all of them timers of the ending.
