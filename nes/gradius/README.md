# Gradius: pacifist, one loop in 17:22.90 (62,677 frames)

Tool-assisted run made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| pacifist, one loop | 17:22.90 | 62,677 | [gradius-no-kill.bk2](gradius-no-kill.bk2) |

**This is not the fastest run of the game.** It is 23,536 frames **longer** than
the published [711M](https://tasvideos.org/711M) by adelikat (39,141 frames). By
its author's account that run uses two warps that need kills, and one deliberate
death.

**Category: pacifist** (no kills). All seven stages from power-on to "CONGRATULATIONS!", one
player, no codes. What that means here:

- **The player kills nothing and loses no life.** The score is 0 until the ending.
- **The run fires 7 shots,** all at breakable scenery in stage 2. None hits an
  enemy or scores. 7 is the fewest we know of: a search of the map without enemies
  finds no way with fewer. That is a model, not a proof.
- **The bosses of stages 1 to 5 blow themselves up** when their time runs out,
  without points. We don't count that as a kill, because the player does nothing
  to them.
- **One more thing explodes by itself in the ending,** after the last input (frame
  64,194). The game then gives 100,000 points for the ending (frame 64,814).
- **The last input is not proven to be the earliest possible.**

No pause code, Reset, Game Genie, RAM edits or opposite directions. The pad is used
for Start twice, A seven times and the directions. B and Select are never pressed.

**How:** The agents read the game's code with the help of R.O.B., an annotated
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
worked out what ends a stage, what makes an enemy appear and what the ship can
touch. Programs they wrote then searched for the inputs, stage by stage, on
QuickNES. No inputs were played or entered by a person.

## How the run works

Addresses are the console's memory. Frame numbers count from power-on, the first
frame is 1.

1. **Why it can't be much faster.** The screen scrolls half a pixel a frame,
   whatever the ship does. Stages 1 to 4 are 12 screens of scrolling, then an end
   event of 768 frames, 512 frames of waiting and a boss. The boss leaves only when
   it is destroyed or when its timer of 6 x 256 frames is over, about 1,630 frames
   in all. A warp would skip stages, but every warp has to be earned with kills. So
   the stages have fixed lengths as far as we found, and only the start (control
   from frame 117) and the moment of the last input are left to improve.
2. **The bosses' timer.** All five are the same ship. When the time is up,
   `Boss_Core` (`$BA98`) jumps to the last part of the normal death. It explodes
   with the usual sound, but the 10,000 points are skipped. This happens on frames
   9,177, 18,747, 28,317, 37,887 and 49,686.
3. **No power-ups.** A capsule only comes from a killed enemy. So the ship keeps its
   first speed, 1 pixel a frame, and never has a shield. The difficulty, which
   rises with the equipment, stays at its lowest, and that keeps the end events
   short.
4. **Stage 2, the wall.** At the end of the stage a mass of pink tiles closes the
   whole screen. The tiles are scenery: they give no points, and one shot takes out
   one tile. Against the scenery the ship is a single point, and on a diagonal it
   passes exactly between two tiles that touch at a corner. With that, seven tiles
   are enough: four in one row (shots on frames 14,971, 14,977, 14,982 and 14,989)
   and three in a lower one (15,036, 15,078 and 15,084).
5. **Stage 5, the tentacles.** With two or more groups alive the game moves the
   scroll only on every second frame. The run spends 5,479 frames like that. Only
   killing them would help. The stage takes 11,799 frames.
6. **Stage 6, the mesh.** It could be shot open like the wall in stage 2. An early
   test fired 26 shots at it. Searched frame by frame there is a diagonal way
   through without any shot, past the swarm of cells.
7. **Stage 7, four figures in a passage.** At screen 8 the passage is 32 pixels
   high, and four standing figures normally fill it. They can't be passed alive.
   But the game has only ten slots for enemies (`$030C`-`$0315`), and an enemy that
   finds no free slot is dropped for good. So all ten have to be taken when the
   figures are due.
8. **Leading the walkers.** The walkers on floor and ceiling go to a spot 48 pixels
   in front of the ship, stand, aim again and leave after four stops. The ship goes
   far to the right when they come in, then to the left edge, to the middle and to
   the right again (x 195, 30, 84 and 168 on frames 60,187, 60,474, 60,604 and
   60,744). That keeps them long enough. All ten slots are taken from frame 60,765
   to 61,007, and none of the four figures appears.
9. **The door and the brain.** At screen 11 the scroll stops for a moment and a door
   shuts for good. A ship left of it is crushed later, so it has to be far to the
   right in time. The brain behind it needs no fight: its arms don't hurt, and only
   its own tiles block.
10. **Frame 62,677, the last input.** The ship is parked at the top right, past the
    door and above the way of the brain. The scroll ends, a timer of 458 frames
    runs, and the ending starts by itself. Searches from four earlier points found
    nothing earlier, because aimed bullets hit a parked ship.
11. **After the ending** the game goes on with loop 2. The movie is over by then, so
    the ship gets no more input and is lost there (frame 65,404).

**How the inputs were found.** Every stage was searched from the real end of the one
before. The search ran the game itself, 8 frames a step, kept between a dozen
and a few hundred positions at a time, depending on the stage, and dropped every line
in which the score changed. The wall in stage 2 and the mesh in stage 6 were searched
frame by frame, with an exact map of what could still be reached.

**How kills were counted:** inside BizHawk, on every frame, in two ways: each enemy
slot that turns into an explosion, and each change of the score. Up to the last input
there are 5 explosions, the five bosses, and no change of the score. As a test, runs
with random shots were counted too, and there both counts showed the kills. Shots
were counted when the gun fires, because one fired right at a wall is gone within the
same frame.

| Stage | Begins at frame | Frames |
|---|---|---|
| 1 | 117 | 9,574 |
| 2 | 9,691 | 9,570 |
| 3 | 19,261 | 9,570 |
| 4 | 28,831 | 9,570 |
| 5 | 38,401 | 11,799 |
| 6 | 50,200 | 6,914 |
| 7 | 57,114 | 5,564 to the last input |

**Timing:** power-on to the last input (counting from 1), at 60.0988 frames a second.

**Compared to:** [publication 711M](https://tasvideos.org/711M) by adelikat, 39,141
frames, made on FCEU with the Japanese version. TASVideos lists it as 10:52.35,
counted at 60 frames a second. In
[the author's text](https://tasvideos.org/1324S) the warp from stage 1 to 3 needs four
destroyed hatches, the one from stage 3 to 5 at least ten stone heads, and one death
in stage 6 is intentional. Daniel X Moore's
[run](https://www.youtube.com/watch?v=tSNG7hR6jR8) (December 2026) is faster still:
37,869 frames (10:30.11), with the same two warps. We did not replay either movie, and none of their inputs are
used.

**Verify it:** BizHawk 2.11.1 (checked with this file in the movie player, through
the ending), quickerNES core (the movie names it), default settings, power-on start,
controller 1 · ROM: Gradius (USA), 65,552 bytes with the 16-byte header, SHA-1
17D740E1E79350E1F0A6565908767E8585606A98 (as BizHawk shows it) · Movie file:
[gradius-no-kill.bk2](gradius-no-kill.bk2)
