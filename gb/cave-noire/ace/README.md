# Cave Noire (Game Boy, Japan) - the player's name runs as a program, final ending in 0:47.41 (2,832 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| ACE | 0:47.41 | 2,832 | [cave-noire-ace-quest0-v1.bk2](cave-noire-ace-quest0-v1.bk2) |

**Category: ACE (arbitrary code execution), no password, one power-off while
saving.** Power-on to the last input before the game's own final ending. One
small dungeon is played instead of the usual quests. The game is unmodified: no
Game Genie, no memory edits. It starts from a clean cartridge. Only the normal
buttons, no opposite directions.

**The Game Boy is switched off once, while the game writes its first save.**
The run needs that; step 1 says why. The right moment is only about 46
millionths of a second long and lies in the middle of a frame (362). So the
movie uses BizHawk's setting for frames of a chosen length, and that one frame
is cut short. Switching off between two whole frames did not work in our tests.

**How:** The agents read the code of the game, with a published decompilation
as a guide (see Credits), and found a quest number that the game does not
check. Programs they wrote searched for a name that makes a useful program and
for a fitting dungeon floor. No inputs were played or entered by a person.

## How the run works

1. **Switched off while saving.** The game has quests 1 to 4. The number of the
   last quest is 0 only while the first save is being made; a moment later the
   game writes 1 there. Without power at that moment, the save counts as good,
   but the last quest stays 0. So do the four levels that are open to the
   player.
2. **The name.** After the second power-on the player types a name on the
   normal name screen: メクイーャロョサ. It is accepted like any other name. In memory
   it is `21 07 01 39 34 2C 36 0A`.
3. **Quest 0.** On the map the cursor stands on quest 0, and A starts it: level
   0, a single floor. Before that the run waits about 429 frames, because the
   layout of the floor depends on the moment, and it matters in step 6.
4. **The dungeon.** The hero throws a fireball at the monster next to him,
   walks to the exit and leaves.
5. **The jump.** The game looks up what to do after quest 0 in a table that
   starts with quest 1. It reads the wrong place and jumps to $C127, in memory.
   The processor runs what lies there, and the name is on its way. The table
   below shows what it does: it changes "quest 0, level 0" to "quest 1, level
   M". M is the highest level.
6. **The way back.** The processor goes on through the items of the hero and
   the map of the floor, which happens to be harmless here and also switches
   back to the right ROM bank. Then it comes to $C529. There the game keeps the
   damage of the fireball. For level 0 it has read that number one byte in
   front of its table, and the byte there is `C9`, the command "return". So the
   game goes on normally.
7. **The ending.** The game now thinks that quest 1 was cleared at level M. It
   checks whether the other three quests are cleared, too. Because their open
   levels are still 0 from step 1, that check says yes. The guild master makes
   the player a master, the last press is on frame 2,832, and the ending with
   the credits follows, up to "CONGRATULATION !".

## The program in the name

| Characters | Bytes | What they do |
|---|---|---|
| メクイ | `21 07 01` | load the number $0107 |
| ー | `39` | add the stack pointer, $DFFA: that makes $E101, the same memory as $C101, the quest |
| ャ | `34` | add 1 there: quest 1 |
| ロ | `2C` | go to the next address, the level |
| ョサ | `36 0A` | write 10 there: level M |

We checked this path, and the way back, with a trace of this movie in our own
copy of the core.

**Timing:** power-on, with the logo of the boot ROM, to the last input,
counting from 1, at 59.7275 frames a second. The time takes into account that
one frame is cut short. The ending follows without input. **We have not shown
that the run cannot be shorter.** Most of the waiting in step 3 could go with
an earlier floor. We tested every start before this one. Most of those floors
stop the game in step 6, and for the others our search found no quick way to
the exit. For two groups of them the search ran out of time. An earlier version
of ours, not in this folder, was 15 frames longer and reached the level 6
ending.

**Compared to:** TASVideos has no publication or submission for this game. The
three full-game categories on
[speedrun.com](https://www.speedrun.com/cavenoire) do not allow hard resets, so
this run fits none of them, and we don't compare times.

**Verify it:** BizHawk 2.11.1, its own movie player, Gambatte core, Game Boy
mode, power-on start with the original Game Boy boot ROM (set it up under
Firmware; it is not in this repository) · ROM: Cave Noire (Japan), the original
Japanese game and not the fan translation, SHA-1
6ACDF05AAC8E3792A98A199CB6E90180E95230CD (Game Boy files have no extra header).
The setting for the frame length is stored in the movie. The movie file stops
at the last press, and BizHawk may pause there: unpause it to see the ending.

**Checks:** In BizHawk the work memory was equal to that in our own copy of the
core at all 1,143 checks, up to frame 11,430. In our copy the ending came with
the memory at power-on all 00, all FF and with six random fillings. **One
exception:** if the memory for the save is random, in 1 of 16 cases it already
looks like a save, and then the run does not work.

**Where it does not work:** in Game Boy Color or Game Boy Advance mode this
movie goes out of step and stays on the name screen. Whether the glitch works
there with other timing is not tested. Not tested on a real Game Boy or on a
Super Game Boy.

**Credits:** [cave-noire-decomp](https://github.com/spotco/cave-noire-decomp)
by spotco, a decompilation of the game that guided our reading. We haven't
found this elsewhere, after web searches in English and Japanese, a search on
TASVideos and a look at the category rules on speedrun.com, which name no
glitch. We did not read forums, YouTube comments or Discord.

**Video:** [Cave Noire (Game Boy) Sub-Frame ACE TAS: The Player's Name Is the
Program](https://youtu.be/_tOsdmrGW5c)
