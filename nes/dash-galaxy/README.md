# Dash Galaxy in the Alien Asylum – any% (baseline, no level select) in 6:07.35 (22,077 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the game's code to understand the room and door layout, the elevators, how trampolines set jump strength, and where deaths put Dash back. They then wrote their own
search programs to find the inputs. No inputs were played or entered by a
person.

## How the run works

**The game.** Dash walks the shaft of each floor (`Level $0553`, floors
0-24) to an elevator pad, which goes to the next floor. Doors lead into
side rooms. A room's door only works as an exit once every switch in it is
taken, so the run leaves rooms by dying (a fall into a pit puts Dash back on
the floor 25 frames later) or by a lift. Force fields block the shaft; a
key (`Keys $0565`) opens one as Dash walks into it, and a bomb
(`Bombs $0566`, placed with B) blasts one. The game has no random number
generator: RAM is cleared at reset, so the same inputs always play out the
same way.

**The route is forced.** Lifts in rooms warp by a table
(`Level_WarpTable`: 6 to 10, 15 to 20, 20 to 23, 23 to 21, 22 to 24, and
floor 24's lift starts the ending). Floors 9, 19, 20, 22, 23 and 24 have no
elevator. So the floors go 0 to 6 by elevator, lift to 10, elevators to 15,
lifts 15 to 20 to 23 to 21, elevator to 22, lifts 22 to 24 and out. The
time is in what each room costs, and the run follows the published route
(TASVideos 4254M) with faster lines.

**Lives are the budget.** Six deaths are used as room exits, against 3
spare lives at the start and 4 extra lives taken on the way. Items survive
death, and a death inside a room leaves its door open
(`Room_DiedInside $0563`). That is why floor 1's bomb room is entered twice:
one bomb opens floor 1's field, the second is kept for floor 6. A key would
open floor 1's field at once, but the only reachable one costs about 570
frames to save 425. A bomb with no detonator burns 4 x 60 frames and Dash is
frozen until it goes off, about 366 frames.

**Elevator floors.** Each takes about 294 frames: the intro, a 100-frame
start delay, the walk to the pad and the oxygen tally (about 2 frames per
unit of `Oxygen $056A` left). Select is the give-up button and drains oxygen
1 unit per 2 frames, so Select+Down is held on the walk to shorten the
tally. It can't be pressed during the start delay (it hurts Dash then), so
those floors are at their minimum.

**Where this run gains on the published one (56 frames).**
- *Boot (7 frames):* Start on every other frame from power-on (it must be
  let go between presses) puts Dash in the game at frame 255. A full search
  over Start presses shows that is the earliest (the last frame of it was
  found by the reshape search below).
- *Floor 24, room 99 (17 frames):* it holds one of the two keys the floor
  needs, so it is visited twice. When Dash walks Left into the wall at a
  room's start, his X is restored from his last X in a room
  (`$058D/$058E`). The first visit dies at x=424, so the second lands at
  x=424, next to the life and the key. That visit is then just: hold Right
  38 frames, Left until Dash walks off the platform, Right into the pit. A
  sweep over that shape, and a search for faster deaths, beat the published
  visit.
- *Trimming (2 frames):* one frame off runs of identical input, twice in
  floor 23's rooms.
- *Reshape (30 frames):* a local search over runs of identical input
  (delete a run, replace it with a neighbour's pad, shorten it, move a
  boundary). A change is kept only if the segment's event comes sooner and a
  full replay still takes the final lift sooner. It found 19 frames in floor
  20's trampoline room (Up held 8 frames longer, then a shorter wait before
  the lift), 6 in floor 15's rooms, 2 on floor 14, 1 in floor 22's room, and 2 on floor 0 from
  holding Select+Down 3 frames instead of 1. The tally counts in 2-frame
  steps, so that only paid once the boot was a frame earlier.

**Why it is tied to one emulator core.** The published movie (NesHawk)
does not sync on the cores we have: they differ in scene-load lag frames,
and one frame of shift is enough to miss a jump. This movie is made for
BizHawk's QuickNes core. The published inputs were carried over by trying
each scene's input shifted by -6 to +6 frames and keeping the shift that
reproduced the same event.

**Trampolines.** In floor 20's room Dash bounces in place to climb. The
bounce strength (`Jump_HoldTimer $0581`: 0, 9, 18, 27, 36 or 45) is set by
the height fallen, not by buttons. Faster lines to the room's top item
exist, but they arrive with less bounce strength and then land on the way
back later, so the published shape stays.

**Timing:** power-on to the last input.

**Compared to:** [TASVideos publication 4254M](https://tasvideos.org/4254M) by tormented, 6:08.28 (22,133 frames): 56 frames faster.

**Verify it:** BizHawk 2.11.1 (checked), QuickNes core, default settings,
power-on start · ROM: Dash Galaxy in the Alien Asylum (USA), SHA-1 A0A70EEF5948F05236099A14AEB1657B43F90624 (as BizHawk shows it) ·
Movie file: [dash-galaxy.bk2](dash-galaxy.bk2)

The publication was made on BizHawk's NesHawk core; this run was made and verified on QuickNes.
