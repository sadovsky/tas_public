# Indiana Jones and the Temple of Doom (NES): pacifist in 7:44.6 (27,921 frames)

**Pacifist here means:** Indy kills nobody and loses no life. 59 guards fall to their
deaths by themselves and Mola Ram burns by himself, for no points. Two more
guards are on the rope bridge when the ending starts. The game never marks them as
falling or dying. It removes them when the next level loads, as at the exits before.

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| pacifist | 7:44.6 | 27,921 | [temple-of-doom-pacifist.bk2](temple-of-doom-pacifist.bk2) |

**This is a pacifist run, not a fastest one.** The human any% record on speedrun.com is
3:13, with kills. This run is also **not optimised for time**. The cave alone takes
11,632 frames and has the most room to improve.

**Category: pacifist.** The Mindscape version from power-on to "YOU WIN", one player, no
codes. In detail:

- **The player kills nobody,** by weapon or by touch, and loses no life.
- **59 guards fall to their deaths by themselves.** They run after Indy and go over the
  edges. The game pays no points for them, and none of them was whipped first. The route
  does not try to prevent these falls.
- **Two more guards are on the rope bridge when the ending starts,** and on screen it can
  look as if they fall to their deaths. Indy touches Mola Ram (frame 26,672), the picture
  scrolls, and the bridge drops out of view with everyone on it. Indy and Mola Ram are
  next seen on the last ladder, the guards are not seen again. In memory nobody dies:
  the two guards move down by the same 4 pixels a frame as Indy, and their state flag
  (`$C0` + slot) stays `$00`. A guard who really falls gets `$20`, as all 59 did. When the
  next level loads (frame 26,720) their slots (`$0165`-`$0167`) are emptied with `$FF`, for
  no points. The same happened to guards still active at three earlier exits (frames
  4,971, 11,358 and 12,237). They are not among the 59.
- **Mola Ram burns by himself** on the last ladder, also for 0 points. We found no way to
  finish the game with him alive.
- **Weapons are used on things, not on people:** 12 pistol shots (4 at lava rocks, 7 at
  skulls on the wall, 1 that hits nothing), 2 bombs at hidden doors and 1 swing of the
  sword at a wall object that holds bombs. The whip is for swinging.

No Reset, Game Genie, RAM edits or opposite directions.

**How:** The agents read the game's code with the help of R.O.B., an annotated
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out what opens the doors, how the lava rocks behave and what counts as a kill.
Programs they wrote then searched for the inputs, part by part. No inputs were
played or entered by a person.

## How the run works

Addresses are the console's memory. Frame numbers count from power-on, the first frame
is 1.

1. **Wave 1, to the hidden door.** Freed children show prizes. Indy takes a sword, opens
   a wall object with it for two bombs, and blows open a hidden door at the top right.
   This is a warp: it leads to a hidden level, and that one leads to wave 9, the Temple
   of Doom.
2. **The hidden level, one shot.** At the bottom, Indy shoots a skull on the wall (frame
   4,388), hooks the whip on it and swings across a gap to the island with the exit.
3. **Choosing the rocks.** The lava field in the temple is crossed on rocks that rise and
   sink. Which kinds of rock can rise is drawn once, when the temple loads (`$0394` and
   `$0395`). The game's random number (`$0113`) runs on while the wave screen is shown, so
   the length of the wait on that screen (frames 4,903 to 4,970) picks the draw. A
   simulator of the rock rules ranked the draws, and the run takes one of the good ones.
4. **Shopping.** The lava and the cave need more shots than Indy has. In frames
   4,971-7,096 he frees eight children in the temple. Their prizes bring him from 1 to 11
   shots, and the score gives an extra life.
5. **The lava field.** There are at most four rocks at a time (`$037B`-`$037E`). A rock
   rises, is safe for 90 frames, deadly for 54, safe again for 24 and then sinks. A pistol
   shot fixes a rock for good, but it is deadly for the first moments after the hit.
   While the game is paused the rocks stand still but the random number runs on, so the
   13 pauses between frames 7,722 and 9,113 change where the next rocks come up. The climb
   uses four shots (frames 9,518, 9,552, 9,607 and 9,750), all from the top of the
   island in the middle, and Indy reaches the far side at frame 10,260.
6. **The statue.** Touching it (frame 10,983) pays 10,000 points and opens a hidden exit
   in the hall. The last bomb opens the next hidden exit, in the bridge room (12,230).
   The game picks at random where that one is. A wait before leaving the hall makes it
   fall into the very room Indy arrives in.
7. **The cave.** It is a climb of 108 rows. Six skulls need a shot each before the whip can
   hook on. The run arrives with seven shots and leaves with none. An earlier version of
   this part, made on another emulator core, whipped a flying enemy to death. It was
   thrown away.
8. **The rope bridge.** Eight more guards run after Indy and fall, two others stay right
   behind him. Walking into Mola Ram starts the ending (frame 26,672) and the bridge goes
   down with all four on it. No weapon is needed, and the 1,000 points are the game's
   bonus for starting the ending.
9. **The last ladder.** Mola Ram climbs ahead of Indy. Touching him would throw him down
   for 10,000 points, and that would be the player's kill. So Indy stays about 40
   pixels below him. At the top Mola Ram goes up in flames by himself (frame 27,646).
10. **The end.** Indy walks off to the right, and "YOU WIN" comes up at frame 27,921. The
    game then turns the remaining lives and items into points: 387,400.

**How the inputs were found.** Every part was searched from the real end of the one before,
and every line with a kill or a lost life was dropped. The random number is stepped in the
idle loop, 100 to 200 times a frame, until the next picture starts. So it depends on
every CPU cycle left over. The searches ran on a small emulator written for this one game
with the timing of BizHawk's NesHawk core. On all 27,921 frames of this run its 2 KB of
work RAM equal NesHawk's.

**How kills were counted:** on every frame, in two ways. Every change of the score was
traced to its cause, and every enemy that enters its dying state was counted. Both give 0.
As a test, an old path with one known kill was counted too, and both counts showed it.
Each of the 59 guards was followed until it was gone from memory.

| Part | Ends at frame | Frames | Guards that fell |
|---|---|---|---|
| Start and wave 1 | 2,649 | 2,649 | 0 |
| Hidden level | 4,970 | 2,321 | 13 |
| Wave 9, the temple | 11,357 | 6,387 | 24 |
| Bridge room | 12,236 | 879 | 9 |
| Cave | 23,868 | 11,632 | 5 |
| Rope bridge | 26,719 | 2,851 | 8 |
| Last ladder | 27,920 | 1,201 | 0 |

**Timing:** power-on to the last input (counting from 1), at 60.0988 frames a second. The
last input is on the frame "YOU WIN" begins.

**Compared to:** TASVideos has no TAS of this game (checked 2026-12-19). A
[TAS by KHAN "Mr. Cool" anaphone](https://www.youtube.com/watch?v=_3MN8PFhsqM)
(2020) reaches the ending in a video of 2:16, another goal: it is much shorter than
this pacifist run.

**Verify it:** BizHawk 2.11.1 (checked with this file in the movie player, through the
ending), **NesHawk core** (the movie names it), default settings, power-on start,
controller 1. It plays **only** on NesHawk. On quickerNES the same inputs give another
game, because the random number depends on leftover CPU time. For the same reason they
would very likely not work on a real console · ROM: Indiana Jones and the Temple of Doom
(USA), the Mindscape release, not Tengen's, 196,624 bytes with the 16-byte header, SHA-1
FF85291101E5CDB71E4C29875E20B557EB97B269 (as BizHawk shows it) · Movie file:
[temple-of-doom-pacifist.bk2](temple-of-doom-pacifist.bk2)
