# Tecmo NBA Basketball - champion without a season by six impossible play calls, ending in 0:24.46 (1,470 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Champion Atlanta Hawks | 0:24.46 | 1,470 | [tecmo-nba-basketball-ace.bk2](tecmo-nba-basketball-ace.bk2) |
| Shortest, garbled champion name | 0:23.56 | 1,416 | [tecmo-nba-basketball-ace-shortest.bk2](tecmo-nba-basketball-ace-shortest.bk2) |

**Category: ACE (arbitrary code execution), no password.** Power-on to the
championship ending. One match is started, and no season is played. The game is
unmodified: no Game Genie, no memory edits. Two controllers. **It holds
opposite directions (Up+Down or Left+Right) on 7 frames of each controller (6
in the shortest run),** which a normal controller does not allow. No Reset and
no sub-frame input. **It needs a cartridge without a saved season.**

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The bug.** With the ball, Start and a direction call a play. The game has
   a list for the directions, with 11 entries. Up+Down+Left is number 14, and
   the game does not check. So it reads the number of the play from memory that
   changes all the time.
2. **The buttons as code.** When that number is $96, the game jumps to $1003,
   which is the same memory as $0003. The next bytes there lead to the buttons
   of the two controllers. Three of them in a row are one instruction of ours.
   After that the match goes on, and the next call can come.
3. **Six calls,** between frames 1,070 and 1,240. `C6 80 60` stops the part of
   the game that would lock the save memory again. `4C 13 C4` unlocks the save
   memory. `8C B6 60` sets the mark for "this season has a champion". `EE 10
   70` adds 1 to the number of the champion: 255 becomes 0, the Atlanta Hawks.
   `4C 00 C4` lets the game add up its save and lock it. `4C B0 FF` starts the
   game again, as after a Reset.
4. **The ending.** The sum is right, so the game keeps the save. We choose
   SEASON GAME and GAME START. The game finds the mark and plays the ending for
   a champion.

**The shortest run** has no call for the team. The name of the champion is
garbled there. We watched its ending up to the staff credits.

**Timing:** power-on to the last input, counting from 1. The ending follows
without input: CONGRATULATIONS TO THE NEW WORLD CHAMPION ATLANTA HAWKS, the
staff credits and the season menu.

**Compared to:** the game can also work out a whole season by itself, without a
glitch: SEASON GAME and GAME START with the default settings. In our run that
needs 9,543 frames (2:38.79) to the last input, and the champion is Portland.
That run is not optimized. TASVideos has no run of this game.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Tecmo NBA
Basketball (USA) (NES-BK), SHA-1 C87B3E1F17670C028CE60AF3BBC7D688DC0F9DF3
without the 16-byte header, 20682CC78BC97E270541EBB0899C4546FEF0E741 with it.
The movies play with BizHawk's default setting for opposite directions, too.
The other checks are for the main run. The ending also comes with the work
memory all 00, all FF and random at power-on, and with the save memory all 00,
all FF and random. **With a saved season on the cartridge there is no ending.**
The run does not ruin that season: in a test with an earlier version of the
run, an unfinished season went on to the same champion as without it, and a
finished one still showed its ending. **It does not work in Mesen 2.1.1;** we
did not look into why. One empty frame more or less in front, and there is no
ending. Without one of the calls there is no ending either, except the call for
the team: without that one the ending comes with a garbled name. The later
version of the cartridge (Rev 1) and the NES-N7 version have the same code for
the play call, but an earlier movie of this kind did not reach the ending
there. Not tested on a console.

**Credits:** We haven't found this elsewhere.

**Video:** [NBA Champion Without a Season: Tecmo NBA Basketball's Ending by ACE
(NES)](https://youtu.be/JwfovaG1Ado)
