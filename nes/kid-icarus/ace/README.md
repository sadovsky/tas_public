# Kid Icarus (Rev 1) - the typed password runs as a program, ending in 1:39.99 (5,000 frames, PAL)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Password + ACE, PAL | 1:39.99 | 5,000 | [kid-icarus-ace.bk2](kid-icarus-ace.bk2) |
| The same input for NTSC speed, see below | 1:23.21 | 5,001 | [kid-icarus-ace-ntsc-speed.bk2](kid-icarus-ace-ntsc-speed.bk2) |

**Category: password + ACE (arbitrary code execution).** Power-on to the ending
with one typed password, a long wait and one more press. The game is
unmodified: no Game Genie, no memory edits. Controller 1 only. No opposite
directions, no Reset and no sub-frame input. **It needs the second version of
the game (Rev 1), a European game that runs at PAL speed.** In BizHawk's
cartridge database Rev 1 is only on European and Spanish cartridges; the
American and Canadian ones there have the original version.

**This is not the fast way.** A password can ask for the ending directly, and
that is known: Appeniclaic published five such passwords in 2021
([ChapterCheats](https://www.chaptercheats.com/cheat/nes/7891/kid-icarus/pass/5374)).
Those five fit the original version. We typed two of them on Rev 1, and it
refused them. But `000000 000000 000000 00009a`, a password of the same kind,
leads to the ending on Rev 1 too, with the last press on frame 631 (0:12.62) in
our test. The ACE run is about the way there: a program of ours starts the
ending.

**Two movies.** The last press has to come on one exact frame, and that frame
depends on the speed of the console. `kid-icarus-ace.bk2` is the run, at PAL
speed, which BizHawk picks by itself. `kid-icarus-ace-ntsc-speed.bk2` is the
same input with the last press one frame later, for Rev 1 at NTSC speed. We
tested that one only in Mesen 2.1.1, which cannot open a .bk2 file, so a script
fed it the buttons. In BizHawk the second movie does not work as it is.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The password `!dQ252 AJj1y! 0?!!k0 00iDRc`** asks for game mode 11. The
   modes end at 9. The game checks only the sum.
2. **Past the table.** The game reads the place of the program for mode 11 from
   behind the end of its table. So it copies memory from $0000 on to $7F00 and
   runs it.
3. **The sum as an instruction.** One of these bytes is the high part of the
   sum of the password. Here it is 8, the harmless instruction PHP, and the
   processor gets as far as $7F14.
4. **The wait.** At $7F14 lie the frame counter and the buttons. On the right
   frame, about 76 seconds after the typing, they are `6C 13 B8 B8 B8 B8`: JMP
   ($B813). 6C 13 is the counter, and B8 is A + Select + Up + Start, pressed
   together.
5. **Into the password.** That jump leads to $6070, the end of the decoded
   password. Its last bytes are one more jump, to $6060, just before its
   beginning.
6. **The program.** The password holds `A9 09 85 A0 4C 6D C0`: load 9, store it
   as the game mode, jump to the routine that starts a mode. Mode 9 is the
   ending.

**Timing:** PAL, 50.007 frames a second; power-on to the last input, counting
from 1. The ending follows without input: the thank-you scene, the staff roll,
and THE END.

**Compared to:** [publication 4291M](https://tasvideos.org/4291M) by
fruitbatsalad (19:26.41) plays the whole game.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Kid Icarus
(USA, Europe) (Rev 1), SHA-1 85DE67A28E01EF680F2FF6AAE80E4315491CEEE9 without
the 16-byte header, 80403D335EEE9636959B9AE2EFA3E27014C7A779 with it. In Mesen
2.1.1 the input of the run reaches the thank-you scene and the staff roll, too,
when the region is set to PAL, with the memory all 00, all FF and random at
power-on. The second movie does the same with the region set to NTSC. With the
last press one frame early or late the game crashes. Without Select, without
Up, or with Start alone there is no ending. With 08 in place of 09 in the
password the game starts the last stage and not the ending. The original
version has no high part of the sum, and the same idea fails there. Not tested
on a console, nor in the Virtual Console version.

**Credits:** Appeniclaic for the passwords to the ending, see above. We haven't
found this ACE elsewhere (one web search).
