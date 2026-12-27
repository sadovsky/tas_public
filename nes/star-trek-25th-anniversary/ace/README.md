# Star Trek: 25th Anniversary - an access code that runs the buttons as code, ending in 0:40.18 (2,415 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Access code + ACE | 0:40.18 | 2,415 | [star-trek-25-ace.bk2](star-trek-25-ace.bk2) |
| Ordinary access code, no ACE | 0:16.64 | 1,000 | [star-trek-25-code.bk2](star-trek-25-code.bk2) |

**Category: password + ACE (arbitrary code execution), and an ordinary code for
comparison.** Power-on to the closing scene with one typed access code. The
game is unmodified: no Game Genie, no memory edits. Controller 1 only. No
opposite directions, no Reset and no sub-frame input.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the missing check in the listing. Programs they wrote then worked out the
inputs. No inputs were played or entered by a person.

## How the run works

1. **The access code `09Z8 88BG GXK6`** says star system 29. The game has
   systems 0 to 25, and it checks only a sum.
2. **The landing.** The game lands at once and reads past its table. The
   processor ends up in memory and slides through it, up to a call of $0500.
3. **The loop.** There are three instructions from the access code. They switch
   the picture on, so that the game reads the controller again, and jump back
   into the slide.
4. **The buttons.** The byte with the held buttons lies on that way and runs as
   an instruction on every pass, a new one on each frame. In the last 25 frames
   they set the "game won" mark and write `4C 3E C3`, JMP $C33E, back to the
   game.
5. **The ending.** The game sees the mark and plays its closing scene. It is
   silent by design.

**Timing:** power-on to the last input, counting from 1. The closing scene and
the title follow without input.

**Compared to:** **the ordinary code `0000 0000 0C!0` is faster:** it holds the
"game won" mark itself, and the last input is on frame 1,000. The ACE run is a
demonstration, not the quickest way. We have not compared the closing scene
with one reached by winning the game.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start · ROM: Star Trek
- 25th Anniversary (USA), SHA-1 9919837259C797EEA8862E0AE352FC3F587F4E91
without the 16-byte header, 26866222C9131A761FC4B8338877332388B09AA0 with it.
The buttons of the ACE movie were found for NesHawk. **In Mesen 2.1.1 the ACE
movie does not work as recorded.** It reaches the ending there when it starts
one frame later and the memory at power-on is all 00 or has BizHawk's pattern:
2 of 12 tries (memory all 00, all FF, random or BizHawk's pattern, 0 to 2
frames later). In FCEUmm and Mesen 0.9.9 it failed in all 12 tries (memory all
00 or all FF). The ordinary code works in Mesen 2.1.1 (12 of 12 tries), in
Mesen 0.9.9 with the memory all 00, and in FCEUmm one frame later. Without the
buttons after the landing, or with the last 25 frames one frame late, there is
no ending. Not tested on a console.

**Credits:** We haven't found the ACE or the ending code elsewhere.

**Video:** [The Buttons Are the Program: Star Trek 25th Anniversary's Ending by
ACE (NES)](https://youtu.be/YpEHPAnbIkQ)
