# Heavy Shreddin' – debug code in 3:50.15 (13,832 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the CHAMPION ending, using the game's
own level select, entered on controller 1. No Game Genie, RAM edits or
emulator tricks. TASVideos does not accept this category for publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
read the level select and the rules for each kind of terrain. The Moguls
and Backwood courses were then ridden by a beam search running many copies of
the game at once on a GPU emulator, and 22 button presses were adjusted to
match BizHawk's NesHawk core. No inputs were played or entered by a person.

## How the run works

1. **Level select.** On the title, A+B+Left+Start (frame 528) turns it on.
   Five A presses step to the last trail, Harikari, and Start on frame 646
   begins it. With the level select on, every run counts as qualified.
2. **Halfpipe (646-3,498).** It scrolls by itself.
3. **Moguls (3,499-7,030).** A skier comes up the slope and hits the rider
   at any height unless the rider is crouching (B), so the run crouches as
   the skier passes. A snowboarder after that only has to be given room.
4. **Backwood (from 7,031).**
   - A fence right after the "UNMARKED TRAILS" sign is passed above its top.
   - Two tunnels are open only at the bottom edge and only to a crouched
     rider: B+Down is pressed just before the edge so both happen together.
   - A road and a house are cleared in the air, from jumps that work only in
     a narrow strip.
   - A canyon is jumped, a rope is crouched under, and the last hedges are
     passed at one exact height.
5. **Finish at 13,652,** in the middle of a jump, with all 99 penalties
   left: the rider never falls. Start leaves the result screens, and
   **frame 13,832 is the last input**. The CHAMPION trophy follows by itself.

This is the first line found, not an optimized one. The menus and Halfpipe in
particular have not been worked on.

**Timing:** power-on to the last input (frame 13,832, counting from 1).

**Compared to:** [publication 4897](https://tasvideos.org/4897M) by Lightmopp,
17:18.61, plays the whole game normally; this run is in a different category
and does not replace it.

**Verify it:** BizHawk 2.11.1 (checked, including in its movie player),
**NesHawk core**, default settings, power-on start, controller 1. The run
does not play on quickerNES, BizHawk's default NES core: crashes in this game
depend on sprite-0 hits, and quickerNES registers one under a hedge that
NesHawk, FCEUmm and Mesen do not. · ROM: Heavy Shreddin' (USA), SHA-1
70913F26F9C913C78BD87A038556ABD49E7BC283 (as BizHawk shows it) · Movie file:
[heavy-shreddin-debug.bk2](heavy-shreddin-debug.bk2)
