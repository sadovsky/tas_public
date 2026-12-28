# Banana Prince - hidden event menu, good ending in 0:10.06 (503 frames, PAL)

Tool-assisted runs made by AI agents (Claude) under human direction.

| Game | Time | Frames | Movie file |
|---|---|---|---|
| Banana Prince (Germany, PAL) | 0:10.06 | 503 | [banana-prince-germany-debug.bk2](banana-prince-germany-debug.bk2) |
| Bananan Ouji no Daibouken (Famicom, Japan) | 0:08.35 | 502 | [bananan-ouji-japan-debug.bk2](bananan-ouji-japan-debug.bk2) |

**Category: debug code, not ACE.** Power-on to the good ending through a hidden
menu that is in the cartridge. No stage is played. The game is unmodified: no
Game Genie, no memory edits. Controller 1 only. No opposite directions, no
Reset and no sub-frame input. TASVideos does not accept this category for
publication.

The two times run at different speeds: 50.007 frames a second for the German
cartridge, 60.0988 for the Japanese one.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the menu starts an event. Programs they wrote then found the earliest
frames that work for the presses. No inputs were played or entered by a person.

## How the run works

1. **The menu.** Left+A+Select+Start are held at power-on, for 8 frames. The
   game opens a hidden menu.
2. **EVENT.** Up goes from the first line to the last one, EVENT. Start opens
   the screen EVENT DEBUG, with a number called SCENE.
3. **Number 36.** Right is held until SCENE is 36. The screen shows it as 24,
   because it counts in hexadecimal numbers. Each step takes 9 frames.
4. **Start.** The game runs event 36, the good ending with the staff list.
   Number 35 is the bad ending.

**Is it the real ending?** By the listing, the game uses the same two events
after the last boss: 36 if the prince has all three treasures, and 35 if not.
We have read that, but not played the normal game to its end.

**Timing:** power-on to the last input, counting from 1. The ending runs
without input. Its last line is there by about frame 11,000 in the German game
and 12,000 in the Japanese one. In the German game the last Start does not work
one frame earlier. We have not shown that the runs cannot be shorter.

**Compared to:** [publication 1906M](https://tasvideos.org/1906M) by khv-user
(9:30.16) plays the whole Japanese game. That is another goal, so the times are
not a comparison. We found no run of the German game there.

**Verify it:** BizHawk 2.11.1, its own movie player, NesHawk core (the movie
header selects it; quickerNES is the default), power-on start. The header of
the German movie also selects PAL. ROMs: Banana Prince (Germany), SHA-1
13CE9937A83E975B06D6D760347B940DED688797 without the 16-byte header,
7203F5BA4C32F38D19EF27195D1C26E0541ACCD3 with it · Bananan Ouji no Daibouken
(Japan), SHA-1 2228C8D8F5CDF6316A7825B31356096615EA7D21 without it,
7FAFED3059CCB4166108D83A3F9B638C849612E7 with it. Both movies also reach the
ending in Mesen 2.1.1, with the memory all 00 at power-on and the German game
set to PAL. With SCENE one step lower (35) the German game shows the bad
ending. Not tested on a console.

**Credits:** The menu was known:
[GameFAQs](https://gamefaqs.gamespot.com/nes/567290-banana-prince/cheats) and
[RetroAchievements](https://retroachievements.org/game/5795) list the buttons,
held on the title screen while Reset is pressed. We haven't found the number of
the ending, or a run that uses it, elsewhere.
