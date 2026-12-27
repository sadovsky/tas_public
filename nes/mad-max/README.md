# Mad Max – any% in 5:53.05 (21,218 frames), and a password run in 2:52.65

Tool-assisted speedruns made by AI agents (Claude) under human direction.

| Run | Time | Frames | Movie file |
|---|---|---|---|
| [Any%, no password](#any-no-password) | 5:53.05 | 21,218 | [mad-max-anypercent.bk2](mad-max-anypercent.bk2) |
| [Password to the last stage](#password-run) | 2:52.65 | 10,376 | [mad-max-password.bk2](mad-max-password.bk2) |

**Note on the core:** both movies need BizHawk's **NesHawk** core, which their
headers select. quickerNES, the default core, can't play this game: the game
reads the controller port in a way that core doesn't reproduce, so every
button is ignored.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the dynamite glitch below in the code. Programs they wrote searched for
the driving and the fights. No inputs were played or entered by a person.

## Any%, no password

**Category: any%.** Power-on to the ending through all three stages. No
password, Game Genie, RAM edits or emulator tricks, controller 1 only.

**Compared to:** [publication 2197](https://tasvideos.org/2197M) by
Twisted_Eye, 47,390 frames: this run is 26,172 frames (7:15.5) faster. None of
its inputs are used.

| Part | Ours | Our first version | 2197M |
|---|---|---|---|
| Stage 1 road | 386 | 386 | 5,326 |
| Arena 1, 30 cars | 3,910 | 4,290 | 5,648 |
| Stage 2 road | 1,164 | 1,154 | 7,721 |
| Arena 2, 40 cars | 5,643 | 5,560 | 8,411 |
| Stage 3 road and mines | 3,069 | 3,039 | 9,467 |
| Arena 3, 50 cars | 6,614 | 6,988 | 10,383 |
| Final battle | 312 | 281 | 298 |

2197M was measured in FCEUX 2.6.6 and ours in NesHawk, so a few lag frames may
differ.

1. **No arena passes.** Each arena's gate asks for a pass, which has to be
   bought with food and water collected in mines. This run never holds one.
2. **The dynamite glitch** (explained below) turns a barricade into an arena
   entrance without a gate, in all three stages. The first arena is entered 405
   frames after power-on; 2197M enters it at 5,346.
3. **Stage 2's pit jump:** the way to its barricade crosses a pit. At full speed
   the car flies over it, because only the landing is checked.
4. **The arenas:** 30, 40 and 50 cars have to fall into pits. Cars steer straight
   at the player, so many drive in without being touched. How the last arena ends
   also decides how the boss moves, so over 200 endings were tried and judged
   together with the fight.
5. **Two crossbows** from stage 3's mines, since the boss takes 64 hits and each
   holds 48 rounds.
6. **Frame 21,218, the last input:** the final shots are on their way to the boss.

**Credit:** 2197M jumps the same pit in stage 2, which is where we saw that it
works, and the straight approach to the boss is Twisted_Eye's idea too.

This is the second version, 595 frames (9.9 seconds) shorter than our first
(6:02.95, 21,813 frames). The arenas are the best that searches of up to seven
hours found, not a proven minimum.

## Password run

**Category: password.** Power-on to the ending, starting from MAEL, a password
the game shows before its third and last stage. No Game Genie, RAM edits or
emulator tricks.

### How it works

1. **Password:** MAEL starts stage 3. The car can be driven from frame 354.
2. **The dynamite glitch:** a stick of dynamite lowers the number of the map
   block it hits, and the game never checks that the block is still a
   barricade. Two sticks that hit while the map is still being drawn both
   count, so the barricade turns into a different block altogether.
3. **First use:** the barricade beside the start becomes a mine entrance, and
   that mine holds a crossbow. The boss takes 64 hits and each crossbow has 48
   rounds, so a second one comes from the next mine.
4. **Second use:** another barricade becomes a block number that doesn't exist.
   The game reads its picture from unrelated memory, and what comes out is an
   arena entrance with no gate. The normal route has to collect food and
   water to buy a pass for it.
5. **The arena:** 50 cars have to fall into pits. Cars steer straight at the
   player, so many of them drive in without being touched. The run keeps moving
   toward the exit, far across the map, all the while.
6. **The last battle:** Max walks straight at the boss, because shots land
   fastest up close. The boss hits back three times.
7. **Frame 10,376, the last input:** the final shots are on their way. The
   ending picture comes up about 77 frames later and stays.

The arena is the best the searches found, not a proven minimum. This is the third
version, 132 frames faster than the second (2:54.85): the end of the arena was
searched again and again, each time together with the boss fight that follows.

**Timing:** power-on to the last input (frame 10,376, counting from 1).

**Compared to:** [publication 2197](https://tasvideos.org/2197M) by
Twisted_Eye, 47,390 frames, plays all three stages without a password; this run
is in a different category and does not replace it. None of its inputs are
used. For the third stage alone, from the first road frame to the boss's last
hit, that run takes 20,148 frames (played in FCEUX 2.6.6) and this one 10,023.

**Credit:** the straight approach in the last battle is Twisted_Eye's idea.
The inputs are our own search's: the fight takes 295 frames here and 298 in 2197M.

## Timing and checks

Both runs are timed from power-on to the last input, counting from 1.

**Verify them:** BizHawk 2.11.1 (checked), NesHawk core (Config > Preferred
Cores > NES), power-on start, controller 1 · ROM: Mad Max (USA), SHA-1
D7BC3DC0F95C9294C9D98BED070E942FE4246F2F (as BizHawk shows it)

**See also:** [ACE run to the final battle and the ending, 0:20.33](ace/).
