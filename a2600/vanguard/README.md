# Vanguard (Atari 2600) – 1 Loop in 2:14.6 (8,066 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: 1 Loop.** One trip through the tunnel, up to and including the
final boss, the Gond. One joystick and the console switches, no codes, no
opposite directions.

**This run skips the maps with SELECT.** The human record does not. The fair
comparison is 2:28.3 against 5:24, see below.

**How:** The agents disassembled the ROM with R.O.B., an annotated
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read when enemies come and when a zone may end. Programs they wrote then
searched for the inputs on a fast copy of the console, and every result was
played on BizHawk's Atari2600Hawk. No inputs were played or entered by a
person.

## How the run works

Addresses are the console's RAM. Frame numbers count from power-on.

| Zone (`$C7`) | Ends at | Frames | What happens |
|---|---|---|---|
| 0 | 489 | 487 | RESET, then SELECT on the first map |
| 1 | 1,129 | 640 | as short as it can be: a fuel pod has to leave first |
| 2 | 1,825 | 696 | SELECT comes 14 frames late on purpose |
| 3 | 2,569 | 744 | 41 enemies |
| 4 | 2,825 | 256 | |
| 5 | 3,529 | 704 | |
| 6, Stripe Zone | 5,809 | 2,280 | the longest; ends with a ship lost on purpose |
| 7 | 6,321 | 512 | |
| 8 | 7,081 | 760 | Kemlus, which come by chance |
| 9 | 7,913 | 832 | 31 Romedas, one every 24 frames |
| 10, the city | 8,067 | 154 | the Gond; second ship lost on purpose |

1. **SELECT ends a map.** One frame of the console's SELECT switch during a map
   starts the zone at once. The run does this on all 8 maps and saves 820
   frames (13.7 seconds). On the first map it also saves the ship that the map
   would take. SELECT is an ordinary switch, not a code. During flight it would
   end the game.
2. **The button stops the fire.** The ship fires by itself but moves slowly.
   With the button held it does not fire and flies twice as fast. So the button
   is held to fly and let go to shoot.
3. **Zones end in steps of 64 frames.** Enough enemies have to be shot
   (`EnemiesLeft` `$B5` below 0), none may be left on the screen, and `Scroll`
   (`$88`) has to be at a multiple of 8. A kill a few frames sooner often
   changes nothing, and one frame too late costs 64.
4. **Enemies refill in steps too.** An empty place gets its next enemy only
   once in 64 frames. A shot just before that moment brings it at once.
5. **Waiting on the map.** A later SELECT gives other enemies and moves the
   64-frame steps. Some maps are left a few frames late for this.
6. **First ship lost on purpose (frame 5,681).** At the end of the Stripe Zone
   a Floating Payne is on the screen, which cannot be shot. A new ship clears
   all enemies, and that is quicker than waiting for it to leave.
7. **Zone 8 is luck, picked in advance.** Kemlus go up, down or stand still by
   chance, whatever the ship does. The run enters with a start where they come
   quickly.
8. **Zone 9 depends on the frame it starts on.** The 31st Romeda always comes
   744 frames after the start. Its explosion runs on a 32-frame clock, so the
   zone takes 768 frames from a good start frame and 832 from others. This run
   takes 832, because zone 8 ends so much sooner that it is still the best.
9. **Second ship lost on purpose (frame 7,982).** The ship crashes in the city
   3 frames before its last shot hits the Gond (7,985). He is beaten and his
   points count. A lost ship ends the city about 40 frames sooner than the
   Gond's own ending does.

**Known to be left:** about one second, by luck. If zone 8 ended 1 to 15 frames
later, zone 9 would end 49 to 56 frames sooner, but the search found no such
start with quick enough Kemlus. The zones are search results, not proven
minimums, except zones 0 and 1.

**Timing:** speedrun.com's rule for "1 Loop", from pressing start (RESET, one
frame after power-on) to the 1 on the map after the final boss: 8,066 frames at
59.92 a second, 2:14.6. The last input is at frame 7,977 (2:13.1 from power-on).
Score 31,930.

**Compared to:**

| | Time |
|---|---|
| This run | 2:14.6 |
| This run with the skipped maps added back | **2:28.3** |
| Human record on speedrun.com, by Joe Pulito (all maps at full length) | **5:24** |

The only other tool-assisted run found is
[submission 4404](https://tasvideos.org/4404S) by kusoman (2014, rejected), of
the PAL version: 6:32.75. (Looked up 2026-12-22.)

**Verify it:** BizHawk 2.11.1 (checked), Atari2600Hawk core (the movie carries its
settings), power-on start, one joystick · ROM: Vanguard (USA), 8 KB, SHA-1
01475D037CB7A2A892BE09D67083102FA9159216 · Movie file:
[vanguard-1loop.bk2](vanguard-1loop.bk2)

Let the emulator run on for about 100 frames after the last input to see the
map with the 1. The game has no ending: after that map it goes on with the next
tunnel.
