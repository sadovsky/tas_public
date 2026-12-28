# Shining Force II (Genesis) - debug code to the ending in 0:24.68 (1,479 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

**This is not a played game.** No battle is fought. A known debug code opens
the game's own test mode, and there the last battle is marked as won.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Debug code | 0:24.68 | 1,479 | [shining-force-ii-debug-ending-1479.bk2](shining-force-ii-debug-ending-1479.bk2) |

**Category: debug code, not ACE and not any%.** Power-on to the last input
before the ending, through a test mode that is in the cartridge. The game is
unmodified: no cheat device, no memory edits. Controller 1 only. No opposite
directions, no Reset and no sub-frame input. TASVideos does not accept this
category for publication.

**How:** The agents read the code of the game with the help of a published
disassembly (see Credits) and found the flag that the last scene asks for.
Programs they wrote then searched for a short way through the menus and the
castle. No inputs were played or entered by a person.

## How the run works

1. **The code.** During the SEGA logo: Up Up Down Up B C Right Left, twice
   (frames 76 to 91).
2. **The test mode.** Down is held at the end of the logo. One frame is enough,
   frame 330. The game opens the Scenario Test instead of the intro.
3. **The map.** The test mode asks for a map number. The run chooses 17, the
   first floor of Granseal Castle (frames 361 to 366).
4. **The last battle counts as won.** Then the test mode lets you set the
   game's flags. The run sets number 543, the flag for the last battle (frames
   376 to 386), and leaves the menu with B.
5. **The walk.** In the test mode, holding B lets the hero walk through walls.
   He walks through the castle to the princess, from below (frames 395 to
   1,386). B is let go before a staircase, or the staircase does not work.
6. **Yes.** Because the flag is set, the game starts its last scene there.
   Holding B prints the question faster, and C answers Yes on frame 1,479. The
   rest plays without input: the kiss, the credits, the castle, the witch and
   the picture "Fin", which stands still from about frame 15,640.

**Timing:** power-on to the last input, counting from 1, at 59.92 frames a
second. Not proven to be the shortest: one route and simple button patterns
were tried.

**Compared to:** [publication 5711M](https://tasvideos.org/5711M) by Degreezy
(2:07:24.21) plays the whole game. That is another goal, so the two times are
not a comparison.

**Is it the real ending?** Yes: compared with the end of publication 5711M,
played in BizHawk 2.8, the same scenes come in the same order: the kiss, the
staff credits, the castle, the witch and "Fin". But only the hero, Bowie, is in
the party here. So the credits show only his portrait, where the ordinary
ending shows several members of the Force, and the other members are missing
from the castle scene. The hero also looks different, and is called BOWIE here
and Z in that run. Basis: 242 pictures of that ending, one every 60 frames. 153
are identical to a picture of ours, 11 of the others were looked at closely,
and 78 were not checked one by one.

**Verify it:** BizHawk 2.11.1, its own movie player, Genesis Plus GX core,
power-on start · ROM: Shining Force II (USA), SHA-1
22DEFC2E8E6C1DBB20421B906796538725B3D893. The movie file stops at the last
press, and BizHawk pauses there: unpause it to see the ending. Without Down on
frame 330, the ordinary intro plays. Not tested in another emulator or on a
console.

**Credits:** The code is not ours. It is described, with holding Down for the
Scenario Test and B to walk through walls, at
[sega-play.online](https://sega-play.online/shining-force-2). That page names
no discoverer. The disassembly is
[SF2DISASM](https://github.com/ShiningForceCentral/SF2DISASM) by Shining Force
Central.
