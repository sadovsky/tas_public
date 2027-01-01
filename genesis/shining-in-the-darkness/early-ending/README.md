# Shining in the Darkness (Genesis) - early ending by a name that is too long, in 26:05.68 (93,820 frames)

**Based on [DarkKobold's movie 1343M](https://tasvideos.org/1343M), which is most of this run.**

By DarkKobold. New name, seed repair and ending made by AI agents (Claude) under
human direction.

Movie: [sitd-early-ending-dk-26m06.bk2](sitd-early-ending-dk-26m06.bk2)

**This is not a normal playthrough.** The party does the four trials and never
meets Dark Sol. The hero's name is too long, and with it the game's own list of
orders runs on into the map. The right walk through the first labyrinth then makes
the King thank everybody for a victory that never happened. The run can't be
compared with runs that beat Dark Sol.

## Whose work this is

- **DarkKobold:** about 79,990 of the 93,820 input frames (85 percent), from movie
  1343M (2009, the whole game in 43:27.20), used under
  [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). That is the
  game up to the end of the fourth trial, and a little more.
- DarkKobold had no part in our changes, and any mistake in them is ours.
- **What we changed:** ten more letters in the name, button presses at messages
  that put the game's random numbers back to DarkKobold's (the run is 43 frames behind
  theirs after every trial), and everything after frame 80,869.
- **Acmlm** found in 2019 how the name, the Trader's list, the map and the ending are
  connected, and showed a run with it (forum.speeddemosarchive.com).
- **The names** are taught in
  [guide a2d8j](https://www.speedrun.com/shining_in_the_darkness/guides/a2d8j) on speedrun.com.
- **Ours:** the squares to walk, the program that chose them, the way home after the
  fourth trial, and the checks.

**Category: glitch, early ending.** Controller 1 only. No cheat device, no memory
edits, no password, no reset. Not ACE: the game never runs code of ours.

## How the run works

1. **The long name.** The name screen allows five letters, but by going to another
   column one can type on without limit. We type 24, most of them blanks. The last
   eight land in the Trader's list of ordered items ($FF174A). A blank is item 0, a
   Bronze Knife. The mark for the end of the list is gone.
2. **The four trials.** Strength, Courage, Truth and Wisdom, in DarkKobold's order
   and with DarkKobold's input. After them the King lets the party see the Trader.
3. **Losing on purpose.** The party has nothing that takes it out of the
   labyrinth. So it uses the Orb of Truth on a wall, a Grimwall comes out, and the
   party loses after 782 frames. The shrine in town brings everybody back. That costs half the
   gold, and the run still has enough for one Angel Feather (24 gold).
4. **One knife.** The Trader's shop shows every finished order, up to an end mark.
   There is none, so it reads on through the memory, into the map of the squares we
   have walked ($FF1900). Taking one knife moves everything behind it, and the whole
   map slides by two bytes.
5. **The walk.** The map has one bit for each square, and eight squares are
   one byte. In the bottom row we step on squares 16, 20 and 21, and not on 17, 18,
   19, 22 and 23. That byte is then $8C. The other squares of the walk make sure that
   it is entry number 68 of the list. 4,705 frames, no fight.
6. **The copy.** Back at the Trader, the game copies the list to $FF3290. There is no check
   for its length. Entry 68 lands on $FF32D3, and there the game keeps the number of a
   scene that the castle has to play. The top bit is dropped: $8C becomes 12.
7. **The King.** Scene 12 is the last one. The castle plays the thanks, the old man,
   the staff and The End.

**Timing:** power-on to the last input, at 59.9227 frames a second. The ending goes
on without input. Not proven to be the shortest: a computed plan could save up to about
1,700 frames, if DarkKobold's part is changed again.

## Other runs

- **The whole game:** [1343M](https://tasvideos.org/1343M) by DarkKobold, 43:27.20.
- **Played by a person, with the same trick:** 2:15:23 by hukleburyfinnished, and 2:38:07
  by Acmlm, in real time, category Any% on
  [speedrun.com](https://www.speedrun.com/shining_in_the_darkness) (seen 2027-01-01).
  Any% No CW (no credits warp) wants Dark Sol beaten.

## Verify it

BizHawk 2.11.1, its own movie player, Genplus-gx core, power-on start · ROM: Shining in
the Darkness (USA, Europe), SHA-1 4E10C90199D6EDD2030A4BA1C42C7C166BF309EC.

- **Start with an empty save folder.** An old battery save for the game changes the
  start menu, and the movie goes wrong.
- **Opposite directions:** they are held together on 1,961 of DarkKobold's frames, and on
  none of ours. If BizHawk blocks them, set the policy for opposing directions to
  "allow".
- Played twice in BizHawk from power-on to The End, once in the movie player and once with the input fed by a
  script. In the second one the watched memory was equal to our own copy of the core at all
  206 marks, one every 500 frames.
- Not tested in an emulator with another core, or on a console.

**Credits:** movie 1343M by DarkKobold, mechanism by Acmlm. Our inputs were found by
programs the agents wrote, using https://github.com/sadovsky/rob; none were played or entered
by a person.
