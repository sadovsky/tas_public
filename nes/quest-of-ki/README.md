# The Quest of Ki (Kai no Bouken, Famicom) – Good Ending in 16:49.85 (60,691 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Power-on to last input | Frames | Normal Start to the congratulations screen | Movie file |
|---|---|---|---|---|
| Good Ending, all special floors | 16:49.85 | 60,691 | 16:47.9 | [quest-of-ki-good-ending.bk2](quest-of-ki-good-ending.bk2) |

**Category: Good Ending, one player.** From power-on to the ending after floor 100.
Four things to know first:

- **The run presses Reset once,** on frame 9,605, right after floor 60, and then
  chooses Continue Start. speedrun.com allows this in the category, only there and
  only to skip the ending and credits of floor 60.
- **Warp chests** skip most of the floors on the way to floor 58. Played are 1, 6,
  11, 19, 28, 37, 44, 51, 58, 59 and 60.
- **Every floor from 61 to 100 is played.** No chest up there leads forward.
- **The published tool-assisted run stops at floor 60**
  ([3363M](https://tasvideos.org/3363M)). Tool-assisted runs
  of the whole game are on YouTube, and one is faster than this one: see
  "Compared to".

No codes, passwords, Game Genie, RAM edits or opposite directions. No life is lost.

**How:** The agents read the game's code with the help of R.O.B., an annotated
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out the rules of flying, the creatures and the items. Programs they wrote
then searched for the inputs, floor by floor. No inputs were played or entered by
a person. The warp route to floor 58 is the one of the published run by fsvgm777,
ruadath and TaoTao, credit to them. The inputs are our own throughout.

## How the run works

Addresses are the console's memory. Frame numbers count from power-on, the first
frame is 1.

1. **Flying.** Ki has no weapon. She runs and flies. A on the floor starts a climb
   at half a pixel a frame, which gets 1/32 faster every frame, up to 1.5, for as
   long as A is held. Let go once and she falls, at most 1 pixel a frame, and
   can't climb again before she lands. Holding B adds 1/16 pixel a frame to her
   speed sideways every frame, up to 3. Without B the limit is 1.
2. **Bumps.** Hitting the ceiling always costs control, hitting a wall only above
   1.5 pixels a frame. Ki is dazed until she lands and then asleep for up to 48
   frames (`$50`).
3. **Sleeping under the shots.** The creatures in the walls and the dragons shoot.
   A shot kills Ki when she stands, falls or is dazed, but it passes over her when
   she lies asleep on the floor. So the run bumps her head on purpose. It does so
   on floor 51 (the published run uses the same trick there), twice on floor 91
   and four times on floor 98. On 91 and 98 a creature fires down the only
   corridor every 160 to 167 frames, and the shot can't be jumped. Each nap has to
   begin in time and in a gap between the spikes.
4. **Warp chests.** Eight of them lead 1, 6, 11, 19, 28, 37, 44, 51, 58. The floor
   ends 192 frames after the chest is touched, whatever Ki does. A few naps early
   in the run come after such a touch and cost nothing.
5. **Floor 60 and the Reset.** Floor 60 is over when Ki stands high enough, at
   y 272. The game then adds one to the floor number (`$0144`), and the number
   survives a Reset. Continue Start opens floor 61, which begins at frame 9,911.
6. **The high bouncers.** On floor 90 six creatures bounce the full height of six
   narrow shafts. A climb through one takes 61 frames, a bounce 110, so nothing
   gets past. Ki first flies up the one free shaft on the right. The chest there
   sets `$6B`, which makes the bouncers harmless, and then she fetches the key.
   Floor 100 has bouncers too, and that chest comes first there as well.
7. **Guards.** On floors 64, 73, 76 and 100 stone guards block a passage. There are
   two kinds, and each is removed by its own chest item (two bits of `$6E`).
   Floors 64 and 100 need both. They are the two longest floors, 1,986 and 2,140
   frames.
8. **Wings** (`$56`) let Ki climb again in the middle of a fall, for one floor.
   Thirteen special floors have them in a chest. The run takes them on six: 74, 76,
   78, 84, 88 and 94.
9. **Floor 68 is a single flight.** Ki takes off on the first frame, touches the
   key in the air and lands 698 frames later at the door.
10. **Two floors on the last units of the clock.** Floor 82 gives 15 units of 61
    frames where every other special floor gives 50 or more. The run takes 939
    frames and leaves with 0 on the clock (`$5F`), about 30 frames before the time
    is up. On floor 83 both chests in Ki's way hold a trap (`$69`): the clock then
    loses a unit every 7 frames. She leaves with 1.
11. **Between the floors.** 296 frames pass after a warp, 542 to 550 after a door.
    Select cuts the card with the floor number short, nothing else can be skipped.
    A fast run into the door shortens the walk to its middle.
12. **Random numbers** are one fixed table of 256 bytes. The place in it (`$68`)
    moves only when the game asks for a number. Eleven of the special floors react
    to it and ten to the frame counter, so those were searched in order, each from
    its real start.

| Floors | Control on the first | Out of the last | Time after Normal Start |
|---|---|---|---|
| 1 to 60 (eleven played) | 1,073 | 9,603 | 2:33 |
| 61 to 70 | 9,911 | 21,400 | 5:49 |
| 71 to 80 | 21,942 | 34,391 | 9:25 |
| 81 to 90 | 34,941 | 47,270 | 13:00 |
| 91 to 100 | 47,812 | 60,696 | 16:43 |

**Timing:** 60.0988 frames a second. Power-on to the last input is 60,691 frames,
16:49.85. The speedrun.com clock for this category runs from choosing Normal Start
(frame 405) to the congratulations screen after floor 100 (frame 60,978): 60,573
frames, 16:47.9. The last input comes before that screen, because the score count
of floor 100 runs by itself.

**Compared to:** **a faster run by someone else exists.** リヒト's
[TAS](https://www.youtube.com/watch?v=AjGEYMB2CEo) (December 2024) takes 60,023 frames
from power-on by its description, 668 fewer than ours. As far as we can see in the
video, it goes the same way: warps to floor 58, then every floor from 61 to 100, and
the same ending. An older [TAS](https://www.youtube.com/watch?v=m0ijWWF63Xw), first on
Niconico (sm294312), takes 20:13 and plays the ending of floor 60, too. We found both
on 2026-12-29, after our run was done.

speedrun.com, game The Quest of Ki, category "Good Ending" (looked
up 2026-12-23): 18:12 by nico, 2010, played by a person in real time. By the same
clock this run is 1:24 faster. The published tool-assisted run
[3363M](https://tasvideos.org/3363M) takes 2:27.51 and ends with floor 60. From
control on floor 1 to the end of floor 60 this run needs 8,530 frames, that one
8,605. It opens with two Resets and Continue, this run with Normal Start, so the
openings can't be compared.

**Verify it:** BizHawk 2.11.1 (checked with this file in the movie player, through
the ending), **NesHawk core** (the movie names it and BizHawk switches to it by
itself), default settings, power-on start, controller 1 and one Reset · ROM: Kai no
Bouken: The Quest of Ki (Japan), 196,624 bytes with a 16-byte header for mapper 206,
SHA-1 544C9F3EF528D8F365C72464FC80B2F3D7259138 (as BizHawk shows it), without the
header EB576DCDE0BFA51F039D153804B8614D53B8F0C9 · Movie file:
[quest-of-ki-good-ending.bk2](quest-of-ki-good-ending.bk2)
