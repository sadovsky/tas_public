# Metroid - passwords that run as code, ending in 0:01.68, 0:01.86, 0:02.23 and 0:33.48

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Fewest frames; dark picture, Samus keeps her suit on | 0:01.68 | 101 | [metroid-ace-1-68.bk2](metroid-ace-1-68.bk2) |
| Right colors, Samus keeps her suit on | 0:01.86 | 112 | [metroid-ace-1-86.bk2](metroid-ace-1-86.bk2) |
| Best ending, right colors, with music | 0:02.23 | 134 | [metroid-ace-2-23.bk2](metroid-ace-2-23.bk2) |
| Loader, best ending | 0:33.48 | 2,012 | [metroid-ace-33-48.bk2](metroid-ace-33-48.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with typed passwords. The game is unmodified: no Game Genie, no memory edits.
**All four hold opposite directions,** which a normal controller does not
allow: the three short runs Left+Right on both controllers, the 0:33.48 run
Left+Right and Up+Down on controller 1. All use two controllers. No Reset and
no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **A start area that does not exist.** The password holds the start area. The
   game has five and uses four bits without checking them. All four runs ask
   for area 15.
2. **Into the map code.** For area 15 the game jumps to $EF20, in the middle of
   the code that draws the map. That code then copies the start of memory over
   other RAM, the stack included.
3. **Back into the password.** The buttons held at that moment help to choose
   what lands on the stack, and a return goes to the password's own bytes at
   $6988 or $6989.
4. **0:01.86: the password is the whole program.** `1Zx4T4 7yjy?n CcQs1p
   od?MM0` sets the colors, calls the code of the last elevator ($D8C7), turns
   the frame interrupt on, sets the picture layout and jumps to the main loop.
   One byte is both the area number and part of an instruction.
5. **0:01.68: the same without the color step.** `0011Zx 4jynnm N?nCcP ?000T1`.
   The ending is darker.
6. **0:02.23: the best ending.** `yWzyW1 02fCp2 34sEOb Y9Jxp0` calls the code
   of the last elevator, sets the picture layout and the colors, turns the
   frame interrupt on and jumps to the main loop. Two of its bytes, `01 00`,
   are also the clock of the game. They say that almost no time has passed, and
   a fast game gets the best ending. Samus is without the suit from the start,
   because one bit of the password says so; in a normal best ending the suit
   comes off after the text.
7. **0:33.48: the older idea.** `O2m29n 3x81N2 fHJm0q WF133k` is only a loader.
   It is typed twice, because the first time crashes back to the title on
   purpose. Then 70 bytes come in through the controllers.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input. Each movie has one empty frame at the end.

**Compared to:** **a faster run by someone else exists.** Daniel X Moore's
[credits warp](https://www.youtube.com/watch?v=p_cg7-83dkQ) (published 2026-12-28)
needs 94 frames (0:01.56) on the same emulator, 7 fewer than our shortest, and
uses only one controller and no opposite directions. Before it came RandyCabbage's
[credits warp](https://www.youtube.com/watch?v=vd5ESLkf8QM) in 123 frames, also
without opposite directions. Both use the same missing check as ours, with other
passwords.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Metroid
(USA), SHA-1 FDBFC7871962F72A1EF57E5A7E456164FB93430B without the 16-byte
header, 166A5B1344B17F98B6B18794094F745F8A7435B8 with it. Playback works with
BizHawk's default settings; only to press the buttons live, Opposing directions
(in Config, Controllers) has to be set to **Allow**. They depend on the memory
BizHawk gives at power-on. In Mesen 2.1.1 the 0:01.68 and 0:01.86 movies work
only with BizHawk's memory pattern written into memory, and the 0:33.48 movie
does not work. That one fails in FCEUmm, too. The 0:02.23 movie was not tried
in other emulators. With nothing pressed after Start, or with a wrong last
letter, there is no ending. Not tested on a console.

**Credits:** RandyCabbage published this method first:
[nes-metroid-ace](https://github.com/RandyCabbages/nes-metroid-ace) (2026-12-26),
with area 15, the jump to $EF20 and the return into the password, one day before
this page. Our notes on these runs don't mention it; we found it on 2026-12-29.
FinleyTegu had suspected in October 2026 that Metroid's passwords can run code
([nes-rambo-ace](https://github.com/FinleyTegu/nes-rambo-ace)). That Metroid
passwords can hold invalid start areas, and that
these crash the game, was already known ([password format
guide](https://games.technoplaza.net/mpg/password.txt)). SelflessVanity's
[submission 10327](https://tasvideos.org/10327S) already used a password to
restart the game.

**Video:** [Metroid (NES) ACE TAS any% in 33.48 Seconds (Password to
Ending)](https://youtu.be/OLnCMFAutKo) and [FASTER: Metroid (NES) ACE TAS any%
in 1.86 Seconds, Then 1.68](https://youtu.be/G7gbHmAaSJg), [Metroid (NES) ACE
TAS: the BEST Ending in 2.23 Seconds](https://youtu.be/bJKLeR43ddQ)
