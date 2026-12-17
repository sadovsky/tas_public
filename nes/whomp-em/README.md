# Whomp 'Em – debug code in 0:42.88 (2,577 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using a code the game
itself offers, entered on the controllers (controller 2 included). No Game
Genie, RAM edits or emulator tricks. TASVideos does not accept this category
for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found a hidden code on controller 2: pause in the opening stage and press
A B Up Down Up Down A B Left Right Left Right A B A B A A A A. Entered twice,
it points the game at the final stage. Walking off the end of the first area
then loads the final boss room directly, with all eight totem weapons. No
other stage is played. No inputs were played or entered by a person.

## How the run works

1. **Start on frames 7, 82 and 84** skips the intro, the title and the
   opening scene; the opening stage takes input at frame 105.
2. **The code, twice (frames 107-158).** Select pauses; in the opening stage
   the pause loop compares each new controller-2 press with the 20-button
   sequence at $be4b. Different buttons go in on consecutive frames; the four
   A's at the end need a released frame between them (23 frames per entry).
   The first entry sets $0651 = 6. The second sets the stage to the final
   one ($97 = $80) and the area to $10.
3. **No game over needed.** The area-exit routine only adds 1 to the area
   number and loads that area of the *current* stage, so walking off the
   right end of the first area (a searched walk at full speed, exit at frame
   831) loads area $11 of the final stage: the boss room. Its set-up marks
   every stage cleared ($33 = $ff), so all eight weapons are owned.
4. **Six creatures (frames 831-2,221).** The statue summons them one at a
   time; each kill was searched with the weapon it is weak to (weapons 2
   and 1, and one weapon-7 shot for the sixth).
5. **The statue (frames 2,221-2,577)** has 54 HP; weapon 7 does 9 a hit and
   costs 3 health a shot. A weapon-7 attack stays active about 30 frames, so
   one shot can hit twice: the run needs only 4 shots for the 6 hits. The
   last hit is on frame 2,577.

The ending (the statue crumbles, the flight home, the staff roll, "MANY
THANKS FOR PLAYING OUR GAME / JALECO") plays with no input.

**Timing:** power-on to the last input (frame 2,577).

**Compared to:** [publication 6807](https://tasvideos.org/6807M) by Exonym,
baseline any%, 10:59.61 (39,642 frames), which plays all eight stages.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core; NesHawk desyncs), default settings, power-on start, controllers 1 and
2 · ROM: Whomp 'Em (USA), SHA-1 F5B48A4A18A3002838AC93EAF93C1BA4571501D2 (as BizHawk shows it) ·
Movie file: [whomp-em-debug.bk2](whomp-em-debug.bk2)
