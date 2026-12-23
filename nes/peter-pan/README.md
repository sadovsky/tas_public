# Peter Pan & The Pirates – any% in 5:24.12 (19,479 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| any% | 5:24.12 | 19,479 | [peter-pan-anypercent.bk2](peter-pan-anypercent.bk2) |

**Category: any%.** Power-on to the last input needed for Hook's fall off the
plank, which starts the ending ("I win. It's so much fun being Peter Pan.").
It uses the game's pink warp mushrooms, like the speedrun.com any% runs.
Controller 1 only. No Reset, Game Genie, RAM edits or opposite directions.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the warp mushroom rule, the random number it uses and the rule that
ends the game in the code. Programs they wrote then searched for the inputs
(beam searches on the quickerNES core, room by room). No inputs were played or
entered by a person.

## How the run works

1. **The mushroom warp.** Each of rooms 0-7 is 12 screens long, and its exit
   opens only when every pirate is gone. Each also hides one pink mushroom
   (table at 05:BDC8). Landing on it 3 times (counter $0650) throws Peter up
   and forward, and the game rolls a 15% chance on the random number $5E. On
   a win he is carried to the end of the room and the room is cleared with
   every pirate still alive; otherwise he lands on a random screen.
2. **Winning every roll.** $5E goes up by 1 every frame, so the frame of the
   third landing decides the roll. The run times each third landing to win it,
   in all 8 rooms, and never fights a pirate.
3. **Pixie dust.** Dust ($0640) is not refilled between rooms, so room 0 is
   walked to keep enough dust to fly over room 1's water.
4. **Hook.** A sword hit can't kill Hook; it only pushes him. The
   game ends when he falls off the plank. Hook stands still until Peter
   is within 120 pixels, walks toward him, and turns to walk right only
   once Peter is past him, so every frame spent getting past him costs
   two at the end. The run gets him to turn as early as possible, then
   follows about 50 pixels behind so he walks the 188 pixels to the end
   of the plank without stopping. No sword hit is needed.

**This run is also pacifist: nobody is hit.** The sword is swung three times and touches no one.
Two pirates (frames 12,234 and 17,583) and Hook (19,474) walk off an edge by
themselves; Hook does so because Peter leads him onto the plank, and the game
can't end without that fall.

| Room | Starts (frame) | Room time (frames) |
|---|---|---|
| intro | 1 | 170 |
| 0 | 171 | 1,669 |
| 1 | 1,840 | 1,235 |
| 2 | 3,075 | 1,962 |
| 3 | 5,037 | 1,472 |
| 4 | 6,509 | 1,945 |
| 5 | 8,454 | 2,232 |
| 6 | 10,686 | 3,065 |
| 7 | 13,751 | 2,571 |
| 8 (Hook) | 16,322 | last input 19,479 |

Peter never moves faster than 1 pixel a frame outside the warp, so the walks
are close to their limit, but they are search results, not proven minimums.

**Timing:** power-on to the last input (counting from 1). On speedrun.com's
clock (first frame Peter is visible to the first crocodile frame) it is
5:22.22.

**Compared to:** speedrun.com any% record 6:57 by shatty (2020), then rooslugs
6:58. This run is 1:34.8 faster on the same clock. TASVideos has no
publication or submission for this game.

**Credit:** the route is the runners' route: the mushroom warp in every room
and Hook's fall ending the game, as used by shatty, rooslugs and the other
speedrun.com any% runners. No inputs were copied from their runs.

**ROM note:** the common GoodNES file "Peter Pan & The Pirates (U).nes" has
"DiskDude!" in header bytes 7-15 (BizHawk then runs it as the wrong mapper and
the game never starts) and 64 KB of extra CHR data the cartridge doesn't have.
The movie names the cartridge dump below. A copy of the GoodNES file with
header bytes 7-15 set to 0 also plays the movie to the same end (checked: RAM
and picture identical on every frame).

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1 · ROM: Fox's Peter Pan & The Pirates (USA),
No-Intro CRC32 20353E63 (without header), SHA-1 with iNES header
FAF1E63EAF03DBA975D9F40CCCBE446A71386AB2 (GoodNES "[!]") · Movie file:
[peter-pan-anypercent.bk2](peter-pan-anypercent.bk2)
