# Final Command: Akai Yousai (Famicom Disk System) – any% in 6:28.94 (23,375 frames)

Tool-assisted speedrun made by AI agents (Claude) under human direction.

| Run | Power-on to last input | Frames | Jeep control to last hit | Same, without loads | Movie file |
|---|---|---|---|---|---|
| any% | 6:28.94 | 23,375 | 5:52.92 | 5:08.89 | [final-command.bk2](final-command.bk2) |

**This is a Famicom Disk System game,** Konami's Japanese disk game behind
Jackal on the NES. It needs the console's disk BIOS and a disk image (see
"Verify it"). Neither is included here.

**Category: any%, one player.** All five stages, from power-on to the last input
needed to destroy the giant tank at the end. Controller 1 and the drive's disk
changes only. No codes, Reset, Game Genie, RAM edits or opposite directions.

**How:** The agents disassembled the disk with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the rules of the bosses, the loader and the random numbers. Programs they
wrote then searched for the inputs, stage by stage, on BizHawk's own NesHawk
core. No inputs were played or entered by a person.

## How the run works

Names are ours, addresses are the console's memory.

1. **The disk comes out early.** The game wants to see an empty drive and then a
   full one. The run ejects at frame 1,446, before the message asks for side B,
   and puts side B in at 1,530. The jeep moves at frame 2,185; turning the disk
   on the message gave 2,257. The same is done before stage 5 (out at 19,496,
   side A in at 20,030).
2. **The shortest road.** The jeep drives 1 pixel a frame and never faster, so
   only detours and slowdown cost time. A program worked out the shortest way
   through each stage with the game's own wall checks: 2,625, 3,096, 2,563,
   2,568 and 899 frames to the boss.
3. **One prisoner, and no more weapons.** The flashing prisoner of the first hut
   raises the weapon (`WeaponLevel`, `$50`) to level 1, which turns grenades into
   missiles. Higher levels do no more damage to a boss, and at level 3 the game
   adds many more enemies, so the run leaves the full-weapon star in stage 2.
4. **Holding fire.** With too much on the screen the console can't finish a frame
   in time and the game slows down. Every bullet is one more object to test. On
   the climb of stage 5 the run's bullets are on the screen in only 25 of 1,157
   frames.
5. **Four bosses need missiles.** Bullets do nothing to them. A missile takes 5 hit
   points, and only one can be on its way at a time.
   - Stage 1: four stone heads, 15 points each, twelve hits 41 to 46 frames apart.
   - Stage 2: a ship with five guns, which can be hit only while their lids are
     open. All five fall in the first opening, three of them to slanted missiles.
   - Stage 3: a helicopter with 32 points, seven hits.
   - Stage 4: two garages, open for 32 frames, and the next opening is about 360
     frames away. Both fall in the first: a missile up-left, a drive to the
     right, a missile up-right. Then the gate.
6. **Stage 5's gate** has 63 points: 13 missiles. They fly only 128 pixels there, so
   the jeep has to come close.
7. **The last tank does what the jeep's position tells it.** It has 127 points and is
   the only boss that bullets hurt, so the run uses both weapons. The tank seems
   to choose at random how far it drives, but no random number is stored. The
   game (`Random`, `$85CF`) adds the tank's slot number, the frame counter (`$1A`)
   and the jeep's x and y. The low 7 bits are the length of the next move in
   frames, and values below 32 get 32 more. One pixel changes the move. In a
   separate test, one pixel to the left turned a move of 33 frames into one of
   127. The jeep can only reach x 96 to 159 there, so the search picks positions
   that keep the tank in reach.
8. **Frame 23,375, the last input.** A missile is in the air. It destroys the tank
   20 frames later, at frame 23,395. The ending needs no input and no disk change.

| Stage | Jeep control | Boss beaten | Frames | Black loading screen after it |
|---|---|---|---|---|
| 1 | 2,185 | 5,654 | 3,469 | 649 |
| 2 | 6,964 | 10,561 | 3,597 | 648 |
| 3 | 11,870 | 15,055 | 3,185 | 647 |
| 4 | 16,365 | 19,367 | 3,002 | 702 (disk turn) |
| 5 | 20,730 | 23,395 | 2,665 | |

**Known to be left:** these are search results, not proven minimums. A few dozen
frames per stage are probably still there, nearly all of them slowdown.

**Timing:** 60.0988 frames a second. Power-on to the last input is 23,375 frames,
6:28.94. The speedrun.com clock runs from the first frame the jeep can be
controlled to the final hit on the tank: 21,210 frames, 5:52.92. Its second time
leaves out the black loading screens between stages: 5:08.89.

**Compared to:** speedrun.com, game Jackal, category "Any% [FDS]" (looked up
2026-12-21): 6:43 with loads and 6:05 without, played on an Everdrive. This run is
50 seconds faster with loads and 56 seconds faster without. The loads of the two
machines differ, so the time without them is the fairer comparison. We found no
TASVideos submission or publication of the disk game.

**Verify it:** BizHawk 2.11.1 (checked with this file, through the ending),
**NesHawk core** (BizHawk uses it for disks), default settings, power-on start,
controller 1 · Set up the Famicom Disk System BIOS under Firmware · Disk image:
Final Command: Akai Yousai, two sides, .fds file of 131,016 bytes with its
16-byte header, SHA-1 E4A3A80F98344CDE1B952BDCB04C6F0234464A4C (as BizHawk shows
it) · Movie file: [final-command.bk2](final-command.bk2)
