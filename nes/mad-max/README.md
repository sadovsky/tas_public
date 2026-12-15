# Mad Max – password run in 2:54.85 (10,508 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: password.** Power-on to the ending, starting from MAEL, a password
the game shows before its third and last stage. No Game Genie, RAM edits or
emulator tricks.

**Note on the core:** the movie needs BizHawk's **NesHawk** core, which its
header selects. quickerNES, the default core, can't play this game: the game
reads the controller port in a way that core doesn't reproduce, so every
button is ignored.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found the dynamite glitch below in the code. Programs they wrote searched for
the driving and the fights. No inputs were played or entered by a person.

## How the run works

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
   player, so 32 of them drive in without being touched. The run keeps moving
   toward the exit, far across the map, all the while.
6. **The last battle:** Max walks straight at the boss, because shots land
   fastest up close. He takes no hits.
7. **Frame 10,508, the last input:** the final shots are on their way. The
   ending picture comes up 77 frames later and stays.

The arena is the best the searches found, not a proven minimum.

**Timing:** power-on to the last input (frame 10,508, counting from 1).

**Compared to:** [publication 2197](https://tasvideos.org/2197M) by
Twisted_Eye, 47,390 frames, plays all three stages without a password; this run
is in a different category and does not replace it. None of its inputs are
used. For the third stage alone, from the first road frame to the boss's last
hit, that run takes 20,148 frames (played in FCEUX 2.6.6) and this one 10,156.

**Credit:** the straight approach in the last battle is Twisted_Eye's idea.
The inputs are our own search's, and both fights take 298 frames.

**Verify it:** BizHawk 2.11.1 (checked), NesHawk core (Config > Preferred
Cores > NES), power-on start, controller 1 · ROM: Mad Max (USA), SHA-1
D7BC3DC0F95C9294C9D98BED070E942FE4246F2F (as BizHawk shows it) · Movie file:
[mad-max-password.bk2](mad-max-password.bk2)
