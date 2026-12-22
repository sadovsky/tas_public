# Solaris (Atari 2600) – any% in 7:05.8 (25,516 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: any%.** From power-on to the lost planet Solaris (quadrant 15,
sector 0). Two joysticks: the manual gives the second one's button as the way
to the map "at will, even during battle". No Reset, no codes, no opposite
directions.

**How:** The agents disassembled the ROM with R.O.B., an annotated
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how the fights, the fleets and the clock work. Programs they wrote then
searched for the inputs on a fast copy of the console, and every result was
played on BizHawk's Atari2600Hawk. No inputs were played or entered by a
person.

## How the run works

Addresses are the console's RAM. Frame numbers count from power-on.

The shortest way to Solaris has seven quadrants: 0, 1, 2, 3, 4, 10, 15. Enemies
close the roads on the map: from a sector that is taken, the cursor can only go
back. So the run is a choice of which to fight and which to wait for.

| Part | Frames | What happens |
|---|---|---|
| Quadrant 0 | 0-1,083 | map open at frame 5, one pirate fight on the exit |
| Quadrant 1 | 1,083-2,749 | mine field, 675 frames |
| Quadrant 2 | 2,749-4,446 | cobras; 451 frames of waiting for the flagships on the exit |
| Quadrant 3 | 4,446-7,813 | second mine field, first corridor (1,082 frames) |
| Quadrant 4 | 7,813-14,192 | mechnoids, pirates, cadets, the wormhole, pirates, mechnoids; 1,090 frames of waiting |
| Quadrant 10 | 14,192-19,333 | pirates, long corridor (1,975 frames); 1,172 frames of waiting for the alarm |
| Quadrant 15 | 19,333-25,516 | last corridor, pirates, empty tank, two cobra fights, Solaris |

1. **Win on an exit.** A fight won on an exit sector leads straight into the
   next quadrant, without a flight. Quadrant 0 ends this way. Where the exit
   leads the wrong way (cadets in 4, corridor in 10), the run opens the map in
   the middle, goes one step back and wins from there.
2. **Three pirates, not five.** After the first pirate the program looks at the
   random number (`$8B`). Above `$C0` the fight in quadrant 0 has 3 ships, else
   5. Steering changes the number.
3. **Mines need not be shot.** 62 have to come, then one last enemy. A mine only
   has to make room for the next.
4. **Corridors.** Each door needs the key before it. The key is one bit: the
   door turns it over, and without the key the ship is lost. Up makes the ship
   fast (`$D2`, a lower number is faster), and what blocks the row in front
   holds up the next key. After a corridor the map button is first pressed 3
   frames after the win: the lift-off then runs first, and the next flight has
   none (124 frames saved in quadrant 3).
5. **The clock decides (`$90`).** Fleets move only in its last steps, once in
   1,600 frames of running clock. A frame saved before a closed road is lost
   again.
6. **Clock 85.** When a fleet reaches the planet of a quadrant, the alarm sets
   the clock to 85. In quadrant 10 the run waits for this and leaves at that
   moment. The 85 goes along into quadrant 15 and moves the timetable there. By
   our model quadrant 15 then takes 5,029 frames, against 6,950 with 22 on the
   clock and 7,124 with 1. (The run itself needs 6,183 there: the last corridor
   and the cobras take longer than the model assumes.)
7. **The lane.** In quadrant 15 a moving wormhole stands in the only lane to
   Solaris and can be passed once in 3,200 frames of the clock. The run is there
   for the first opening (frame 23,298) and steps past while the wormhole's new
   place is not drawn yet.
8. **Emptying the tank on purpose.** Every shot burns fuel. The run fires at
   nothing during the lift-off (21,752-21,905) and after the pirates
   (22,701-23,018) until the tank is dry. The ship is lost, and the next one has
   255 units. All of it happens while the lane is still closed, so it costs
   nothing. The spare ship came from the cadets.

**Known to be left:** up to about 30 frames in the last cobra fight. The fights
are search results, not proven minimums.

**Timing:** power-on to the last input, frame 25,516, at 59.92 frames a second:
7:05.8. The ship then flies on by itself and reaches Solaris at frame 25,895.

**Compared to:** no earlier completion was found on TASVideos or speedrun.com
(looked up 2026-12-22). speedrun.com lists the game with two score categories
only.

**Verify it:** BizHawk 2.11.1 (checked), Atari2600Hawk core (the movie carries its settings),
power-on start, both joysticks · ROM: Solaris (1986) (Atari), 16 KB, SHA-1
33B16FBC95C2CDC52D84D98CA471F10DAE3F9DBF · Movie file:
[solaris-any.bk2](solaris-any.bk2)

Let the emulator run on for about 400 frames after the last input to see the
landing. The final picture stays; only the sky changes color.
