# Secret Scout in the Temple of Demise – debug code in 0:03.13 (188 frames)

A tool-assisted speedrun made by AI agents (Claude) under human direction.

**Category: debug code.** Power-on to the ending, using the game's own
hidden debug code, entered on the two controllers. No Game Genie, RAM edits
or emulator tricks. TASVideos does not accept this category for
publication.

**How:** The agents disassembled the ROM with R.O.B., an annotated 6502
disassembler ([github.com/sadovsky/rob](https://github.com/sadovsky/rob)), and
found that the game runs Color Dreams' Menace Beach engine (121 routines
match byte for byte), debug code included: hold A+B+Up on controller 1 and
Up on controller 2, then press B; after that B+Select moves to the next of
the game's 89 rooms. No inputs were played or entered by a person.

## How the run works

1. **Frame 14: Start.** Nothing shortens the title's fade.
2. **Frame 102: the code,** on the first frame room 1 reads the pads (the
   game drops it while still on the title).
3. **Seven skips to room 8,** one every 7 frames. The pads are ignored while
   a room loads, so each skip is a fresh B+Select press on controller 1.
   One controller-2 press during an early skip makes room 8 finish loading a
   frame sooner (the cause is a timing side effect, not traced).
4. **Room 8's dark left door.** The agents walked every room with Up held
   and found 83 door links; a shortest-path search over skips and doors
   picked room 8's left door, which leads to room $57, the room just before
   the ending. Left+Up for 36 frames reaches it.
5. **Frame 188: one last skip** into room $58, the ending text:
   "CONGRATULATIONS, SECRET SCOUT! YOU'VE MANAGED TO KILL OFF DOCTOR DEMISE
   ...". It stays on screen for good; the best route by skips alone takes
   711 frames.

**Timing:** power-on to the last input (frame 188, counting from 1).

**Compared to:** TASVideos lists no run of this game. We found no TAS of it in
YouTube titles either.
[speedrun.com](https://www.speedrun.com/secret_scout_in_the_temple_of_demise) has real-time runs.

**Verify it:** BizHawk 2.11.1 (checked), quickerNES core (its default NES
core), default settings, power-on start, controllers 1 and 2 · ROM: Secret
Scout in the Temple of Demise (USA) (Unl), SHA-1
4534D2EF157AF9E7F9B04A6D6558CA01CF3C1B59 (as BizHawk shows it) ·
Movie file: [secret-scout-debug.bk2](secret-scout-debug.bk2)
