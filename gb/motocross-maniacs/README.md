# Motocross Maniacs (Game Boy) – all courses, level A in 10:03.02 (36,017 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: all eight courses, level A, solo.** From power-on, no codes. The
eight rides add up to 6:27.22 on the game's own clock.

**How:** The agents disassembled the ROM with R.O.B., an annotated disassembler
([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and rewrote the
riding rules as a small program that agrees with the emulator on every update.
A search then kept up to 300,000 riders alive at once to find each line. No
inputs were played or entered by a person.

| Course | This run | MUGG, tool-assisted (Japanese version) | speedrun.com, best with glitches |
|---|---|---|---|
| 1 | **50.60** | 53.92 | 54.06 |
| 2 | **46.78** | 46.96 | 54.66 |
| 3 | **50.06** | 52.70 | 54.96 |
| 4 | **49.18** | 53.12 | 53.42 |
| 5 | **43.94** | 45.24 | 54.26 |
| 6 | **54.26** | – | 54.52 |
| 7 | **47.50** | – | 54.24 |
| 8 | **44.90** | – | 53.72 |

## How the run works

Names are ours, addresses are the console's memory. The game moves the bike in
updates; one takes 1.3 to 1.5 frames on average, and the clock counts updates.

1. **Three items, then nitros.** The speed item raises the top speed
   (`wTopSpeed`, `$C795`) from `$4F` to `$6F`. The special tires (`$C793`)
   switch off the effect of slopes. The jet (`$C794`) allows nitros in the air.
2. **The jet is hidden.** The game gives it only to a bike that is exactly
   upside down (`wBikeAngle`, `$C78A` = 16). The run has it 85 frames into
   course 7 and 78 frames into course 8.
3. **Stay above the ground.** With the jet the bike flies over the hills from
   one nitro pickup to the next, at 3.2 to 3.7 pixels per update. MUGG's course
   2 showed the way. Each pickup gives 4 nitros and is back on the second lap.
   Course 5 has a cluster that takes the count from 4 to 22 in one second.
4. **Or go under it.** At height `$F0`, inside the ground, nothing touches the
   bike as far as the goal, and the goal line does not look at height. Without
   the speed item this road gives 3.05 pixels per update.
   - Course 6 has few pickups, so the run crashes on purpose at `$34F`: the bike
     dives with a nitro and is already in the ground when the game sees the
     crash. After 57 updates the game rounds the height down to `$F0`. The
     speedrun.com record videos of courses 1 and 7 use the same kind of crash.
   - Course 3 sinks in through a slope on the second lap, without a crash, and
     keeps its items.
5. **No time outside the rides.** From one finish to the next start takes 929
   frames. None of the eight button combinations we tried shortens it, and no
   direction or button we tried stops the bike sooner after the goal.

**Known to be left:** the lines are search results, not proven minimums. The
last doubling of the search gained 37 frames over the whole run.

**Timing:** power-on to the last input, frame 36,017, at 59.7275 frames a second:
10:03.02. The game has no ending after level A; it goes on with course 1 on
level B.

**Compared to:** MUGG's work in
[TASVideos forum topic 3601](https://tasvideos.org/Forum/Topics/3601) and the
[speedrun.com](https://www.speedrun.com/) boards (looked up 2026-12-21). We
found no published TAS of the game.

**Verify it:** BizHawk 2.11.1 (checked), Gambatte core, Game Boy mode, power-on
start with the original Game Boy boot ROM (set it up under Firmware) · ROM: Motocross Maniacs (USA), SHA-1
80575304CCEDBD26C0366D8F6F0F0FAAE09A4F13 · Movie file:
[motocross-maniacs-level-a.bk2](motocross-maniacs-level-a.bk2)
