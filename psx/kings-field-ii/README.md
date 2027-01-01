# King's Field II (USA, PlayStation) - bad ending in 34:41.5

Tool-assisted run made by AI agents (Claude) under human direction. Controller
inputs only, unmodified game, from power-on, no codes, no cheat device, no
memory edits. Opposite directions are never pressed together.

"Bad ending" is the ending after the last hit on King Alfred, and the any% list
uses it. The good ending needs the repaired Moonlight Sword and one more boss,
Seath, and takes longer: 53:52 is the best time listed for it.

This is the game called *King's Field III* in Japan. It is not the game sold as
*King's Field* in the USA.

**Video:** [King's Field II (PS1) TAS - any% in 34:41.5](https://youtu.be/LwvuFV2dvbY)

| Run | Time | Version and machine |
|---|---|---|
| This run | 34:41.5 | USA, BizHawk 2.9.1 |
| BeastlyWhale, [2023-09-29](https://www.youtube.com/watch?v=tPGu6fsOQaw) | 38:40 | Japan, version 1.4, PlayStation 2 with fast disc reading |
| rypietrowski, [2020-11-15](https://youtu.be/AinCYPjhJWY) | 39:13 (39:14.27 on the timer in the video) | USA, emulator Mednafen |

The two human runs are first and second of the any% list on
[speedrun.com](https://www.speedrun.com/kf2)
(read on 2026-12-31). Ours is not comparable as a run of that list: tools chose
every button. rypietrowski's run is the one we measured against, because it is
the best listed one on the American version.

**How the times compare.** The list's rules start the clock one frame before the
first movement and stop it at the last hit on King Alfred. We time this run the
same way: first input in frame 6,977, last hit in frame 131,505, counted in the
console's own clock cycles (33,868,800 a second). From power-on to the last
input it is 131,505 frames or 36:38.1. The 38:40 run
reads the disc faster, ours at normal speed. In the videos that hardly shows: at
Water magic the two human runs are 3 seconds apart. BeastlyWhale gains about
31 seconds after it, mostly with a skip in Cason that the route notes list for
the Japanese version only, and about 11 in the last fight. We searched for that
skip on the American version and did not find it, so this run still visits Toni.

## Route

Times are on the runners' clock. Human times are read from rypietrowski's video,
most within a second.

| Point | This run | rypietrowski |
|---|---|---|
| Silviera Key from the Mantrap | 0:26.7 | about 0:27 to 0:32 |
| Marilyn's house | 1:44.5 | about 2:04 |
| Fire portal | 3:30.7 | 3:57 |
| Out of the Ancient Battlegrounds over the walls | 5:37.7 | about 6:11 |
| Ichrius Eye from the gnome in Varde (talk starts) | 7:04.3 | about 7:47 |
| Wind Crystal in Ralugo | 7:34.2 | about 8:21 |
| Earth portal | 8:32.3 | about 9:29 |
| Wind portal | 12:24.0 | about 13:40 |
| Large Bow bought at Lyn's shop | 14:17.5 | about 16:07 |
| Aquarian Boots | 15:42.0 | about 17:50 |
| Water portal | 17:32.2 | about 20:19 |
| Out of Lake Noel | 20:45.9 | about 23:39 |
| Orladin's Pic from Toni | 22:26.7 | about 25:29 |
| Out of the Passage of Death, Hill of Prayer | 25:25.1 | about 28:35 |
| Broken Moonlight Sword | 27:22.4 | about 30:35 |
| Second Corridor Key | 29:45.4 | about 33:13 |
| Gate to the second floor | 30:26.8 | about 34:12 |
| Golden door, King Alfred's scene | 31:35.6 | about 35:28 |
| Last hit on King Alfred | 34:41.5 | 39:14.27 |

1. **Quist and the Ancient Battlegrounds.** One key from the plant enemy, two
   more inside, Marilyn's Charm for the last door, then Fire magic. A house door
   lifts the player onto the roof, and the way out leads over the wall tops.
2. **Barracks, Varde, Ralugo.** The Ichrius Eye from the gnome warps to Ralugo.
   Wind Crystal, then Earth magic.
3. **Palace of Wind.** The blood herb goes to Janaan, Creel opens the way, Wind
   magic.
4. **Shopping.** Large Bow, Silver Ring, herbs and 149 arrows. 50 of them go into
   storage, because the bag holds only 99.
5. **Passage of Poison and Lake Noel.** The Aquarian Boots make the bridges in the
   lake appear. Water magic, then the wheel.
6. **Cason.** Another door lift, over the roofs and the river to Toni, who gives
   Orladin's Pic. It wakes the stone monster in the tunnel.
7. **Frozen Plains, Passage of Death, Hill of Prayer.** Past the saw and the
   spiked balls. Yvette's story opens her grave, which holds a Corridor Key. The
   four spells free the Broken Moonlight Sword, and the sword opens the castle.
8. **Verdite Castle.** Two hidden panels lead to the second Corridor Key. Both keys
   raise one gate to the second floor.
9. **King Alfred.** 5,000 health, 37 damage an arrow.

## How it works

**Known tricks, found by the runners** (see the
[community's route notes](https://docs.google.com/document/d/1SOVbk-souCv-1MwrvZjPnhFmvoQ4Kd0EVoeIxaZa664/edit)
and the guides on speedrun.com):

- *Wall boost.* Running at an angle along a wall is faster than running free.
- *Door lift.* A door opened from inside pushes the player into the wall, and the
  game puts them on top of it.
- *The route as a whole*, the hidden panels in the castle included.
- *Aim high, hardly draw.* With the view raised, a short press of the bow is
  enough at close range.

**What we worked out** (we haven't looked through all notes of the runners, so
some of it may be known to them):

- *Sleeping enemies.* The game looks at a sleeping enemy only on every fourth step,
  and it wakes only if the player is 16 to 17 cells away at that moment (castle
  enemies). With the wall boost the player can be past that ring between two looks.
- *Aiming.* A step is four frames. Tapping the bow for one step gives the full
  damage close to Alfred, and the bow is ready again every 13 steps. With a level
  view, arrows hit him only while he attacks.
- *Arrows.* One visit to the menu in the middle of the fight takes 45 arrows out of
  storage and equips Wind Cutter, whose 10 shots cost no time beside the bow. The
  last arrow in the bag is the last hit.
- *Search.* We translated the game's own code into a fast program, searched millions
  of ways in it and played every chosen way again in the emulator.

One herb is used in Cason and one in the castle. The fight ends with 10 health.

In the Passage of Death a skeleton's hit brings the game's darkness condition. From
there to the golden door on the castle's second floor, more than six minutes, the
picture is almost black. That is the game, not a fault of the movie file. The video
shows this part lit, with the real picture in a corner. The lit pictures come from
short copies of the running game, made every 4 frames (one longer copy where the game
stands still, as in talks) with the darkness effect switched off; the run itself is
unchanged.

## Checked

- Movie file: `kings-field-ii-any.bk2`. Played from power-on in the movie player of BizHawk
  2.9.1 (core Nymashock): memory equal to our own replay at all 263 points
  compared, one every 500 frames, and at the gate, the start of the last fight
  and the last hit. After the last input the ending and credits run by themselves.
- Played a second time in the same player by another agent: equal again at all
  273 points, credits included.
- Not checked on a real console.
- The run is not proven to be the shortest way, and some parts can still be
  improved.

## Other runs we looked for

2026-12-31: TASVideos through its API (all 261 PlayStation publications and 486
submissions it returned), speedrun.com through its API (first 8 of any%, rules of
all categories), YouTube with 7 searches, 4 of them in Japanese, and two web
searches, one in Japanese. We haven't found another tool-assisted run of this game.
lapogne36's run ([publication](https://tasvideos.org/4557M), 10:29.23) is of the
game before it. Niconico was not searched on its own site.

The any% rules ban the "inheritance glitch"; this run doesn't use it.

## How to play it back

BizHawk 2.9.1 with the American disc (SLUS-00255), a
PlayStation BIOS for America (SHA-1 0555C6FA...) and the core Nymashock. Turn rewind off: on a run
this long it makes the emulator very slow.
