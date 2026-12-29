# Shadowrun (SNES) - a scrap of paper read at the right spot starts the ending, 0:50.13 (3,013 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

**This is not a normal run of the game.** A hidden check in the first building
starts the ending. Nothing of the story is played.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| Hidden ending trigger | 0:50.13 | 3,013 | [shadowrun-torn-paper-v3.bk2](shadowrun-torn-paper-v3.bk2) |
| Earlier version, 57 frames slower | 0:51.08 | 3,070 | [shadowrun-torn-paper.bk2](shadowrun-torn-paper.bk2) |

**Category: hidden ending trigger.** Power-on to the last input before the
ending. It is not ACE, not a debug menu and not any%. The game does what its
own program says. No password, no saved game, no memory edits, and the game is
unmodified. Controller 1 only. No opposite directions, no Reset and no
sub-frame input.

**What is it?** Probably a leftover test aid. That is only our interpretation:
nothing we found in the ROM says so.

**How:** The agents read the scripts of the game in a published disassembly
(see Credits) and in the ROM, and found the condition there. Programs they
wrote then searched for a short way to the spot and through the menus. No
inputs were played or entered by a person.

## How the run works

1. **Jake wakes up.** Start twice on the title (frames 516 and 654) begins a
   new game. The opening scene plays, and Jake can be moved from about frame
   2,493 on.
2. **The Torn Paper.** Jake looks at the slab he was lying on, from farther
   away than in the earlier version. "A bit of paper fell out." While it falls,
   he already walks toward the door, and he picks it up on the way with a long
   reach of the glove, the game's pointer. The run does not read the paper yet,
   because the check works only the first time it is read.
3. **The spot.** He opens the office door from as far away as we could get it
   to work, crosses the hall partly on diagonals, goes through the gap in the
   railing and stops behind the filing cabinets on frame 2,905. That is
   position (549,497) of the game's own grid. He has to face one certain
   direction, too.
4. **Reading the paper.** Items menu (opened on frame 2,906), Torn Paper,
   Examine, with the last button on frame 3,013. The program of the paper
   compares the room, the direction and both coordinates. If all of them fit,
   it sets a variable of the story to 2, and the game goes to the rooftop,
   which is part of its ending.
5. **The ending.** It plays without input, up to "You have reached the end",
   "Thank you for playing Shadowrun." and back to the title.

**What is missing in the ending?** By the scripts, one scene: the first one, in
the room of the AI Computer, with the explosions and "WARNING: 20 Seconds until
detonation." The rooftop scene and all later ones are the same scripts as in
the normal ending. We read that in the code and did not compare the pictures,
so small differences in the later scenes are possible.

**Timing:** power-on to the last input, counting from 1, at 60.0988 frames a
second. Not proven to be the shortest: the way was searched step by step, but
not every possibility was tried. For the end of the walk and the menu we listed
438 shorter ways and tried a part of them; none of those worked.

**Compared to:** Fizztastic's earlier TAS of the same warp, ["Torn
Paper%"](https://www.youtube.com/watch?v=3CJMe_kBtcw), uploaded in May 2021.
Its description says 3,106 frames, 51.681 seconds. This run has 3,013 frames to
the last input. We know the older run only from its title and description, so we
don't know where its count ends. This is another goal than playing the game.
For scale: the top any% time on
[speedrun.com](https://www.speedrun.com/shadowrun_snes), played by a person, is
1:08:00 by DentedRazor (seen on 2026-12-28). Its rules ban this trick.

**Verify it:** BizHawk 2.11.1, its own movie player, BSNESv115+ core (the movie
header selects it), power-on start, no firmware needed · ROM: Shadowrun (USA),
SHA-1 B04AFB21C94DAB5C8B982D0C133898DD5EC1D104 (without a copier header). The
movie file stops at the last press, and BizHawk pauses there: unpause it to see
the ending.

**Checks:** The new run was played in BizHawk through the whole ending to the
title screen. In our own copy of the bsnes core it also reaches the ending with
the save memory all 00 and with one random filling; in BizHawk that memory was
all FF at power-on. These controls were made with the earlier version: with the
paper read one unit beside the spot, at (550,497), the game shows only
"Warehouse No. 5." and no ending (played in BizHawk, too). In our own copy of
the core, there is no ending with another direction, with one unit off in
either axis (the other axis was tested with the new version, at (549,496)), or
when the paper was read once before. Not tested in another
emulator or on a console.

**Credits:** [SNES_Shadowrun](https://github.com/StefanKubsch/SNES_Shadowrun)
by Stefan Kubsch, a disassembly and port of the game. The condition can be read
there; it has no comment on it. [Notes on the any%
route](https://github.com/glitchedDoku/shadowrun_snes_notes) by glitchedDoku,
for the normal game.

**The trick was already known.** Runners call it the "Torn paper warp". The
category rules on [speedrun.com](https://www.speedrun.com/shadowrun_snes) ban
it from Any% and from Any% No Major Exploits. We found the check ourselves by
reading the code and saw those rules only afterward. Fizztastic made a TAS of
it in 2021 (see "Compared to"). We don't know who found it. We did not read the guides and
the forum there. The rules don't describe the trick, so that it is the same one
is our reading of the name.