# Muppet Adventure: Chaos at the Carnival – any% in 23:08.85 (83,468 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| any% | 23:08.85 | 83,468 | [muppet-adventure-anypercent.bk2](muppet-adventure-anypercent.bk2) |

**Category: any%.** Power-on to the last input needed to beat Dr. Grump: all
four rides (River, Car Course, Amazing Maze, Space Ride), then the castle and
Dr. Grump's room. Controller 1 only. No Reset, Game Genie, RAM edits or
opposite directions.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read how each ride, the maze data and Dr. Grump work. Programs they wrote then
searched for the inputs (beam searches on the quickerNES core). No inputs were
played or entered by a person.

## How the run works

1. **Ride order doesn't matter.** The menu balloon always starts on River and
   only moves down, so every order costs the same presses. Each won ride is
   followed by 655 frames of pause and key picture that no button ends.
2. **River.** The raft moves 1 pixel a frame with Down held. Sinking doesn't
   help: the empty river drifts at the same speed. The run never touches a bank.
3. **Car Course.** 152 screens. Top speed is about 5.2 pixels a frame; walls
   with gaps, timed gates, bumpers and oil all cost speed, and a wide beam
   search steers through them.
4. **Amazing Maze, the main gain.** 31 small mazes with three items each. After
   an item is taken the next appears 120 frames later at a junction given in
   the maze data, and the walker heads there during the wait. A touch from an
   enemy costs a heart and 120 frames in which nothing can be picked up, so the
   search avoids hits.
5. **Space Ride is fixed length.** The ride ends by the scroll (0.23 pixels a
   frame), not the ship, so it takes about 32,000 frames whatever the ship
   does. A death would stop the scroll. The 10 targets are shot as the scroll
   stops, then the key 20 times, firing 4 frames in every 8, the fastest the
   pad reading allows.
6. **Castle.** Kermit walks 1 pixel a frame over 29 screens, jumping the gaps.
7. **Dr. Grump.** Thrown objects only count coming down on him. After the
   fourth hit he walks right until X is exactly $5E before Miss Piggy comes
   down, so the run lands the fourth hit at X $50, the right end of his pacing.
   From there everything is fixed: Miss Piggy, Kermit's walk, then a 255-frame
   wait for the button that starts the ending.

| Part | Frames |
|---|---|
| Power-on to the menu | 518 |
| River | 7,902 |
| Car Course | 8,127 |
| Amazing Maze (31 mazes) | 22,108 |
| Space Ride | 32,356 |
| Key pictures and menus (4) | 3,022 |
| Castle (29 screens) | 7,512 |
| Dr. Grump to the last input | 1,923 |
| **Total** | **83,468** |

The parts are search results, not proven minimums.

**Timing:** power-on to the last input (counting from 1). On speedrun.com's
clock (from choosing the first ride to Miss Piggy starting down) the run is
81,759 frames, 22:40.41.

**Compared to:** speedrun.com Any%: NESCardinality, 24:33 real time (2024).
This run is 1:52.59 faster on the same clock. TASVideos has no movie for this
game. An older TAS by racharlesacegeorgefritz (2015) is on YouTube in two parts
([1](https://www.youtube.com/watch?v=JD5qNhFi2GY),
[2](https://www.youtube.com/watch?v=uOuAcqRmlFs)), "something like 24 minutes" in its
own words. drunkatgt has an [unfinished one](https://www.youtube.com/watch?v=fNhkbiAJ4fo)
(2023).

**Credit:** no other run's route or inputs were used.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core, default settings,
power-on start, controller 1 · ROM: Muppet Adventure - Chaos at the Carnival
(USA). The common dump has junk text ("DisNi0330") in bytes 7-15 of its iNES
header, which makes it read as mapper 65; with a clean mapper-1 header
(program bytes unchanged) BizHawk's SHA-1 is
4E7CD5B2DB8AC0BB8BCAFDC00252B07763443702 · Movie file:
[muppet-adventure-anypercent.bk2](muppet-adventure-anypercent.bk2)
