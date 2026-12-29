# Earthworm Jim: Menace 2 the Galaxy (Game Boy Color) – last boss by password in 0:38.61 (2,306 frames)

Tool-assisted speedruns made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Last boss played | 0:38.61 | 2,306 | [earthworm-jim-last-boss.bk2](earthworm-jim-last-boss.bk2) |
| Straight to the ending | 0:08.59 | 513 | [earthworm-jim-ending.bk2](earthworm-jim-ending.bk2) |

**Category: password.** Two runs: one plays the last boss, the other goes straight to
the ending. Both passwords are built from the game's checksum: the game accepts them but
can't print them. Everything is entered on the controller, with no Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**Compared to:** passwords for the levels and for the fight with Evil Jim were
published before. We know them from search results only (GameFAQs, SuperCheats);
those pages could not be opened. Ours are built from the checksum. We know of no
TAS of this game. The speedrun.com record without passwords is
[31:02 by Koffingrockz](https://www.youtube.com/watch?v=tNZSMuUmivw), played by
a person in real time.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and wrote programs
that searched for the inputs. No inputs were played or entered by a person.

## How the runs work

**The last boss, `CCCCCCCCCCCCBBWWWW`**

1. The password says that all eight levels are done and names a level from 0 to 7, which
   leads to the last boss. The cursor starts on B, and this word needs only 4 moves
   besides the 18 presses. No accepted word needs fewer.
2. Only the head whip hurts the rider, 24 to 27 frames after the press, and only when
   Jim is less than 12 pixels to his side. He flies a fixed path, and every hit falls in
   a high flight.
3. **The fire helps.** Its touch costs 5 health, but it ends the pause after a whip and
   carries Jim 76 pixels at full speed. With two such pushes the first round gives five
   hits instead of four.

**Straight to the ending, `CDDDGGGGGGGGGGFGGG`**

This word names a place right after a boss. With eight levels done, the game itself goes
to the ending from there. All 27.9 million ways to fill the page with up to five extra
moves were listed, and none is accepted; this one needs six.

**Known to be left, and how sure this is:** in a model of the fight that
agreed with the game, no faster way exists. The high jump and a few input combinations
are not in the model.

**Timing:** power-on to the last input, at 59.7275 frames a second. "Groovy, you've saved
the galaxy" then waits for a button; none is pressed.

**Verify it:** BizHawk 2.11.1 (checked with both movies, through the ending),
Gambatte core, Game Boy Color mode, power-on start with the original Game Boy Color
boot ROM (set it up under Firmware) · ROM: Earthworm Jim - Menace 2 the Galaxy (USA), SHA-1
78F9BD7F8C40274CF7282892A45E814103944060
