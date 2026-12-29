# Fun House – any% in 18:34.20 (66,962 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to find the hidden warp holes, the room timer, and how
the floor's walls, conveyors and ice work. They then wrote their own
planning and search programs to find the inputs. No inputs were played or
entered by a person.

## How the run works

**The game.** The rider skates through 72 rooms seen from above, with the
room scrolling underneath. Left and Right turn in 16 steps
(`Obj_Heading $0442`), A pushes forward, and releasing B throws a tomato
(up to three in the air, about 95 px each). A room is cleared by hitting
every target and then touching the key that the last target turns into
(`RoomCleared $07c4`). Numbered targets count only in order
(`Tokens_NextInOrder $052d`); plain ones count at any time. The key can be
touched 60 frames after it appears.

**The route: four warps.** `WarpTable` sends nine rooms elsewhere: 3 to 10,
6 to 23, 7 to 8, 10 to 31, 14 to 18, 22 to 38, 23 to 58, 35 to 47 and 53 to
67. The warp holes are hidden objects. They appear only while the rider is
stunned (`Stun $07b7`), and bouncing off a wall stuns for 3 frames. So the
rider hits the wall right next to a hidden hole, the hole slides out 32 px,
and riding into it sets `WarpActive $07b8`. A warp needs no targets. The
run goes 1, 2, then warps 3 to 10 to 31, clears 31-34, warps 35 to 47,
clears 47-52, warps 53 to 67 and clears 67-72: 22 rooms played, 18
cleared. Room 73 runs the ending. Room 3 is left 47 frames after it
starts.

The other chain, 6 to 23 to 58, clears two more rooms. A first build on
that route took 87,401 frames. Room 35's hole had first looked out of
reach; the decoded floor map showed the way through the ice passages
between its chambers.

**The room timer.** Each room starts at 30 seconds (`Time_Tens $04ef`,
`Time_Ones $04ee`, one per 60 frames). A target hit adds 5 s, a clock 15 s,
capped at 99. At 0 the time-up flag `$07c0` is set, a turn is lost and the
room starts over with every target back. That happened in an early attempt
at room 71's 2,200-px ice hall. Since then the planner treats time-up as a
death and detours for a clock when the seconds left look too few for the
trip to the next target. The run never loses a turn.

**Walls, conveyors and ice.** The game's `FloorProbe` routine ($d1e9)
looks up the 8-px cell under the rider. The agents rebuilt each room's
map from the same tables: floor, wall, four conveyor directions, and ice
(no friction). A conveyor pushes as hard as the rider's own thrust. Riding
with one reaches about 2.9 px/frame; against one, about 0.56. Several late
rooms are one-way circuits. In room 52 the last target sits at the dead
end of a lane fed only by a column that pushes the other way. The run gets
there by thrusting against both: right into the column, down through it,
left along the lane. Then it shoots and pushes on into the pocket for the
key.

**The planner.** Most of the run was planned by a program. It picks
the next target it is allowed to hit, nearest by path distance over the
room map (riding against a conveyor counts 5 times). Then it rides to a
firing spot with a beam search through emulator states, keeping only
the best few (up to 200). Each shot is found by trying 5 headings, coasting or
thrusting, and leads of 0-22 frames, keeping the earliest throw that hits.
Where it stalled, short hand-set steps took over: waypoints in room 2, room 52's pocket, and
room 72's target 5, which has an object beside it and is shot from the
right. Rooms mostly play the same whatever came before, so faster rooms
were spliced into the run one at a time; room 71 did not carry over and was
planned again. Letting the planner try shots from 90 px of path distance
instead of 70 was the biggest late gain: rooms 31 (1,668 frames), 52 (759),
47 (616) and 48 (589).

**What didn't help.** The speed item ($0530: top speed 5 instead of 3 for
about 1,000 frames) made the two rooms it was tried in (48 and 52) slower when
fetched first. Target order barely matters in the late rooms: most
targets there are numbered. In room 71 the best possible order is only 3%
cheaper than the one used.

**Timing:** power-on to the last input (the key touch in room 72).

**Compared to:** we found no TASVideos publication or submission for this game.
The [speedrun.com](https://www.speedrun.com/fun_house) record with warps is
26:39, played by a person in real time and timed from the start of the game.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Fun House (USA), SHA-1 7FFF854EEFB50E0A36AE9D0C63CC3E9EE34630C1 (as BizHawk shows it) ·
Movie file: [fun-house.bk2](fun-house.bk2)

The ending (the floor map, the skaters' high five, the cheerleaders) plays
by itself after the last input and then loops.
