# Crystalis (NES, USA): 100% without Wild Warp in 48:54.2 (176,343 frames)

Tool-assisted run. **77.5 percent of its inputs are by TheAxeMan**, from the any% run
[1997M](https://tasvideos.org/1997M) (CC BY 2.0). The rest was made by AI agents (Claude)
under human direction.

| Clock | Time | From, to |
|---|---|---|
| Power-on | 48:54.2 | power-on to the last input before the ending (frame 176,343) |
| First control | about 48:31.6 | first control (frame 1,357) to the fade to black after DYNA, as on speedrun.com |

All 50 items that cannot be sold were in the bag at some time, and all 14 bosses are beaten.
No debug code, no Wild Warp, no Continue at power-on. One Reset, see below.

**Movie file:** [crystalis-100-176343.bk2](crystalis-100-176343.bk2), BizHawk 2.11.1, core
NesHawk (not the default quickerNES).

## The run

Whose inputs (counted as 1997M's where place, position, frame counter, random pointer and button are equal to that run for at least 60 frames):

| | frames | share |
|---|---|---|
| 1997M by TheAxeMan, in the same state | 136,610 | 77.5% |
| small repairs inside those stretches | 508 | 0.3% |
| ours | 39,225 | 22.2% |

Where the run leaves 1997M and joins it again. "More" is what the part costs against 1997M's frames between the same two points.

| we leave at frame | we join at | more | what for | level, XP, gold, HP, MP when leaving | and when joining |
|---|---|---|---|---|---|
| 56,639 (place 57) | 59,821 (50) | 2,951 | Flute of Lime, Shield Ring | L7, 1205, 1561, 81, 75 | L7, 1305, 1561, 81, 55 |
| 123,864 (b6) | 124,726 (b5) | 533 | Storm Bracelet | L14, 21728, 4811, 41, 186 | L14, 21728, 4811, 41, 186 |
| 125,644 (ba) | 147,163 (7f) | 20,159 | most extras, with Vampire 2, Sabera 1 and the Giant Insect | L14, 24256, 4811, 255, 238 | L14, 25650, 4571, 206, 61 |
| 151,450 (d4) | 161,141 (95) | 7,147 | the last extras up to Deo's Pendant; 1,254 frames of it are waiting for 1997M's counters | L14, 28369, 4887, 206, 23 | L14, 34673, 4687, 173, 186 |
| 165,993 (a0) | 166,518 (a0) | 46 | healing with Refresh before Draygon 2 | L15, 30704, 7887, 64, 157 | L15, 30704, 7887, 112, 133 |
| 172,897 (59) | to the end | -1,515 | tower skip, our own DYNA fight | L16, 0, 9087, 255, 255 | |

The last part still uses 1997M's buttons for the scene with Mesia and for the scene after DYNA; the count above has them under "ours", because the frame counter is a different one there.

What counts as collected: an item that was in the inventory at some time. Openly: the Glowing Lamp and the Broken Statue are used up to make the Statue of Gold, and the Blizzard Bracelet takes the place of the Ball of Water, so those are not in the bag at the ending.

### How the run works

1. Up to frame 56,639 it is TheAxeMan's any% run, 1997M, without a change. After that we leave it only where 100% needs something else, and go back to it each time (table above).
2. Going back works when three numbers are equal to 1997M's: the frame counter ($08), the place in the random table ($0E) and the step counter ($480, low three bits). Then its buttons do the same again, boss fights included.
3. The random place only goes forward. After Deo's Pendant we were past it, so the run waits 1,254 frames until it has gone once around its 64 entries.
4. The second Draygon hits once for 104. After the first Draygon fight we have 64 health, so we walk through the next room with the spell Refresh (hold A: 2 health per frame) up to 112, and leave the fight with 8.
5. The tower skip by Steve Hacks, on floors 2 and 3: two frames down, then down and A (Teleport) together when we step into the row of the stairs. The door opens, Teleport is refused, and no robot has to fall.
6. DYNA: our own fight, six strokes of 48, no hit taken.

### "100%": our list and what runners mean

- speedrun.com, category "100% No Wild Warp" (read through its API on 2027-01-01): "collecting all permanent (non-sellable) items, and defeating all bosses", no Wild Warp, started from a named character and not from Continue at power-on. Its clock runs from first control to the fade to black after DYNA.
- Ours: the same sentence taken literally from the game's own data, 50 items with the "cannot be sold" bit and the 14 entries of the boss table. The best run there, 1:03:56 by Overswarm (2020, console), leaves out Eye Glasses, Glowing Lamp and Statue of Gold, so runners may mean a slightly shorter list. By their clock our run takes about 48:31.6 (from frame 1,357).
- **Wild Warp: not used**, neither in our parts nor in the parts taken from 1997M. It needs A on controller 2, and the movie has no press on controller 2 in any of its 176,343 frames.
- **Reset: used once**, at frame 21,673, in a part taken from 1997M; the run goes on from its save. The rule on speedrun.com says nothing about a Reset, for or against, so we don't claim that runners would accept it. Keep that in mind next to Overswarm's 1:03:56, which was also played by a person in real time, while ours was put together by programs with saved states.
- We haven't found a 100% TAS elsewhere. Looked at on 2027-01-01: TASVideos through its API (three submissions and three publications of the game, all for the fastest ending), speedrun.com (four verified runs in the category, all by people on console), YouTube and Nico Nico by web search in English and Japanese, and YouTube's own search ("Crystalis 100% TAS", "Crystalis NES tool assisted 100%", "Crystalis TAS", "ゴッドスレイヤー TAS", 15 results each): any% TASes by TheAxeMan and tmont, and 100% runs by people (UraniumAnchor 1:11:47, Grant Gueths 1:18:44 without glitches or warps).

### What could still be faster

- The 1,254 frames of waiting after Deo's Pendant (about 21 seconds).
- DYNA: about 100 frames slower than in 1997M.

## Verify it

BizHawk 2.11.1, its own movie player, NesHawk core, from power-on through the last input and on
into the ending: RAM equal to our own core at all 176 points compared, one every 1,000 frames.
Fed in by script, all 176,343 frames were equal. As a counter-test we took out one press of B
at frame 60,153: everything from frame 61,000 on is then different, and the run ends at level 7
without the ending. Not tested on a console. The movie was made with programs the agents wrote,
with [R.O.B.](https://github.com/sadovsky/rob).

## Credits

- **TheAxeMan**: about three quarters of the inputs come from their any% TAS (40:40.43), https://tasvideos.org/1997M, used under CC BY 2.0 (https://creativecommons.org/licenses/by/2.0/). Changed: frames moved for NesHawk, parts left out, repaired and replaced as listed above.
- **Steve Hacks**: the tower skip, and the Crystalis randomizer, whose help page (https://crystalisrandomizer.com/help) describes the fight trick with Stom. That trick comes from the game's **speedrunners**; this run does not use it (it would save about 2 s, but at frame 19,500, and everything after it would have to be matched again).
- Game data: https://tasvideos.org/GameResources/NES/Crystalis
